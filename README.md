
---

![Control Plane and Data Plane Traffic Paths](image.jpeg)

## Objective

Migrate a self-managed database VM to Azure SQL Database, secure the SQL administrator password in Azure Key Vault, and authorize a web VM through a system-assigned managed identity.

By the end of this lab, you will have:

- Removed `vm-db-01`, its OS disk, and its network interface.
- Preserved `vm-web-01` and enabled its system-assigned managed identity.
- Deployed the `sqldb-app` Azure SQL Database.
- Deployed `kv-lab03-<yourname>` with Azure RBAC enabled.
- Stored the SQL administrator password as `SqlAdminPassword`.
- Assigned the VM identity the **Key Vault Secrets User** role.
- Confirmed database health through Azure Monitor metrics.
- Documented safe rollback and teardown paths.

## Architecture and traffic flow

> **Target runtime flow:** The sequence below describes the intended application architecture. This project configures and validates identity, RBAC, secret availability, and database resource health. It does not modify the web application, build a connection string, or establish an application-to-database session.

1. `vm-web-01` authenticates to Microsoft Entra ID through its system-assigned managed identity.
2. The VM requests `SqlAdminPassword` from `kv-lab03-<yourname>`.
3. Key Vault checks the VM identity's **Key Vault Secrets User** role assignment.
4. Key Vault returns the current secret value over TLS.
5. The workload uses the SQL login, retrieved password, logical server name, and database name to connect to `sqldb-app`.
6. The target design keeps the password out of the application source and the repository. Secure in-memory handling by the application is a production implementation requirement and is not configured by this SOP.

## Architectural Decision Record

- **Decision:** Use a managed database service. **Choice:** Azure SQL Database. **Why:** Removes database and OS maintenance from the lab. **Trade-off:** Provides less host-level control than SQL Server on a VM.

- **Decision:** Select a cost-effective database tier. **Choice:** Basic DTU tier. **Why:** Suitable for a low-traffic lab workload. **Trade-off:** Limited performance and resilience.

- **Decision:** Centralize secret management. **Choice:** Azure Key Vault Standard. **Why:** Keeps secrets out of application code. **Trade-off:** Adds an external dependency and RBAC propagation delays.

- **Decision:** Use a managed workload identity. **Choice:** System-assigned managed identity. **Why:** Azure manages the credential lifecycle automatically. **Trade-off:** The identity cannot be shared across resources.

- **Decision:** Implement centralized authorization. **Choice:** Azure RBAC. **Why:** Provides auditable and centralized access control. **Trade-off:** Role assignment changes may take time to propagate.

- **Decision:** Restrict VM access to secrets only. **Choice:** Key Vault Secrets User role. **Why:** Allows reading secret values without management permissions. **Trade-off:** The application must still handle secrets securely.

- **Decision:** Enable secret administration for the operator. **Choice:** Key Vault Administrator role. **Why:** Allows secret creation and inspection. **Trade-off:** Grants broader permissions than typically required in production.

- **Decision:** Simplify Key Vault connectivity. **Choice:** Public access from all networks. **Why:** Reduces lab networking complexity. **Trade-off:** Increases network exposure.

- **Decision:** Simplify SQL connectivity. **Choice:** Public SQL endpoint. **Why:** Enables straightforward access from the VM and workstation. **Trade-off:** Production environments should use private connectivity.

- **Decision:** Minimize backup complexity. **Choice:** Locally redundant storage (LRS). **Why:** Provides a simple backup option for the lab. **Trade-off:** No zone or regional resilience.

- **Decision:** Exclude advanced SQL security features from the lab. **Choice:** Defender for SQL not enabled. **Why:** Avoids additional costs in a temporary environment. **Trade-off:** Removes threat detection and vulnerability management capabilities.

## Scope

### In scope

- Azure portal deployment and configuration.
- Decommissioning the Lab 02 database VM.
- Azure SQL Database, logical SQL server, Azure Key Vault, managed identity, RBAC, and Azure Monitor.
- Validation, troubleshooting, rollback, and cleanup.

### Out of scope

