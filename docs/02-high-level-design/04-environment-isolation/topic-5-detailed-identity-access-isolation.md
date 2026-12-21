# ShopEasy — HLD-04 (Topic 5): Detailed Identity and Access Isolation

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Date:** 21 December 2026  
**Phase:** High-Level Design — Environment Isolation and Architecture  
**Version:** 1.0 (Draft for Review)  
**Status:** Proposed design; **25 new decisions (`HLD04-36`–`HLD04-60`)** proposed (**60 total in HLD-04**). No Azure resources deployed or validated yet.  
**Parent Doc:** [HLD-04: Environment Isolation and Architecture](./README.md)  
**Previous Discussion:** [Topic 4 — Detailed Network Isolation (`HLD04-16`–`HLD04-35`)](./topic-4-detailed-network-isolation.md)  
**Related Design Area:** [ALZ Design Areas 1 & 2 — Billing, Entra Tenant & IAM Reference](../02-azure-landing-zone/design-areas-1-2-iam-reference.md)

> **Main Architectural Question:**  
> *Even if someone establishes network connectivity to a production resource, how do we ensure that they cannot access or modify it without authorization?*  
>  
> *(We have already covered the fundamentals of IAM in HLD-02. Today, we focus specifically on applying those concepts to ShopEasy environment isolation.)*

---

## 1. Today's Meeting Agenda

| # | Concept |
|---|---|
| 1 | Network security vs. identity security |
| 2 | Authentication and authorization |
| 3 | Environment-specific identity architecture |
| 4 | Microsoft Entra ID groups |
| 5 | Azure RBAC and permission boundaries |
| 6 | Managed identity isolation |
| 7 | Service principals and workload identity federation |
| 8 | Azure DevOps service connections |
| 9 | Database access isolation |
| 10 | Production privileged access |
| 11 | Terraform identity architecture |
| 12 | Security validation |
| 13 | Architectural decisions (`HLD04-36`–`HLD04-60`) |

---

## 2. Network Security vs. Identity Security

### Real-Life Example — Production Server Room Checkpoints
Imagine ShopEasy operates from a corporate office containing a production server room. To enter the server room, you must pass through **three independent security checkpoints**:

```mermaid
flowchart LR
    E["Employee / App"] --> C1["Checkpoint 1: Network Connectivity<br/><i>Can you physically reach the server room?</i><br/>Azure: VNet, NSG, Firewall, Routing"]
    C1 --> C2["Checkpoint 2: Authentication (AuthN)<br/><i>Can you prove who you are?</i><br/>Azure: Microsoft Entra ID"]
    C2 --> C3["Checkpoint 3: Authorization (AuthZ)<br/><i>Are you permitted to perform this action?</i><br/>Azure: Azure RBAC / Data-Plane Permissions"]
    C3 --> R["Authorized Resource Access"]
```

Passing one checkpoint does **not** automatically allow you to pass the remaining checkpoints. For example, a developer might have network connectivity to a production SQL server and a valid Entra ID account, but without appropriate database permissions, the developer cannot read production customer records.

This is an example of **Defense in Depth** and **Zero Trust Architecture**.

### 2.1 Access Scenario — Can a DEV User Access PROD SQL?

| Network Connectivity Available | Valid Authenticated Identity | Required Production DB Permission | Result |
|---|---|---|---|
| Yes | Yes | **No** | **Access Denied** — lacks required database permission |
| Yes | Yes | Yes | Access Allowed |
| No | Yes | Yes | Access Denied — blocked at network layer |
| Yes | No | — | Access Denied — failed authentication |

> **Most Important Lesson:** *Network connectivity does **not** equal resource permission.*

---

## 3. ShopEasy Identity Architecture

In our project, we will manage three major categories of identities inside our **existing single Microsoft Entra ID tenant**:

