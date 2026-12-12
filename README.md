# Lab 03: Modernizing to PaaS & Securing Secrets

- **Estimated Time:** 60 Minutes
- **Target Cloud Platform:** Microsoft Azure (`East US`)

---

## Table of Contents

- [Architectural Topology Diagram](#architectural-topology-diagram)
- [1. Overview & Business/Technical Goal](#1-overview--businesstechnical-goal)
- [2. Skills Developed](#2-skills-developed)
- [3. Architecture Decision Records (ADRs)](#3-architecture-decision-records-adrs)
  - [ADR-001: IaaS Database VM Refactor to Azure SQL Database (Basic DTU Tier)](#adr-001-iaas-database-vm-refactor-to-azure-sql-database-basic-dtu-tier)
  - [ADR-002: Externalize Database Credentials to Azure Key Vault with Azure RBAC](#adr-002-externalize-database-credentials-to-azure-key-vault-with-azure-rbac)
  - [ADR-003: Passwordless Service Authentication via System-Assigned Managed Identity](#adr-003-passwordless-service-authentication-via-system-assigned-managed-identity)
  - [ADR-004: Lab-Scoped Public Endpoints & Locally-Redundant Storage (LRS)](#adr-004-lab-scoped-public-endpoints--locally-redundant-storage-lrs)
- [4. Prerequisites & Environment Baseline](#4-prerequisites--environment-baseline)
- [5. Step-by-Step Lab Execution (Azure Portal GUI SOP)](#5-step-by-step-lab-execution-azure-portal-gui-sop)
  - [Phase 1: Decommission the Legacy Database VM (`vm-db-01`)](#phase-1-decommission-the-legacy-database-vm-vm-db-01)
  - [Phase 2: Deploy Azure SQL Database (`sqldb-app`)](#phase-2-deploy-azure-sql-database-sqldb-app)
  - [Phase 3: Deploy Azure Key Vault (`kv-lab03-[yourname]`) & Assign Admin RBAC](#phase-3-deploy-azure-key-vault-kv-lab03-yourname--assign-admin-rbac)
  - [Phase 4: Store the SQL Administrator Password Secret](#phase-4-store-the-sql-administrator-password-secret)
  - [Phase 5: Enable System-Assigned Managed Identity & Grant Least-Privilege RBAC](#phase-5-enable-system-assigned-managed-identity--grant-least-privilege-rbac)
  - [Phase 6: Validate Database Health with Azure Monitor](#phase-6-validate-database-health-with-azure-monitor)
- [6. Troubleshooting Matrix](#6-troubleshooting-matrix)
- [7. Verification & Validation](#7-verification--validation)
- [8. Lab vs. Production Delta](#8-lab-vs-production-delta)
- [9. Lessons Learned](#9-lessons-learned)
- [10. Teardown & Cost Control](#10-teardown--cost-control)

---

## Architectural Topology Diagram

![Control Plane and Data Plane Traffic Paths](./docs/images/lab03-architecture-topology.png)

> **Note:** Save the generated topology diagram image to `./docs/images/lab03-architecture-topology.png` in your repository so GitHub renders the diagram inline.

---

## 1. Overview & Business/Technical Goal

This deployment refactors a legacy two-tier IaaS architecture by decommissioning the self-managed database virtual machine (`vm-db-01`) and migrating to **Azure SQL Database** (PaaS) to eliminate operating system patching, manual backup maintenance, and idle compute spend. To eliminate hardcoded credentials on the web tier (`vm-web-01`), the SQL administrator password (`SqlAdminPassword`) is externalized to **Azure Key Vault** and retrieved at runtime using a **System-Assigned Managed Identity** authorized via **Azure Role-Based Access Control (RBAC)**.

---

## 2. Skills Developed

- **Cloud Architecture Refactoring (IaaS-to-PaaS Migration):** Execute a "lift-and-modernize" cutover by decommissioning stateful VM compute, OS managed disks, and network interfaces (`vm-db-01`) while provisioning a managed **Azure SQL Database** (`sqldb-app`).
- **Zero-Trust Secret Management:** Externalize sensitive database credentials into **Azure Key Vault** (`kv-lab03-[yourname]`), removing plaintext passwords from application source code, local configuration files, and version control.
- **Passwordless Workload Identity & Least-Privilege RBAC:** Enable a **System-Assigned Managed Identity** in Microsoft Entra ID on `vm-web-01` and enforce separation of duties using built-in Azure RBAC roles (`Key Vault Administrator` for operator provisioning vs. `Key Vault Secrets User` for read-only VM runtime access).
- **Cloud FinOps & SKU Governance:** Prevent unintended Hyperscale or Serverless vCore charges by dismissing promotional portal offers, configuring the **DTU-based Basic (5 DTUs)** tier with **Locally-Redundant Storage (LRS)** backups, and disabling non-essential paid add-ons.
- **Cloud Observability & Telemetry Validation:** Verify PaaS service availability and baseline resource utilization using **Azure Monitor Metrics** (`DTU percentage`, `Max` aggregation).

---

## 3. Architecture Decision Records (ADRs)

### ADR-001: IaaS Database VM Refactor to Azure SQL Database (Basic DTU Tier)

- **Context:** Running SQL Server on a dedicated IaaS VM (`vm-db-01`) incurs ongoing compute, managed disk, and static IP costs while requiring manual OS patching, database engine upgrades, and backup orchestration. Conversely, the Azure Portal defaults new SQL Database deployments to high-cost `Production` (Hyperscale, ~$320+/month) or promotional `Free Offer` (General Purpose Serverless vCore) tiers.
- **Decision:** Decommission `vm-db-01` and deploy **Azure SQL Database** (`sqldb-app`) inside logical server `sql-server-[yourname]` using the **Development** workload preset and **DTU-based Basic tier (5 DTUs)** at ~$4.99/month.
- **Trade-offs / Consequences:**
  - *Pros:* Offloads OS maintenance, automated backups, and high-availability patching to the Azure platform while maintaining predictable, capped monthly spend.
  - *Cons:* The Basic tier caps compute/memory/I/O at 5 DTUs and lacks zone redundancy, making it unsuitable for production OLTP workloads.

### ADR-002: Externalize Database Credentials to Azure Key Vault with Azure RBAC

- **Context:** Storing the SQL administrator password (`sqladmin`) in application code or local VM environment files creates credential sprawl and risks accidental exposure in source control. Azure Key Vault supports two authorization models: legacy **Vault Access Policies** (vault-scoped) and **Azure RBAC** (centralized Entra ID control plane).
- **Decision:** Deploy **Azure Key Vault** (`kv-lab03-[yourname]`, `Standard` tier) configured with the **Azure RBAC** permission model and **Purge Protection disabled**, storing the database credential as secret `SqlAdminPassword`.
- **Trade-offs / Consequences:**
  - *Pros:* Standardizes access governance across Azure services, enforces granular least-privilege RBAC (`Key Vault Secrets User` vs. `Key Vault Administrator`), and allows immediate resource cleanup after lab teardown because Purge Protection is disabled.
  - *Cons:* By default, RBAC-enabled Key Vaults grant zero data-plane permissions—even to the creator—requiring an explicit operator role assignment (`Key Vault Administrator`) and a 1–2 minute propagation wait before secrets can be created.

### ADR-003: Passwordless Service Authentication via System-Assigned Managed Identity

- **Context:** To retrieve `SqlAdminPassword` from Key Vault at runtime, `vm-web-01` must authenticate to Microsoft Entra ID. Using an Entra ID App Registration (Service Principal) with a client secret or certificate reintroduces static credentials that require rotation.
- **Decision:** Enable a **System-Assigned Managed Identity** directly on `vm-web-01` and grant its Entra ID Object (Principal) ID the `Key Vault Secrets User` role on `kv-lab03-[yourname]`.
- **Trade-offs / Consequences:**
  - *Pros:* Eliminates bootstrap secrets on `vm-web-01`; Azure automatically manages credential rotation via the Instance Metadata Service (IMDS) and ties the identity lifecycle directly to the VM.
  - *Cons:* Because the identity is bound to a single VM instance, permissions cannot be shared across multiple compute hosts without switching to a User-Assigned Managed Identity.

### ADR-004: Lab-Scoped Public Endpoints & Locally-Redundant Storage (LRS)

- **Context:** Enterprise database and secret stores typically isolate traffic inside a Virtual Network using Azure Private Endpoints and replicate backups across availability zones (`ZRS`) or paired regions (`GRS`). However, Private Endpoints require Private DNS Zones, dedicated subnets, and bastion/VPN jump hosts for operator access.
- **Decision:** Configure both `sql-server-[yourname]` and `kv-lab03-[yourname]` with **Public Endpoints** (enforcing **TLS 1.2**, SQL firewall rules for **Azure Services** and the **Operator Client IP**, and RBAC authorization on Key Vault) and set SQL backup storage redundancy to **LRS**.
- **Trade-offs / Consequences:**
  - *Pros:* Enables immediate connectivity from both `vm-web-01` (over the Azure backbone) and the operator workstation without VNet peering, Private DNS overhead, or cross-AZ/cross-region storage charges.
  - *Cons:* Exposes public DNS endpoints (`*.database.windows.net` and `*.vault.azure.net`) protected by firewall rules and Entra ID RBAC rather than strict network-level perimeter isolation, and limits backup durability to a single datacenter.

---

## 4. Prerequisites & Environment Baseline

Verify all baseline requirements before executing the deployment steps:

1. **Active Azure Subscription:** Access to [https://portal.azure.com](https://portal.azure.com) with permissions to create Resource Groups, Azure SQL resources, Key Vaults, and RBAC role assignments (`<TODO: Specify Azure Subscription ID and Entra Tenant ID>`).
2. **Naming Token (`[yourname]`):** A globally unique lowercase alphanumeric identifier used across resource names (`<TODO: Specify yourname token used for resource naming>`).
3. **Completed Lab 02 Baseline:**
   - Resource group `rg-lab02-[yourname]` exists.
   - Web tier virtual machine `vm-web-01` is in the **Running** state (`<TODO: Specify vm-web-01 OS distribution, SKU, and installed application/CLI runtime stack>`).
   - Legacy database virtual machine `vm-db-01` is present in `rg-lab02-[yourname]` and ready for decommissioning.

### Naming Convention Reference

| Resource | Naming Pattern | Scope / Constraints |
| :--- | :--- | :--- |
| **Resource Group (Lab 03)** | `rg-lab03-[yourname]` | Subscription-scoped (e.g., `rg-lab03-jcharles`) |
| **Logical SQL Server** | `sql-server-[yourname]` | **Globally unique**, lowercase alphanumeric and hyphens only |
| **SQL Database** | `sqldb-app` | Exact name required; cannot be renamed after creation |
| **Azure Key Vault** | `kv-lab03-[yourname]` | **Globally unique**, 3–24 alphanumeric characters and hyphens |
| **Azure Region** | `East US` | Preferred region (use closest US region if restricted) |

---

## 5. Step-by-Step Lab Execution (Azure Portal GUI SOP)

### Phase 1: Decommission the Legacy Database VM (`vm-db-01`)

Retire the self-managed database server from Lab 02 to eliminate ongoing compute, managed disk, and IP charges.

1. Open the [Azure Portal](https://portal.azure.com) and navigate to **Resource groups** → **`rg-lab02-[yourname]`**.
2. Identify the three resources belonging to the legacy database tier:
   - Virtual Machine: `vm-db-01`
   - OS Managed Disk: `vm-db-01_OsDisk_...`
   - Network Interface: `vm-db-01-nic` (or `vm-db-01VMNic`)
3. Select the checkboxes next to **only** those three resources.
   > **CRITICAL:** Do **not** select `vm-web-01`, its disk/NIC, or the `rg-lab02-[yourname]` resource group. Verify resource ownership on each resource's **Overview** blade if unsure.
4. Click **Delete** in the top command bar, type `delete` in the confirmation prompt, and click **Delete**.
5. **Verification:** Refresh `rg-lab02-[yourname]` and confirm `vm-db-01`, its OS disk, and its NIC are removed while `vm-web-01` remains **Running**.

---

### Phase 2: Deploy Azure SQL Database (`sqldb-app`)

Provision the logical SQL Server container and the Basic DTU-tier managed database in a dedicated Lab 03 resource group.

1. In the top Azure Portal search bar, search for **`SQL databases`** and select **SQL databases** (do **not** select *SQL servers*).
2. Click the dropdown arrow on **+ Create** and select **SQL database** (standard option, not *Free offer*).
3. **Dismiss Promotional Banner:** On the **Basics** tab, if a green banner displays *"Free offer applied! You get 100,000 vCore seconds, 32GB of data..."*, click **Remove offer** (or **Advanced configuration**) and wait for the page to reload until the banner is completely gone.
4. Configure the **Basics** tab:
   - **Subscription:** Default lab subscription
   - **Resource group:** Click **Create new** → enter `rg-lab03-[yourname]` → click **OK**
   - **Database name:** Clear any auto-generated string and enter `sqldb-app`
   - **Server:** Click **Create new** below the dropdown and configure the right-hand blade:
     - **Server name:** `sql-server-[yourname]` (all lowercase; resolves to `sql-server-[yourname].database.windows.net`)
     - **Location:** `(US) East US` (or closest available US region)
     - **Authentication method:** Select **Use SQL authentication**
     - **Server admin login:** `sqladmin`
     - **Password / Confirm password:** Enter and record a strong password (minimum 8 characters with uppercase, lowercase, number, and special character, e.g., `Lab03@Secure!`)
     - Click **OK**
   - **Want to use SQL elastic pool?:** `No`
   - **Workload environment:** Select **Development** (prevents defaulting to the $320+/month Hyperscale tier)
   - **Compute + storage:** Click **Configure database**:
     - **Service tier / Purchasing model:** Select **DTU-based** → **Basic** (5 DTUs, ~$4.99/month)
     - Click **Apply**
   - **Behavior when free offer limit reached (if visible):** `Auto-pause the database until next month`
   - **Backup storage redundancy:** Select **Locally-redundant backup storage (LRS)**
5. Configure the **Networking** tab:
   - **Connectivity method:** Select **Public endpoint**
   - **Allow Azure services and resources to access this server:** `Yes`
   - **Add current client IP address:** `Yes`
   - **Connection policy:** `Default`
   - **Minimum TLS version:** `TLS 1.2`
6. Configure the **Security** tab:
   - **Enable Microsoft Defender for SQL:** Select **Not now** (avoids $15/server/month charge)
7. Configure the **Additional settings** tab:
   - **Use existing data:** `None`
   - **Collation:** `SQL_Latin1_General_CP1_CI_AS` (default)
   - **Maintenance window:** `System default (5pm to 8am)`
8. Click **Review + create**, verify the tier displays **Basic**, and click **Create** (deployment takes ~2–3 minutes).
9. **Verification:** Click **Go to resource** and confirm `sqldb-app` reports **Status: Online** under `sql-server-[yourname]`.

---

### Phase 3: Deploy Azure Key Vault (`kv-lab03-[yourname]`) & Assign Admin RBAC

Create an RBAC-governed Key Vault and grant your operator account administrative permissions to manage secrets.

1. In the top Azure Portal search bar, search for **`Key vaults`**, select **Key vaults**, and click **+ Create**.
2. Configure the **Basics** tab:
   - **Subscription:** Default lab subscription
   - **Resource group:** `rg-lab03-[yourname]`
   - **Key vault name:** `kv-lab03-[yourname]`
   - **Region:** `(US) East US` (match the region used in Phase 2)
   - **Pricing tier:** `Standard`
   - **Soft-delete:** Enabled (enforced by Azure)
   - **Days to retain deleted vaults:** `90`
   - **Purge protection:** Leave set to **Disable purge protection** (ensures clean deletion during lab teardown)
3. Configure the **Access configuration** tab:
   - **Permission model:** Confirm **Azure role-based access control** is selected
   - **Resource access:** Leave all three checkboxes (`Azure Virtual Machines for deployment`, `Azure Resource Manager for template deployment`, `Azure Disk Encryption for volume encryption`) **unchecked**
4. Configure the **Networking** tab:
   - **Enable public access:** Checked, with **All networks** selected and **Private endpoint** empty (ignore the public network portal warning banner; access is enforced by Entra ID RBAC)
5. Click **Review + create**, verify all parameters, and click **Create**.
6. **Grant Operator RBAC Access:**
   - Open `kv-lab03-[yourname]` and select **Access control (IAM)** in the left menu.
   - Click **+ Add** → **Add role assignment**.
   - On the **Role** tab, search for and select **`Key Vault Administrator`**, then click **Next**.
   - On the **Members** tab, select **User, group, or service principal**, click **+ Select members**, select your own Azure user account, and click **Select**.
   - Click **Review + assign** twice and wait 1–2 minutes for RBAC propagation.

---

### Phase 4: Store the SQL Administrator Password Secret

Store the SQL Server administrator password inside Key Vault so it is never persisted in application code.

1. In `kv-lab03-[yourname]`, navigate to **Objects** → **Secrets** in the left menu.
2. Click **+ Generate/Import** and configure the secret:
   - **Upload options:** `Manual`
   - **Name:** `SqlAdminPassword` (alphanumeric and hyphens only)
   - **Secret value:** Paste the exact `sqladmin` password created in Phase 2
   - **Content type:** Leave blank
   - **Set activation date:** Unchecked
   - **Set expiration date:** Unchecked
   - **Enabled:** `Yes`
   - **Tags:** Leave empty
3. Click **Create**.
4. **Verification:** Confirm `SqlAdminPassword` appears in the **Secrets** blade with **Status: Enabled**.

---

### Phase 5: Enable System-Assigned Managed Identity & Grant Least-Privilege RBAC

Enable a passwordless Entra ID identity on `vm-web-01` and grant it read-only access to Key Vault secrets.

#### Part A: Enable Managed Identity on `vm-web-01`

1. Navigate to **Resource groups** → **`rg-lab02-[yourname]`** → **`vm-web-01`**.
2. In the left menu under **Security**, select **Identity**.
3. On the **System assigned** tab, switch **Status** from **Off** to **On**.
4. Click **Save** and confirm **Yes** in the prompt.
5. **Verification:** Record the generated **Object (principal) ID** displayed on the **Identity** blade.

#### Part B: Assign `Key Vault Secrets User` Role on `kv-lab03-[yourname]`

1. Navigate to **Resource groups** → **`rg-lab03-[yourname]`** → **`kv-lab03-[yourname]`**.
2. Select **Access control (IAM)** → **+ Add** → **Add role assignment**.
3. On the **Role** tab, search for and select **`Key Vault Secrets User`**, then click **Next**.
4. On the **Members** tab:
   - Set **Assign access to** to **Managed identity**.
   - Click **+ Select members**, set **Managed identity** dropdown to **Virtual machine**, select **`vm-web-01`**, and click **Select**.
5. Click **Review + assign** twice.
6. **Verification:** Open the **Role assignments** tab under **Access control (IAM)** on `kv-lab03-[yourname]` and confirm `vm-web-01` (`Virtual Machines`) holds the **`Key Vault Secrets User`** role.

---

### Phase 6: Validate Database Health with Azure Monitor

Verify database availability and telemetry collection via Azure Monitor Metrics.

1. Search for **`SQL databases`** in the Azure Portal top bar and select **`sqldb-app`** (confirm the page header subtitle reads *SQL database*, not *SQL server*).
2. Confirm the **Essentials** panel displays **Pricing tier: Basic** (or *Free - General Purpose - Serverless* if the free offer fallback was used).
3. In the left menu, expand **Monitoring** and select **Metrics**.
4. Configure the metric chart:
   - **Metric:** Select **`DTU percentage`** (or **`CPU percentage`** if on the Serverless fallback tier)
   - **Aggregation:** Select **`Max`**
5. **Verification:** Confirm the time-series chart renders a baseline metric line without errors, verifying that `sqldb-app` is live and emitting telemetry.

---

## 6. Troubleshooting Matrix

| Symptom / Failure Mode | Root Cause | Deterministic Resolution |
| :--- | :--- | :--- |
| **SQL Server creation fails with name conflict** | `sql-server-[yourname]` is already claimed in the global `*.database.windows.net` DNS namespace. | Append a unique numeric suffix (e.g., `sql-server-jcharles03`) and retry server creation. |
| **Database deployed as `Free - General Purpose - Serverless` instead of `Basic`** | The promotional Free Offer banner was not dismissed before configuring Compute + storage. | Do **not** alter the tier post-deployment (vCore options can exceed $400/month). Keep the database as-is and use **`CPU percentage`** instead of `DTU percentage` in Phase 6. |
| **`You are unauthorized to view these contents` on Key Vault Secrets blade** | RBAC-enabled Key Vaults grant zero data-plane access by default, even to the creator. | Navigate to **Access control (IAM)** on `kv-lab03-[yourname]`, assign **`Key Vault Administrator`** to your user account, wait 1–2 minutes, and refresh. |
| **`vm-web-01` does not appear under Managed Identity members** | System-assigned identity was not saved on `vm-web-01` or Entra ID replication is still in progress. | Return to `vm-web-01` → **Identity**, verify the **Object (principal) ID** is populated, wait 60 seconds, and retry the IAM assignment. |
| **Azure Monitor Metrics chart displays no data** | Newly provisioned Azure SQL databases require several minutes to emit initial telemetry points. | Wait 5 minutes and refresh the **Metrics** blade. |
| **Database created with the wrong name (e.g., matching the server name)** | The auto-populated database name field was not cleared; Azure SQL does not support database renaming. | Delete the misnamed database, create a new SQL database selecting the existing `sql-server-[yourname]`, and name it `sqldb-app`. |

---

## 7. Verification & Validation

### Control Plane & Resource Verification (Azure CLI)

Run the following commands from Azure Cloud Shell or an authenticated workstation to deterministically validate the deployed state:

```bash
# Set environment variables matching your deployment
export YOUR_NAME="<yourname>"
export RG_LAB02="rg-lab02-${YOUR_NAME}"
export RG_LAB03="rg-lab03-${YOUR_NAME}"
export SQL_SERVER="sql-server-${YOUR_NAME}"
export KV_NAME="kv-lab03-${YOUR_NAME}"

# 1. Verify vm-db-01 resources are deleted and vm-web-01 is running
az resource list --resource-group "$RG_LAB02" --output table
az vm get-instance-view --resource-group "$RG_LAB02" --name "vm-web-01" \
  --query "{Name:name, PowerState:instanceView.statuses[1].displayStatus, PrincipalId:identity.principalId}" \
  --output json

# 2. Verify Azure SQL Database SKU, status, and LRS backup configuration
az sql db show --resource-group "$RG_LAB03" --server "$SQL_SERVER" --name "sqldb-app" \
  --query "{Name:name, Status:status, Edition:edition, Sku:currentSku.name, Capacity:currentSku.capacity, BackupRedundancy:requestedBackupStorageRedundancy}" \
  --output json

# 3. Verify Key Vault RBAC enablement, Purge Protection state, and Secret metadata
az keyvault show --resource-group "$RG_LAB03" --name "$KV_NAME" \
  --query "{Name:name, VaultUri:properties.vaultUri, EnableRbac:properties.enableRbacAuthorization, PurgeProtection:properties.enablePurgeProtection}" \
  --output json

az keyvault secret show --vault-name "$KV_NAME" --name "SqlAdminPassword" \
  --query "{Name:name, Enabled:attributes.enabled, Id:id}" \
  --output json

# 4. Verify RBAC role assignments on Key Vault
az role assignment list --scope "$(az keyvault show -n "$KV_NAME" -g "$RG_LAB03" --query id -o tsv)" \
  --query "[].{PrincipalName:principalName, PrincipalType:principalType, Role:roleDefinitionName}" \
  --output table
```

**Expected Output Summary:**
- `vm-web-01` reports `PowerState: "VM running"` and a non-null `PrincipalId` UUID; zero `vm-db-01*` resources appear in `rg-lab02-[yourname]`.
- `sqldb-app` reports `Status: "Online"`, `Edition: "Basic"`, `Sku: "Basic"`, `Capacity: 5`, and `BackupRedundancy: "Local"`.
- `kv-lab03-[yourname]` reports `EnableRbac: true`, `PurgeProtection: null` (disabled), and `SqlAdminPassword` with `Enabled: true`.
- Key Vault role assignments list your operator user as `Key Vault Administrator` and `vm-web-01` as `Key Vault Secrets User`.

### Data Plane Verification from `vm-web-01` (IMDS Secret Retrieval)

Execute the following commands over SSH on `vm-web-01` to prove the VM can acquire an Entra ID token via IMDS and retrieve `SqlAdminPassword` without stored credentials (`<TODO: Confirm Linux OS and curl/jq availability on vm-web-01>`):

```bash
# 1. Request an Entra ID access token for Azure Key Vault from the local IMDS endpoint
ACCESS_TOKEN=$(curl -s -H "Metadata: true" \
  "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fvault.azure.net" \
  | jq -r '.access_token')

# 2. Retrieve the SqlAdminPassword secret over HTTPS using the Managed Identity token
curl -s -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  "https://kv-lab03-<yourname>.vault.azure.net/secrets/SqlAdminPassword?api-version=7.4" \
  | jq '{id: .id, enabled: .attributes.enabled}'
```

**Expected Output:**
```json
{
  "id": "https://kv-lab03-<yourname>.vault.azure.net/secrets/SqlAdminPassword/<version-id>",
  "enabled": true
}
```

---

## 8. Lab vs. Production Delta

| Architectural Dimension | Lab 03 Configuration (Cost-Optimized) | Enterprise Production Standard |
| :--- | :--- | :--- |
| **Database Compute & HA** | **Basic Tier (5 DTUs)**; single-instance SLA | **General Purpose / Business Critical** with **Zone Redundancy** enabled across Availability Zones |
| **Backup Redundancy** | **Locally-Redundant Storage (`LRS`)** (single datacenter) | **Zone-Redundant (`ZRS`)** or **Geo-Redundant (`RA-GRS`)** backups for regional disaster recovery |
| **Network Perimeter** | **Public Endpoints** (`All networks` on Key Vault; `Allow Azure services` + Client IP on SQL) | **Azure Private Endpoints** inside dedicated private subnets, **Private DNS Zones**, and public network access disabled |
| **Threat Detection & Auditing** | Microsoft Defender for SQL disabled; default portal diagnostics | **Microsoft Defender for SQL** enabled, SQL Auditing, and diagnostic logs streamed to **Log Analytics / Sentinel** |
| **Secret Lifecycle & Governance** | Static password, no expiration date, **Purge Protection disabled** | Automated secret rotation policies, strict expiration dates, and **Purge Protection enabled** |
| **Provisioning & State** | Manual Azure Portal GUI execution | Declarative IaC (**Terraform / Bicep**) deployed via CI/CD pipelines with remote state locking |

---

## 9. Lessons Learned

1. **Stopping a VM Does Not Eliminate Cloud Spend:** Deallocating `vm-db-01` leaves billable managed OS disks and static public IP addresses active. Retiring an IaaS workload requires explicitly deleting its dependent storage and network sub-resources.
2. **RBAC Key Vaults Default to Zero Data-Plane Access:** Unlike legacy Vault Access Policies, RBAC-enabled Key Vaults deny secret read/write operations even to the resource creator until an explicit `Key Vault Administrator` role assignment is configured and propagated.
3. **Portal Defaults Favor High-Availability SKUs Over Cost Caps:** Azure SQL creation workflows default to `Production` (Hyperscale) or promotional `Free Offer` (Serverless vCore) tiers. Dismissing promotional banners and explicitly selecting `Development` → `Basic (DTU)` prevents unintended vCore charges.
4. **Separation of Duties Between Provisioning and Runtime Identities:** Assigning `Key Vault Administrator` to human operators while scoping `vm-web-01` strictly to `Key Vault Secrets User` enforces least privilege and eliminates credential sprawl across compute hosts.
5. **Soft-Delete vs. Purge Protection Lifecycle Coupling:** Retaining mandatory Soft-Delete while keeping Purge Protection disabled preserves accidental deletion recovery during active work without blocking deterministic resource group teardown upon lab completion.

---

## 10. Teardown & Cost Control

Execute cleanup immediately after completing verification to prevent ongoing Azure SQL Database charges.

### Option A: Azure Portal Cleanup

1. Navigate to **Resource groups** → **`rg-lab03-[yourname]`**.
2. Click **Delete resource group**, enter `rg-lab03-[yourname]` to confirm, and click **Delete**. This removes `sql-server-[yourname]`, `sqldb-app`, and `kv-lab03-[yourname]` in a single operation.
3. *(Optional)* Delete **`rg-lab02-[yourname]`** only if you are **not** continuing to Lab 04.

### Option B: Azure CLI Deterministic Cleanup

```bash
# Delete all Lab 03 PaaS and Key Vault resources asynchronously
az group delete --name "rg-lab03-<yourname>" --yes --no-wait

# Optional: Purge the soft-deleted Key Vault if you plan to reuse the exact name within 90 days
az keyvault purge --name "kv-lab03-<yourname>" --location "eastus"

# Optional: Delete Lab 02 resource group ONLY if Lab 04 will not be executed
# az group delete --name "rg-lab02-<yourname>" --yes --no-wait
```