- Migrating production data or schemas.
- Updating application source code to consume the secret.
- Establishing and validating an application-to-database SQL session.
- Configuring a production private endpoint or private DNS zone.
- Entra-only database authentication.
- Building a CI/CD pipeline or deploying Terraform/Bicep.

> **Important:** In a real migration, back up and inventory the source, deploy and validate the target, migrate and validate the data, complete an approved cutover, and decommission the source last. This course lab deletes `vm-db-01` first as a simulation and therefore does not provide a guaranteed rollback after the source disk is deleted.

## Security boundaries and blast radius

- The logical SQL server controls SQL authentication and firewall scope for `sqldb-app`.
- The Key Vault is the secret boundary. Anyone with suitable data-plane access may be able to retrieve stored secret values.
- The VM receives only the **Key Vault Secrets User** role at the vault scope.
- `rg-lab03-<yourname>` is the teardown boundary for the SQL and Key Vault resources.
- `vm-web-01` remains in `rg-lab02-<yourname>`, so deleting the Lab 03 resource group does not remove the web VM.
- Public network reachability is a sandbox shortcut, not a production design.

## Naming convention

Replace `<yourname>` with a short lowercase identifier. Azure SQL logical server and Key Vault names must be globally unique.

| Resource | Required name | Notes |

|---|---|---|

| Lab 02 resource group | `rg-lab02-<yourname>` | Contains `vm-web-01` and the old database VM resources |

| Lab 03 resource group | `rg-lab03-<yourname>` | Contains the new PaaS resources |

| Web VM | `vm-web-01` | Existing resource from Lab 02 |

| Old database VM | `vm-db-01` | Delete only after confirming the correct associated resources |

| SQL logical server | `sql-server-<yourname>` | Lowercase and globally unique |

| SQL database | `sqldb-app` | Use this exact name |

| Key Vault | `kv-lab03-<yourname>` | Globally unique |

| Key Vault secret | `SqlAdminPassword` | Letters and numbers; no spaces |

| Preferred region | `East US` | Use the closest permitted US region if unavailable |

## Prerequisites

### Azure access

- Active Azure subscription.
- Permission to create resource groups, Azure SQL resources, Key Vaults, and role assignments.
- Permission to modify the identity of `vm-web-01`.
- Permission to delete `vm-db-01`, its OS disk, and its NIC.
- Permission to assign yourself **Key Vault Administrator** and assign the VM **Key Vault Secrets User**.

Recommended built-in roles vary by scope and organizational policy. At minimum, the operator needs resource creation/update permissions plus `Microsoft.Authorization/roleAssignments/write` at the Key Vault scope or a parent scope.

### Existing resources

- Lab 02 is complete.
- `vm-web-01` exists in `rg-lab02-<yourname>`.
- `vm-web-01` is running.
- `vm-db-01` exists if you will perform the decommission phase.


## Phase 0: Pre-change validation