```mermaid
flowchart TB
    Entra["Microsoft Entra ID<br/><i>Existing Organizational Identity Tenant</i>"]
    Entra --> H["Human Identities<br/><i>Developers, QA, DevOps & Admins</i>"]
    Entra --> W["Workload Identities<br/><i>Applications & Azure Services</i>"]
    Entra --> A["Automation Identities<br/><i>Terraform & Azure DevOps Pipelines</i>"]
```

| Identity Category | ShopEasy Example | Preferred Mechanism |
|---|---|---|
| **Human identity** | DevOps engineer | Entra ID user and groups |
| **Application identity** | Backend API | Managed identity |
| **Infrastructure automation** | Terraform pipeline | Federated workload identity |
| **Application deployment** | Azure DevOps CD pipeline | Federated workload identity |
| **Customer identity** | ShopEasy customer | Separate application authentication design |

We will reuse our existing Microsoft Entra tenant. We do **not** need three separate Entra tenants for `DEV`, `UAT`, and `PROD`. Instead, we will create separate identity and authorization boundaries within the existing tenant.

---

## 4. Microsoft Entra ID Group-Based Isolation

Suppose our organization has 20 developers, 10 QA engineers, and 5 DevOps engineers. Assigning Azure permissions individually to every employee becomes difficult to maintain when people join, leave, or change teams.

### 4.1 Without Group-Based Access
- **Illustrative individual role assignments:** 12 separate role assignments for just 4 users across 3 resource scopes.
- Becomes error-prone and hard to audit as employees join, leave, or change responsibilities.

### 4.2 With Group-Based Access
- **3 resource role assignments**, with user access managed cleanly through group membership.
- When a new developer joins ShopEasy, we add that developer to the appropriate group rather than creating multiple individual Azure role assignments.

### 4.3 Proposed ShopEasy Entra ID Groups (9 Groups)

| Security Group | Purpose |
|---|---|
| `grp-shopeasy-dev-developers` | Development team access |
| `grp-shopeasy-dev-devops` | `DEV` infrastructure management |
| `grp-shopeasy-uat-testers` | `UAT` testing access |
| `grp-shopeasy-uat-devops` | `UAT` infrastructure management |
| `grp-shopeasy-prod-readers` | Approved production read access |
| `grp-shopeasy-prod-operators` | Controlled production operations |
| `grp-shopeasy-security` | Security assessment |
| `grp-shopeasy-monitoring` | Monitoring and troubleshooting |
| `grp-shopeasy-platform-admins` | Scoped shared platform administration |

*(Actual group names and membership will be aligned with existing organizational standards.)*

---

## 5. Azure RBAC and Environment Permission Boundaries

Remember the fundamental RBAC formula: **`Security Principal + Role + Scope`**

| RBAC Component | Value |
|---|---|
| **Identity** | `grp-shopeasy-dev-devops` |
| **Role** | `Contributor` |
| **Scope** | `rg-shopeasy-dev-app-cin` |

This assignment allows the group to manage applicable resources within the `DEV` application resource group. It does **not**, by itself, provide permissions to the `PROD` subscription.

### 5.1 Common Azure Built-in Roles

| Role | Responsibility |
|---|---|
| **Owner** | Manage resources and assign Azure RBAC roles |
| **Contributor** | Manage resources but cannot assign Azure RBAC roles |
| **Reader** | View resource configurations |
| **Network Contributor** | Manage networking resources |
| **Monitoring Reader** | View monitoring information |
| **Security Reader** | View applicable security information |
| **Key Vault Secrets User** | Read secret contents under the Key Vault RBAC model |
| **Storage Blob Data Contributor** | Read, write, and delete blob data |
| **Role Based Access Control Administrator** | Manage Azure RBAC assignments, subject to applicable conditions |

> **Beginner Mistake:** Assigning `Owner` or `Contributor` everywhere simply to make deployments easier violates the **principle of least privilege**.

### 5.2 Proposed ShopEasy Human Access Matrix

| Team | DEV | UAT | PROD |
|---|---|---|---|
| **Developers** | Scoped | Reader* | None |
| **QA team** | Reader* | Testing* | None |
| **DevOps** | Scoped | Scoped | Reader / JIT |
| **Operations** | Monitor | Monitor | Monitor |
| **Security** | Security | Security | Security |
| **Platform** | As needed | As needed | As needed |

*\*Where required. Application testing permissions are separate from Azure infrastructure permissions. **JIT** means Just-in-Time access.*

### 5.3 RBAC Scope Lesson (Example Check)
Suppose a user is assigned **`Owner`** at **`DEV` resource group scope** and attempts to **delete a `PROD` resource**:
- Role permits operation? **Yes** (`Owner` allows delete).
- Resource within assigned scope? **No** (`PROD` is outside `DEV` resource group).
- **Result:** **Authorization Denied** *(simplified management-plane simulation, assuming no other assignments, deny assignments, policies, or locks)*.

This demonstrates why **RBAC scope is just as important as the role itself**.

---

## 6. Managed Identity Isolation

Suppose our ShopEasy backend needs to connect to Azure SQL, retrieve a secret from Key Vault, and read product images from Blob Storage.

A traditional approach stores credentials in application configuration (insecure!):
```text
DatabaseUsername = shopeasy-admin
DatabasePassword = <password>
StorageAccountKey = <storage-key>
```
This introduces credential leakage, password rotation, and secret management risks. Instead, we prefer **managed identities** wherever supported.

### 6.1 How Managed Identity Works

```mermaid
flowchart LR
    App["ShopEasy Backend<br/><i>(with Managed Identity)</i>"] -->|"1. Request access token"| Entra["Microsoft Entra ID"]
    Entra -->|"2. Issue token"| App
    App -->|"3. Present token"| SQL["Azure SQL<br/><i>(Permission check)</i>"]
    App -->|"3. Present token"| KV["Key Vault<br/><i>(Permission check)</i>"]
    App -->|"3. Present token"| Blob["Blob Storage<br/><i>(Permission check)</i>"]
```

The application does not maintain a long-lived password. However, **creating a managed identity does not automatically grant access**—we must still explicitly grant it the required permissions.

### 6.2 System-Assigned vs. User-Assigned Managed Identity

| Feature | System-Assigned | User-Assigned |
|---|---|---|
| **Lifecycle** | Linked to Azure resource | Independent Azure resource |
| **Creation** | Enabled on supported resource | Created separately |
| **Reusability** | Associated with one resource | Can be assigned to multiple supported resources |
| **Resource deletion** | Identity deleted with resource | Identity can remain |
| **Suitable use** | Individual application resource | Stable identity across workload replacement |

For ShopEasy, we will evaluate **user-assigned managed identities** where a stable identity is useful across infrastructure replacement or redeployment. We will **not** reuse a production managed identity in `DEV` or `UAT`.

### 6.3 Proposed Environment-Specific Managed Identities

| Managed Identity | Intended Responsibility |
|---|---|
| `id-shopeasy-dev-backend-cin` | `DEV` backend resource access |
| `id-shopeasy-uat-backend-cin` | `UAT` backend resource access |
| `id-shopeasy-prod-backend-cin` | `PROD` backend resource access |
| `id-shopeasy-prod-backend-sin` | `PROD DR` backend resource access |

*(Initial examples; we may create additional identities for individual microservices, background workers, and image-pull operations. A payment service, for example, should not automatically receive every permission granted to an order-processing service.)*

---

## 7. Management Plane vs. Data Plane

Assigning `Contributor` access to a Storage Account does **not** automatically grant direct Entra-authenticated permission to read its blobs. Management-plane and data-plane permissions are separate:

| Management Plane (Manage the Azure resource) | Data Plane (Access actual service data) |
|---|---|
| Create a Storage Account | Read a blob |
| Configure networking | Upload a product image |
| Modify resource settings | Retrieve a secret |
| Delete the resource | Query database records |

### 7.1 Practical ShopEasy Examples