1. Open the [Azure portal](https://portal.azure.com/).
2. In the top search bar, enter **Resource groups**.
3. Open `rg-lab02-<yourname>`.
4. Confirm `vm-web-01` is present.
5. Open `vm-web-01` and confirm **Status** is **Running**.
6. If stopped, select **Start** and wait for **Running**.
7. Return to the resource group and confirm the resources associated with `vm-db-01`.
8. Record the VM name, OS disk name, NIC name, subscription, region, and resource group.

### Acceptance criteria

- `vm-web-01` exists and is running.
- The operator has identified the exact disk and NIC linked to `vm-db-01`.
- No production data depends on `vm-db-01`.

## Phase 1: Decommission the old database VM

> **Destructive operation:** Do not delete the resource group or `vm-web-01`.

1. In the Azure portal, select **Resource groups**.
2. Open `rg-lab02-<yourname>`.
3. Locate `vm-db-01`.
4. Locate its OS disk, typically named similar to `vm-db-01_OsDisk_...`.
5. Locate its NIC, typically named `vm-db-01-nic` or `vm-db-01VMNic`.
6. If ownership is unclear, open the disk or NIC and inspect **Overview** before continuing.
7. Select only:
- `vm-db-01`
- the OS disk attached to `vm-db-01`
- the NIC attached to `vm-db-01`
1. Select **Delete**.
2. Review the selected resource list carefully.
3. Complete the confirmation requested by the portal.
4. Select **Delete**.
5. Wait for the notifications pane to report completion.
6. Refresh the resource group.

### Verify

- `vm-db-01`, its OS disk, and its NIC no longer appear.
- `vm-web-01` and its dependent resources remain.

```bash
az resource list \


--resource-group "$RG_LAB02" \


--query "[?contains(name, 'vm-db-01')].[name,type]" \


--output table
```

Expected result: no rows for the deleted database VM resources.

## Phase 2: Deploy Azure SQL Database

### 2.1 Open the correct creation workflow

1. In the portal search bar, enter **SQL databases**.
2. Select **SQL databases**, not **SQL servers**.
3. Open the dropdown beside **+ Create**.
4. Select **SQL database**.
5. If a free-offer banner is applied and the lab requires Basic DTU, select **Advanced configuration** or **Remove offer** until the banner disappears.

> **Cost control:** Review the displayed estimate before deployment. Portal offers, available tiers, and pricing can vary by subscription and region.

### 2.2 Basics tab

1. **Subscription:** select the intended lab subscription.
2. **Resource group:** select **Create new**.
3. Enter `rg-lab03-<yourname>` and select **OK**.
4. **Database name:** clear any generated value and enter `sqldb-app`.
5. Under **Server**, select **Create new**.
6. In the server panel, configure:
- **Server name:** `sql-server-<yourname>`
- **Location:** `(US) East US`, or the approved alternative
- **Authentication method:** **Use SQL authentication**
- **Server admin login:** `sqladmin`
- **Password:** enter a strong, unique password
- **Confirm password:** enter the same value
1. Select **OK**.
2. **Want to use SQL elastic pool?** Select **No**.
3. **Workload environment:** select **Development** if displayed.
4. Under **Compute + storage**, select **Configure database**.
5. Choose **DTU-based**.
6. Select **Basic**.
7. Review the cost summary.
8. Select **Apply**.
9. If **Behavior when free offer limit reached** appears, select **Auto-pause the database until next month**.
10. Under **Backup storage redundancy**, select **Locally-redundant backup storage (LRS)**.

> **Why:** A DTU is a bundled measure of database compute and I/O capacity. The Basic tier is intentionally small for this lab. Do not treat it as a production sizing recommendation.

### 2.3 Networking tab

1. Select **Networking**.
2. Set **Connectivity method** to **Public endpoint**.
3. Set **Allow Azure services and resources to access this server** to **Yes**.
4. Set **Add current client IP address** to **Yes**.
5. Leave **Connection policy** at **Default**.
6. Leave **Minimum TLS version** at **TLS 1.2**.

> **Lab exception:** The public endpoint and **Allow Azure services and resources to access this server** setting reduce setup complexity but are not scoped to `vm-web-01`. Other Azure-hosted resources can reach the SQL public endpoint and attempt authentication. SQL authentication and authorization still apply. Use a private endpoint or narrowly scoped virtual-network and firewall rules in production.

### 2.4 Security tab

1. Select **Security**.
2. For **Enable Microsoft Defender for SQL**, select **Not now** for this temporary lab.
3. Leave other security settings at their defaults unless organizational policy requires different values.

### 2.5 Additional settings tab

1. Select **Additional settings**.
2. Set **Use existing data** to **None**.
3. Leave **Collation** as `SQL_Latin1_General_CP1_CI_AS`.
4. Leave **Maintenance window** at the system default.

### 2.6 Review and create

1. Select **Review + create**.
2. Confirm:
- Resource group is `rg-lab03-<yourname>`.
- Database is `sqldb-app`.
- Server is `sql-server-<yourname>`.
- Selected tier is **Basic** when that option is available.
- Region is correct.
- The estimated cost is acceptable.
1. Select **Create**.
2. Wait for deployment to complete.
3. Select **Go to resource**.

### Verify

The database Overview page must show:

- Database name: `sqldb-app`
- Correct logical server
- Status: **Online**

```bash
az sql db show \


--resource-group "$RG_LAB03" \


--server "$SQL_SERVER" \


--name "$SQL_DATABASE" \


--query "{name:name,status:status,sku:sku.name,tier:sku.tier,location:location}" \


--output table
```

## Phase 3: Deploy Azure Key Vault

### 3.1 Basics tab

1. In the portal search bar, enter **Key vaults**.
2. Select **Key vaults**.
3. Select **+ Create**.
4. **Subscription:** select the lab subscription.
5. **Resource group:** select `rg-lab03-<yourname>`.
6. **Key vault name:** enter `kv-lab03-<yourname>`.
7. **Region:** select the same region used for the SQL resources where practical.
8. **Pricing tier:** select **Standard**.
9. Leave **Soft-delete** enabled.
10. Leave the displayed retention period unchanged.
11. Leave **Purge protection** disabled for this disposable lab unless policy requires it.

> **Warning:** Purge protection is recommended for important production vaults. This lab leaves it disabled so the environment can be fully removed during teardown.

### 3.2 Access configuration tab

1. Select **Access configuration**.
2. Set **Permission model** to **Azure role-based access control**.
3. Leave these resource-access options unchecked:
- Azure Virtual Machines for deployment
- Azure Resource Manager for template deployment
- Azure Disk Encryption for volume encryption

### 3.3 Networking tab

1. Select **Networking**.
2. Enable public access.
3. Select **Allow access from all networks**.
4. Do not create a private endpoint for this lab.

### 3.4 Review and create

1. Select **Review + create**.
2. Confirm the resource group, name, region, pricing tier, permission model, and network configuration.
3. Select **Create**.
4. Wait for deployment to complete.
5. Select **Go to resource**.
6. Record the **Vault URI** from Overview.

### Verify

```bash
az keyvault show \


--name "$KEY_VAULT" \


--resource-group "$RG_LAB03" \


--query "{name:name,location:location,rbac:properties.enableRbacAuthorization,vaultUri:properties.vaultUri,publicAccess:properties.publicNetworkAccess}" \


--output table
```

Expected: `rbac` is `true`.

## Phase 3A: Grant the operator Key Vault data-plane access

With Azure RBAC enabled, creating the vault does not automatically grant the creator permission to manage secret values.

1. In `kv-lab03-<yourname>`, select **Access control (IAM)**.
2. Select **+ Add** > **Add role assignment**.
3. On **Role**, search for **Key Vault Administrator**.
4. Select **Key Vault Administrator** and select **Next**.
5. On **Members**, set **Assign access to** to **User, group, or service principal**.
6. Select **+ Select members**.
7. Search for your Azure account.
8. Select the correct account and choose **Select**.
9. Select **Review + assign**.
10. Select **Review + assign** again.
11. Wait for the assignment to propagate.
12. Open **Objects** > **Secrets**.
13. Refresh until the authorization warning no longer appears.

## Phase 4: Store the SQL password as a secret

1. In the Key Vault menu, select **Objects** > **Secrets**.
2. Select **+ Generate/Import**.
3. Configure:
- **Upload options:** Manual
- **Name:** `SqlAdminPassword`
- **Secret value:** the SQL administrator password created in Phase 2
- **Content type:** blank
- **Activation date:** unset
- **Expiration date:** unset for the lab
- **Enabled:** Yes
- **Tags:** optional
1. Select **Create**.
2. Select `SqlAdminPassword`.
3. Select the current version and confirm the version is enabled.

> **Secret handling:** Do not reveal the value in screenshots, shell output, logs, pull requests, or documentation.

### Verify without exposing the value

```bash
az keyvault secret show \


--vault-name "$KEY_VAULT" \


--name "$SECRET_NAME" \


--query "{id:id,enabled:attributes.enabled,created:attributes.created}" \


--output table
```

Expected: the secret exists and `enabled` is `true`. Do not query or print the `value` field.

## Phase 5: Enable managed identity and grant secret-read access

### Part A: Enable the VM's system-assigned managed identity

1. Open **Resource groups** > `rg-lab02-<yourname>`.
2. Select `vm-web-01`.
3. In the VM menu, select **Identity** under **Security**. Use the menu search box if necessary.
4. Stay on **System assigned**.
5. Change **Status** from **Off** to **On**.
6. Select **Save**.
7. In the confirmation dialog, select **Yes**.
8. Wait for the **Object (principal) ID** to appear.
9. Record the principal ID for validation.

#### Read-only identity verification

```bash
az vm identity show \


--resource-group "$RG_LAB02" \


--name "$WEB_VM" \


--query "{type:type,principalId:principalId}" \


--output table
```

#### CLI alternative to the portal identity procedure

Use this mutation command instead of the portal steps, not in addition to them:

```bash
WEB_VM_PRINCIPAL_ID=$(az vm identity assign \


--resource-group "$RG_LAB02" \


--name "$WEB_VM" \


--query principalId \


--output tsv)


  

printf 'VM principal ID: %s\n' "$WEB_VM_PRINCIPAL_ID"
```

### Part B: Assign Key Vault Secrets User

1. Open `kv-lab03-<yourname>`.
2. Select **Access control (IAM)**.
3. Select **+ Add** > **Add role assignment**.
4. Search for and select **Key Vault Secrets User**.
5. Select **Next**.
6. Set **Assign access to** to **Managed identity**.
7. Select **+ Select members**.
8. Select the lab subscription.
9. For **Managed identity**, select **Virtual machine**.
10. Select `vm-web-01`.
11. Choose **Select**.
12. Select **Next**.
13. Confirm:
- Role: **Key Vault Secrets User**
- Scope contains `kv-lab03-<yourname>`
- Member name: `vm-web-01`
- Member type: Virtual machine
1. Select **Review + assign**.
2. Select **Review + assign** again.
3. Wait for propagation.
4. On **Access control (IAM)**, select **Role assignments**.
5. Confirm `vm-web-01` has **Key Vault Secrets User**.

Optional CLI equivalent:

```bash
KEY_VAULT_ID=$(az keyvault show \


--name "$KEY_VAULT" \


--resource-group "$RG_LAB03" \


--query id \


--output tsv)


  

WEB_VM_PRINCIPAL_ID=$(az vm identity show \


--resource-group "$RG_LAB02" \


--name "$WEB_VM" \


--query principalId \


--output tsv)


  

az role assignment create \


--assignee-object-id "$WEB_VM_PRINCIPAL_ID" \


--assignee-principal-type ServicePrincipal \


--role "Key Vault Secrets User" \


--scope "$KEY_VAULT_ID"
```

### Verify the role assignment

```bash
az role assignment list \


--assignee "$WEB_VM_PRINCIPAL_ID" \


--scope "$KEY_VAULT_ID" \


--query "[?roleDefinitionName=='Key Vault Secrets User'].{role:roleDefinitionName,scope:scope,principalId:principalId}" \


--output table
```

## Phase 6: Validate database observability

1. In the portal search bar, enter **SQL databases**.
2. Select **SQL databases**.
3. Select `sqldb-app`.
4. Confirm the page subtitle identifies the resource as a **SQL database**, not a SQL server.
5. In **Overview**, inspect the pricing tier.
6. Expand **Monitoring** and select **Metrics**.
7. For a Basic DTU database:
- **Metric:** DTU percentage
- **Aggregation:** Max
1. For a General Purpose serverless database:
- **Metric:** CPU percentage
- **Aggregation:** Max
1. Select an appropriate time range that includes the deployment.
2. Confirm the chart renders without an error.
3. If no data is visible immediately, wait several minutes and refresh.

### Acceptance criteria

- `sqldb-app` is Online.
- The Metrics page renders a line or valid data points without an error.
- The metric matches the deployed purchasing model.

## Phase 7: Control-plane and identity smoke tests

> These checks validate Azure resource state, managed identity, RBAC, and secret retrieval. They do not prove application-to-database connectivity. A true end-to-end test would also validate DNS resolution, TCP 1433 reachability, SQL authentication, connection to `sqldb-app`, and a simple query such as `SELECT 1`.

### Test 1: Resource inventory

```bash
az resource list \


--resource-group "$RG_LAB03" \


--query "[].{name:name,type:type,location:location}" \


--output table
```

Expected inventory includes the SQL logical server, `sqldb-app`, and `kv-lab03-<yourname>`.

### Test 2: Database state

```bash
az sql db show \


--resource-group "$RG_LAB03" \


--server "$SQL_SERVER" \


--name "$SQL_DATABASE" \


--query "{status:status,name:name,server:managedBy}" \


--output json
```

Expected: `status` is `Online`.

### Test 3: Managed identity

```bash
az vm identity show \


--resource-group "$RG_LAB02" \


--name "$WEB_VM" \


--query "{type:type,principalId:principalId}" \


--output json
```

Expected: identity type includes `SystemAssigned` and `principalId` is non-empty.

### Test 4: Secret metadata

```bash
az keyvault secret show \


--vault-name "$KEY_VAULT" \


--name "$SECRET_NAME" \


--query "{enabled:attributes.enabled,id:id}" \


--output json
```

Expected: `enabled` is `true`; the response must not be used to print the secret value.

### Test 5: RBAC assignment

```bash
az role assignment list \


--assignee "$WEB_VM_PRINCIPAL_ID" \


--scope "$KEY_VAULT_ID" \


--query "[?roleDefinitionName=='Key Vault Secrets User'].roleDefinitionName" \


--output tsv
```

Expected output:

```other
Key Vault Secrets User
```

### Optional runtime secret retrieval test

Run this only from `vm-web-01`, after signing in through the VM identity, and do not print the secret value. The VM identity can have Key Vault data-plane access without permission to enumerate Azure subscriptions; `--allow-no-subscriptions` permits sign-in in that configuration:

```bash
az login --identity --allow-no-subscriptions 1>/dev/null


  

SECRET_ID=$(az keyvault secret show \


--vault-name "$KEY_VAULT" \


--name "$SECRET_NAME" \


--query id \


--output tsv)


  

if [ -n "$SECRET_ID" ]; then


echo "PASS: VM identity can retrieve the Key Vault secret without printing its value."


else


echo "FAIL: The Key Vault secret could not be retrieved."


exit 1


fi
```

> **Security note:** `az keyvault secret show` performs a data-plane secret retrieval even though the `--query id` filter prints only the secret identifier. Application integration must hold the returned value only in memory and must not log it.

---

## Rollback and recovery

## If SQL deployment fails before `vm-db-01` is deleted

1. Stop the change.
2. Preserve `vm-db-01`.
3. Review the deployment error under the resource group's **Deployments** page.
4. Correct naming, permissions, quota, region, or tier selection.
5. Retry deployment.

## If `vm-db-01` was deleted too early

Deleting the VM and associated disk is not an application rollback. Recovery depends on available backups, snapshots, exported data, or soft-delete capabilities configured before deletion.

1. Stop further cleanup.
2. Check whether a disk snapshot, backup recovery point, SQL backup, export, or retained disk exists.
3. Restore the source system from the available recovery artifact.
4. Revalidate application connectivity before resuming the migration.

> **Control improvement:** Production migrations require a tested backup, restore procedure, data-migration plan, cutover window, and explicit go/no-go approval before decommissioning.

## Revoke VM access to Key Vault

```bash
ROLE_ASSIGNMENT_ID=$(az role assignment list \


--assignee "$WEB_VM_PRINCIPAL_ID" \


--scope "$KEY_VAULT_ID" \


--role "Key Vault Secrets User" \


--query "[0].id" \


--output tsv)


  

if [ -n "$ROLE_ASSIGNMENT_ID" ]; then


az role assignment delete --ids "$ROLE_ASSIGNMENT_ID"


fi
```

## Disable the VM managed identity

Only perform this if no other workload on the VM depends on the identity:

```bash
az vm identity remove \


--resource-group "$RG_LAB02" \


--name "$WEB_VM"
```

## Delete only the Lab 03 resources

```bash
az group delete \


--name "$RG_LAB03" \


--yes \


--no-wait
```

This removes resources in `rg-lab03-<yourname>`. It does not remove `vm-web-01` from the Lab 02 resource group.

---

## Troubleshooting matrix

| Symptom | Likely root cause | Resolution |

|---|---|---|

| SQL deployment reports the server name is unavailable | Logical server DNS name is already in use | Choose a more unique lowercase suffix and retry |

| Database is on a serverless free tier | Free offer remained applied or a different offer was selected | Continue with the deployed tier for the lab or redeploy after verifying the intended purchasing model; always review the cost estimate |

| DTU metric is unavailable | Database uses a vCore/serverless tier instead of DTU | Use CPU percentage for the monitoring exercise |

| `vm-web-01` is absent from managed identities | Identity is not enabled, was not saved, or has not propagated | Return to VM **Identity**, confirm **System assigned: On**, save, wait, and retry |

| Key Vault shows an RBAC authorization error for the operator | Operator lacks data-plane access | Assign **Key Vault Administrator** at the vault scope and wait for propagation |

| VM receives `Forbidden` from Key Vault | Role assignment is missing, assigned to the wrong principal, or still propagating | Confirm the VM principal ID and **Key Vault Secrets User** assignment at the vault scope |

| Secret is listed but cannot be used | Secret version is disabled or the application references the wrong name | Enable the current version and use exact name `SqlAdminPassword` |

| Metrics page has no data | Resource is new or the selected time range excludes deployment | Wait, refresh, and adjust the time range |

| Database name is wrong | Generated value was not cleared during creation | Delete and recreate the lab database with exact name `sqldb-app`; Azure database renaming is not part of this SOP |

| Client cannot connect to SQL | Client IP changed, firewall rule is absent, or hostname/login is wrong | Update the server firewall rule and verify server FQDN, login, database, and TLS settings |

| Key Vault name or SQL server name fails validation | Name is not globally unique or violates naming rules | Add a unique lowercase suffix while retaining the naming intent |

| Resource group deletion leaves a recoverable Key Vault name | Soft-deleted vault remains retained | Recover or purge the vault only when authorized; never purge a production vault casually |

---

## Lab completion checklist

- [ ] `vm-db-01`, its OS disk, and its NIC are removed from `rg-lab02-<yourname>`.
- [ ] `vm-web-01` remains present and running.
- [ ] `rg-lab03-<yourname>` exists.
- [ ] SQL logical server `sql-server-<yourname>` exists.
- [ ] Database `sqldb-app` is Online.
- [ ] The database tier and cost were reviewed.
- [ ] Key Vault `kv-lab03-<yourname>` exists with Azure RBAC enabled.
- [ ] `SqlAdminPassword` exists and its current version is enabled.
- [ ] System-assigned managed identity is enabled on `vm-web-01`.
- [ ] `vm-web-01` has **Key Vault Secrets User** at the Key Vault scope.
- [ ] The operator has the required Key Vault data-plane role.
- [ ] Azure Monitor metrics render successfully.
- [ ] No password appears in the repository, terminal output, screenshots, or logs.

---

## Decommissioning and cost cleanup

### Delete Lab 03

> **Key Vault soft-delete warning:** Deleting the resource group can leave the Key Vault in a soft-deleted state. Reusing the same vault name may require recovery or an authorized purge. Never purge a production vault casually.

1. In the portal, open **Resource groups**.
2. Select `rg-lab03-<yourname>`.
3. Select **Delete resource group**.
4. Enter the resource group name when prompted.
5. Confirm deletion.
6. Monitor notifications until the delete request is accepted.
7. Refresh **Resource groups** and confirm the group no longer appears.

### Optional: Delete Lab 02

Delete `rg-lab02-<yourname>` only after confirming no later lab depends on `vm-web-01`.

> **Do not delete Lab 02 resources if they are prerequisites for Lab 04.**

### Post-cleanup validation

```bash
az group exists --name "$RG_LAB03"
```

Expected output after deletion completes:

```other
false
```

---

## Key lessons learned

1. **PaaS changes the operational responsibility boundary.** Azure manages the database platform, while the customer still owns database design, identity, network exposure, monitoring, and data protection decisions.
2. **Logical server and database names are different.** The server hosts policies and connectivity; `sqldb-app` is the database.
3. **DNS-backed resource names require uniqueness.** Key Vault and SQL logical server names may need an additional unique suffix.
4. **RBAC has separate control-plane and data-plane implications.** Creating a vault does not guarantee permission to read or create secrets.
5. **Managed identity removes stored workload credentials.** The VM authenticates as an Azure resource identity rather than with an embedded client secret.
6. **Secret retrieval is not secret lifecycle management.** Production requires rotation, expiration, version handling, and safe application refresh behavior.
7. **Network reachability is not authorization.** Public access does not bypass Microsoft Entra authentication and RBAC, but it does increase exposure and should be minimized.
8. **Portal offers affect available purchasing models.** Always verify the deployed SKU and displayed cost instead of assuming the wizard selected the intended tier.
9. **Resource deletion order matters.** Verify migration and recovery before removing source systems.
10. **Observability starts at deployment.** A resource is not operationally complete until health metrics, logs, alerts, and ownership are defined.

---

## Production readiness and what I would do differently

| Lab implementation | Production implementation |

|---|---|

| SQL authentication with a stored admin password | Prefer Microsoft Entra authentication and workload identities where application and database support permit it |

| Public SQL endpoint | Private endpoint, private DNS, explicit subnet design, and public network access disabled |

| Key Vault accessible from all networks | Private endpoint or tightly restricted firewall/network perimeter |

| One broad operator role | Privileged Identity Management, just-in-time activation, break-glass controls, and separation of duties |

| Secret without expiration | Rotation policy, expiration, version rollover, monitoring, and tested application refresh |

| Basic lab database tier | Capacity testing, service-level objectives, zone/region strategy, failover design, and documented RTO/RPO |

| LRS backup option | Backup redundancy selected from business continuity and compliance requirements |

| Defender for SQL omitted | Evaluate and enable applicable threat protection and vulnerability assessment |

| Manual portal deployment | Terraform or Bicep modules with pull-request review, linting, plan validation, and policy checks |

| Manual role assignment | Declarative least-privilege RBAC with stable scopes and managed identities |

| Visual metric check | Azure Monitor alerts, Log Analytics, diagnostic settings, dashboards, runbooks, and on-call ownership |

| Destructive manual teardown | Environment lifecycle automation with protection for persistent data and explicit approvals |

## Recommended Infrastructure as Code structure

```other
infra/


|-- environments/


| |-- dev/


| |-- test/


| `-- prod/


|-- modules/


| |-- sql-database/


| |-- key-vault/


| |-- managed-identity/


| |-- private-endpoint/


| `-- monitoring/


`-- pipelines/


|-- validate.yml


|-- plan.yml


`-- apply.yml
```

## Recommended CI/CD controls

1. Format and lint Terraform/Bicep.
2. Scan for hardcoded secrets.
3. Validate templates and provider versions.
4. Run policy-as-code checks.
5. Produce a reviewed deployment plan.
6. Require approval for production apply.
7. Use OIDC/workload federation instead of stored pipeline credentials.
8. Run post-deployment smoke tests.
9. Publish deployment evidence and rollback instructions.

## Recommended observability baseline

- Diagnostic settings for Key Vault and Azure SQL.
- Central Log Analytics workspace.
- Alerts for authentication failures, throttling, high DTU/CPU usage, storage pressure, failed connections, and availability events.
- Activity Log alerts for role assignments, firewall changes, Key Vault networking changes, and resource deletion.
- Dashboards with service-level indicators and owner/runbook links.

---

## Reference documentation

- [Create and manage Azure SQL servers and single databases](https://learn.microsoft.com/en-us/azure/azure-sql/database/single-database-manage?view=azuresql)
- [Azure SQL Database DTU-based purchasing model](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tiers-dtu?view=azuresql)
- [Azure Key Vault RBAC guide](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)
- [Authenticate to Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/authentication)
- [Configure Azure Key Vault network security](https://learn.microsoft.com/en-us/azure/key-vault/general/network-security)
- [Integrate Key Vault with Azure Private Link](https://learn.microsoft.com/en-us/azure/key-vault/general/private-link-service)
- [Use Azure Key Vault with a virtual machine](https://learn.microsoft.com/en-us/azure/key-vault/general/tutorial-net-virtual-machine)

---