| Requirement | Appropriate Permission |
|---|---|
| Create Storage Account | Scoped management-plane role |
| Read product images | `Storage Blob Data Reader` |
| Upload product images | `Storage Blob Data Contributor` or narrower role |
| Create Key Vault | Scoped management-plane role |
| Read Key Vault secrets | `Key Vault Secrets User` |
| Create Azure SQL Server | Scoped management-plane role |
| Read SQL records | Appropriate SQL database permissions |

> **Security Consideration:** Broad management roles can sometimes provide indirect access to data (e.g., retrieving Storage Account keys or changing service configurations). Therefore, we restrict broad management permissions, prefer Entra-based authentication, and **disable Shared Key authorization** where supported and compatible.

---

## 8. Service Principals and Workload Identity Federation (WIF)

Our Azure DevOps pipelines must authenticate to Azure without a human entering a username and password every time.

### 8.1 Traditional Service Principal Authentication
`Azure DevOps Pipeline` → `Client ID + Client Secret` *(stored credential requiring protection & rotation)* → `Microsoft Entra ID` → `Azure Resource Manager`

Works, but introduces secret expiration, rotation, and leakage risks.

### 8.2 Workload Identity Federation — Our Preferred Approach

```mermaid
flowchart LR
    ADO["Azure DevOps Pipeline"] -->|"1. Short-lived OIDC token"| FIC["Federated Identity Credential<br/><i>Validates issuer, subject & audience</i>"]
    FIC -->|"2. Trust check"| Entra["Microsoft Entra ID<br/><i>Issues Azure access token</i>"]
    Entra -->|"3. Token"| ARM["Azure Resource Manager<br/><i>Validates RBAC permissions</i>"]
```

No long-lived client secret is required. Azure DevOps authenticates using a configured trust relationship. This is our approved architectural direction from HLD-02.

---

## 9. Azure DevOps Service Connection Isolation

Using a single shared service connection with `Contributor` access across `DEV`, `UAT`, and `PROD` is dangerous—if a `DEV` pipeline is compromised or misconfigured, it could modify `PROD`.

```mermaid
flowchart TB
    ADO["Azure DevOps Pipelines"]
    ADO --> P["sc-shopeasy-platform<br/><i>Federated + scoped RBAC</i>"] --> PSub["Platform Subscription"]
    ADO --> D["sc-shopeasy-dev<br/><i>Federated + scoped RBAC</i>"] --> DSub["Approved DEV Scopes"]
    ADO --> U["sc-shopeasy-uat<br/><i>Federated + scoped RBAC</i>"] --> USub["Approved UAT Scopes"]
    ADO --> PR["sc-shopeasy-prod<br/><i>Federated + scoped RBAC</i>"] --> PRSub["Approved PROD Scopes"]
    ADO --> DR["sc-shopeasy-prod-dr<br/><i>Federated + scoped RBAC</i>"] --> DRSub["Approved DR Scopes"]
```

### 9.1 Proposed Service Connection Inventory

| Service Connection | Authorized Environment |
|---|---|
| `sc-shopeasy-platform` | Shared platform |
| `sc-shopeasy-dev` | `DEV` |
| `sc-shopeasy-uat` | `UAT` |
| `sc-shopeasy-prod` | `PROD` |
| `sc-shopeasy-prod-dr` | `PROD DR` |

We may further separate **infrastructure provisioning identities** from **application release identities** because an application deployment pipeline generally does not need permission to delete databases or modify virtual networks.

### 9.2 Production Service Connection Protection
For production service connections, configure:
- Restricted pipeline permissions & restricted administration
- Branch controls, approval checks, and deployment auditability
- **Approval checks on protected Azure DevOps resources outside ordinary pipeline YAML** where appropriate, reducing the risk of someone editing a YAML file to bypass approval.

---

## 10. Azure SQL Database Identity Isolation

Our production backend needs to create orders, retrieve product details, and update order status—it does **not** need permission to drop tables, create database users, or change database security settings.

### 10.1 Proposed Database Permission Model

| Identity | Database Responsibility |
|---|---|
| `DEV` backend | Required `DEV` application operations |
| `UAT` backend | Required `UAT` application operations |
| `PROD` backend | Required `PROD` application operations |
| Database migration identity | Approved schema changes |
| Database administrator | Controlled administrative operations |
| Reporting identity | Approved read-only queries |

Separating **runtime permissions** from **schema migration permissions** is an important production security practice.

### 10.2 Illustrative SQL Example
Assume Microsoft Entra authentication is configured for our production Azure SQL logical server and the managed identity exists:

```sql
-- Create a database user associated with the Entra managed identity
CREATE USER [id-shopeasy-prod-backend-cin] FROM EXTERNAL PROVIDER;

-- Grant narrowly scoped permissions
GRANT SELECT ON dbo.Products TO [id-shopeasy-prod-backend-cin];
GRANT SELECT, INSERT, UPDATE ON dbo.Orders TO [id-shopeasy-prod-backend-cin];
```

In simple English: the first command creates a database user linked to the Entra identity; the next commands allow reading products and performing only `SELECT`, `INSERT`, and `UPDATE` on orders. We have **not** granted permission to delete orders, drop tables, or administer the database.

*(Illustrative commands; actual schema, identity resolution prerequisites, and application permissions will be validated during implementation.)*

### 10.3 Cross-Environment Database Access Check
- **`DEV` backend managed identity → `PROD` SQL database (`SELECT Orders`):** **Permission Denied** (no permissions in target environment, even if network connectivity and authentication succeed).

---

## 11. Production Privileged Access Management

Engineers should **not** permanently hold `Owner` access in production. Instead, provide controlled, temporary elevated access.

### 11.1 Microsoft Entra Privileged Identity Management (PIM) — JIT Workflow

```mermaid
flowchart LR
    N["1. Normal Hours<br/><i>Reader / Monitoring Reader</i>"] --> Inc["2. PROD Incident<br/><i>Request eligible role</i>"]
    Inc --> Ver["3. Verification<br/><i>MFA, justification & approval</i>"]
    Ver --> Temp["4. Temp Elevation<br/><i>Limited duration</i>"]
    Temp --> Fix["5. Resolve Incident<br/><i>Authorized action</i>"]
    Fix --> Exp["6. Auto-Expiration<br/><i>Permissions revoked</i>"]
```

This is known as **Just-in-Time (JIT)** privileged access.

| Security Capability | ShopEasy Approach |
|---|---|
| **MFA** | Required for privileged human access |
| **Conditional Access** | Evaluate according to licensing |
| **PIM** | Preferred enterprise approach |
| **Temporary elevation** | Controlled and documented |
| **Permanent Owner access** | Minimize |
| **Emergency access** | Protected and monitored |
| **Access reviews** | Periodic |

*(PIM and Conditional Access have licensing requirements; we will assess them before purchasing additional licenses. We will not claim a manual approval process provides identical guarantees as PIM.)*

---

## 12. Terraform Identity Isolation

Each Terraform configuration (`platform`, `DEV`, `UAT`, `PROD`, `PROD DR`) must use the correct deployment identity and state access permissions:

```mermaid
flowchart LR
    subgraph DEV["DEV Deployment Boundary"]
        DR["Terraform Root"] --> DI["Federated Identity"] --> DS["Protected State"] --> DA["DEV Azure Resources Only"]
    end
    subgraph UAT["UAT Deployment Boundary"]
        UR["Terraform Root"] --> UI["Federated Identity"] --> US["Protected State"] --> UA["UAT Azure Resources Only"]
    end
    subgraph PROD["PROD Deployment Boundary"]
        PR["Terraform Root"] --> PI["Federated Identity"] --> PS["Protected State"] --> PA["PROD Azure Resources Only"]
    end
```

A Terraform pipeline has **two independent permission requirements**:

| Permission Category | Purpose |
|---|---|
| **Azure resource permissions** | Create and modify infrastructure |
| **Terraform backend permissions** | Read, write, and lock the appropriate state |

For example, the `DEV` Terraform pipeline may have `Contributor` on approved `DEV` resource groups and `Storage Blob Data Contributor` on its state container—**never** access to production Terraform state.

> **Important:** Separate state filenames alone do not provide security isolation; enforce permissions on backend containers or storage accounts.

### 12.1 Illustrative Terraform RBAC Configuration
```hcl
resource "azurerm_role_assignment" "dev_blob_reader" {
  scope                = azurerm_storage_account.dev.id
  role_definition_name = "Storage Blob Data Reader"
  principal_id         = azurerm_user_assigned_identity.dev_backend.principal_id
}
```

| Terraform Argument | Meaning |
|---|---|
| `scope` | Where the permission applies |
| `role_definition_name` | What the identity can do |
| `principal_id` | Which identity receives permission |

Where practical, narrow the scope further to the required blob container. Also note that the Terraform identity creating this role assignment must itself have role assignment permissions (`Contributor` alone is insufficient). We will use a controlled RBAC provisioning approach rather than granting unrestricted `Owner` to every pipeline.

---

## 13. Complete ShopEasy Identity Architecture

> **Fundamental Security Principle:**  
> *One organizational tenant, multiple independent environment identities, and explicitly scoped permissions.*

*(Platform and `PROD DR` maintain additional controlled identity boundaries.)*

---

## 14. Identity Security Validation Checklist (0/14 Completed)

*(Future practical validation checklist — no tests have been performed yet.)*

- [ ] `DEV` user modifies approved `DEV` resources → **Allow**
- [ ] `DEV` user modifies `PROD` resources → **Deny**
- [ ] `DEV` pipeline deploys `PROD` infrastructure → **Deny**
- [ ] `UAT` identity reads `PROD` Key Vault secrets → **Deny**
- [ ] `PROD` backend reads its own SQL data → **Allow**
- [ ] `DEV` backend reads `PROD` SQL data → **Deny**
- [ ] `PROD` runtime identity drops SQL tables → **Deny**
- [ ] `DEV` pipeline reads `PROD` Terraform state → **Deny**
- [ ] Application identity reads approved blobs → **Allow**
- [ ] Unapproved pipeline uses `PROD` connection → **Deny**
- [ ] Federated pipeline authenticates without client secret → **Pass**
- [ ] Privileged access expires where configured → **Pass**
- [ ] Unauthorized role assignment attempt → **Deny**
- [ ] Identity and deployment activity is auditable → **Pass**

---

## 15. Practical Implementation Learning Roadmap (20 Labs)

| Lab | Practical Exercise |
|---|---|
| 01 | Inspect existing Microsoft Entra tenant |
| 02 | Create Entra ID security groups |
| 03 | Assign Azure RBAC at different scopes |
| 04 | Test `Reader` vs `Contributor` permissions |
| 05 | Understand inherited role assignments |
| 06 | Create system-assigned managed identity |
| 07 | Create user-assigned managed identity |
| 08 | Access Blob Storage using managed identity |
| 09 | Access Key Vault without hardcoded credentials |
| 10 | Configure Azure SQL Entra authentication |
| 11 | Create database users and granular permissions |
| 12 | Understand service principal authentication |
| 13 | Configure workload identity federation |
| 14 | Create Azure DevOps service connections |
| 15 | Automate RBAC using Terraform |
| 16 | Configure Terraform backend permissions |
| 17 | Evaluate PIM and temporary privileged access |
| 18 | Configure production pipeline approvals |
| 19 | Test unauthorized cross-environment access |
| 20 | Investigate identity and authorization errors |

---

## 16. Proposed Architectural Decisions (`HLD04-36`–`HLD04-60`)

| Decision ID | Architectural Decision |
|---|---|
| `HLD04-36` | Reuse the existing Microsoft Entra tenant |
| `HLD04-37` | Separate human, workload, and automation identities |
| `HLD04-38` | Use group-based human access management |
| `HLD04-39` | Maintain environment-specific Entra security groups |
| `HLD04-40` | Apply least-privilege Azure RBAC |
| `HLD04-41` | Restrict unnecessary subscription-wide permissions |
| `HLD04-42` | Minimize permanent privileged role assignments |
| `HLD04-43` | Maintain environment-specific managed identities |
| `HLD04-44` | Prefer passwordless workload authentication |
| `HLD04-45` | Evaluate user-assigned managed identities |
| `HLD04-46` | Prevent unauthorized cross-environment identity access |
| `HLD04-47` | Prefer workload identity federation for Azure DevOps |
| `HLD04-48` | Avoid long-lived pipeline client secrets where possible |
| `HLD04-49` | Maintain separate environment service connections |
| `HLD04-50` | Restrict production service connection usage |
| `HLD04-51` | Separate infrastructure and application deployment permissions |
| `HLD04-52` | Distinguish management-plane and data-plane permissions |
| `HLD04-53` | Implement environment-specific SQL database permissions |
| `HLD04-54` | Separate runtime and database migration identities |
| `HLD04-55` | Enforce appropriate Key Vault and Storage data permissions |
| `HLD04-56` | Require MFA for privileged human access |
| `HLD04-57` | Evaluate PIM and Conditional Access |
| `HLD04-58` | Restrict Terraform backend access by deployment boundary |
| `HLD04-59` | Audit privileged access and identity activity |
| `HLD04-60` | Validate identity isolation through positive and negative tests |

---

## 17. HLD-04 Progress Review

- **Decisions discussed so far:** 60 (`HLD04-01`–`HLD04-60` — proposed design register pending final approval)
- **Future identity labs:** 20
- **Completed Topics:**
  - Application environment concepts
  - Environment isolation strategies
  - Subscription and resource boundaries
  - Detailed network isolation (Topic 4)
  - Detailed identity and access isolation (Topic 5)
- **Upcoming Topics:**
  - Database and storage isolation — **Next (Topic 6)**
  - Secrets and configuration isolation
  - Terraform state isolation
  - CI/CD and artifact promotion
  - Production protection
  - Environment cost optimization
  - Final architectural approval

### Official Microsoft References
- [Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Managed Identities for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
- [Azure Landing Zone IAM design](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/identity-access)

---

## 18. Interactive KT — Architecture Review Meeting

**Scenario:** A senior engineer informs you that ShopEasy currently uses:

| Component | Existing Configuration |
|---|---|
| Azure DevOps service connection | One shared connection |
| Pipeline permissions | `Contributor` across all three environments |
| Application managed identity | Shared across `DEV`, `UAT`, and `PROD` |
| SQL database permissions | `db_owner` for the application |
| Production access | Permanent `Owner` access for DevOps engineers |

### Identity Isolation Knowledge Check (5 Questions & Answers)

1. **Should `DEV` and `PROD` use the same pipeline identity with `Contributor` access to both environments?**  
   **Answer:** *No, use separate scoped identities.*
2. **Does Azure `Contributor` automatically grant SQL database query permissions?**  
   **Answer:** *No.*
3. **Should a production application runtime identity normally have `db_owner`?**  
   **Answer:** *No, grant only required database operations.*
4. **What is the preferred Azure DevOps authentication approach?**  
   **Answer:** *Workload identity federation.*
5. **How should engineers receive elevated production access?**  
   **Answer:** *Controlled temporary access.*

---

## 19. Next Discussion — Topic 6: Detailed Database and Storage Isolation

In our next architecture meeting, we will cover:
- Separate Azure SQL logical servers and databases
- Database isolation vs. shared elastic pools
- Synthetic and sanitized test data
- Environment-specific Storage Accounts
- `LRS`, `ZRS`, `GRS`, and `GZRS` redundancy strategies
- Database backup and restore boundaries
- Production-to-DR data replication
- Cost optimization without compromising data security

> **Key Question for Topic 6:**  
> *How can we ensure that development, testing, application failures, and accidental data modifications never unnecessarily compromise ShopEasy's production customer data?*
