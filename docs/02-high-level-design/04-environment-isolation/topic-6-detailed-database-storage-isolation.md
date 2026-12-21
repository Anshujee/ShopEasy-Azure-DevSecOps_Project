# ShopEasy — HLD-04 (Topic 6): Detailed Database and Storage Isolation

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Date:** 21 December 2026  
**Phase:** High-Level Design — Environment Isolation and Architecture  
**Version:** 1.0 (Draft for Review)  
**Status:** Proposed design; **25 new decisions (`HLD04-61`–`HLD04-85`)** proposed (**85 total in HLD-04**). No Azure resources deployed or validated yet.  
**Parent Doc:** [HLD-04: Environment Isolation and Architecture](./README.md)  
**Previous Discussion:** [Topic 5 — Detailed Identity and Access Isolation (`HLD04-36`–`HLD04-60`)](./topic-5-detailed-identity-access-isolation.md)  
**Related Module:** [HLD-11 — Database and Storage](../11-database-storage/README.md)

> **Main Architectural Perspective:**  
> *Even if our entire application infrastructure is accidentally deleted, we could potentially rebuild it using Terraform and redeploy the application using Docker images. However, if we permanently lose customer and transaction data, rebuilding infrastructure alone will not recover the business. That is why data isolation, protection, and recovery are critical architectural responsibilities.*

---

## 1. Today's Meeting Agenda

| # | Concept |
|---|---|
| 1 | Understanding ShopEasy application data |
| 2 | Azure SQL architecture fundamentals |
| 3 | Database isolation strategies |
| 4 | Azure SQL logical server isolation |
| 5 | Azure SQL elastic pools |
| 6 | Development and testing data management |
| 7 | Azure Storage Account isolation |
| 8 | Blob Storage architecture |
| 9 | Storage redundancy — `LRS`, `ZRS`, `GRS`, `GZRS` |
| 10 | Backup and restore isolation |
| 11 | Production and DR data architecture |
| 12 | Terraform data protection |
| 13 | Cost optimization |
| 14 | Architectural decisions (`HLD04-61`–`HLD04-85`) and interactive KT |

---

## 2. Understanding ShopEasy Application Data

Before selecting Azure services, we need to understand what kind of data our application generates. A senior DevOps engineer should not create databases or Storage Accounts without understanding their intended purpose.

```mermaid
flowchart TB
    App["ShopEasy Application<br/><i>React Frontend + .NET Backend APIs</i>"]
    App --> SQL["Azure SQL<br/><i>Structured Data:<br/>Customers, orders, products, inventory</i>"]
    App --> Blob["Blob Storage<br/><i>Unstructured Data:<br/>Images, documents, invoices</i>"]
    App --> Mon["Azure Monitor<br/><i>Operational Data:<br/>Logs, metrics, traces & diagnostics</i>"]
```

### 2.1 Structured vs. Unstructured Data

| Data | Example | Storage Destination |
|---|---|---|
| Customer records | Customer ID, name, email | Azure SQL |
| Product catalogue | Product ID, price, quantity | Azure SQL |
| Orders | Order ID, customer ID, total | Azure SQL |
| Product images | JPG, PNG, WebP files | Blob Storage |
| Invoice documents | PDF files | Blob Storage |
| Application errors | Exception messages | Application Insights |
| Infrastructure logs | Resource diagnostic events | Log Analytics |

### Real-World Example — Selling a Mobile Phone
Product information stored in **Azure SQL**:

| ProductID | ProductName | Price | Quantity |
|---|---|---|---|
| `P001` | Samsung Galaxy | ₹25,000 | 50 |
| `P002` | Apple iPhone | ₹65,000 | 20 |
| `P003` | OnePlus | ₹35,000 | 30 |

The actual product photographs are stored in **Blob Storage**, and Azure SQL stores only the corresponding blob identifier or reference. This keeps large image files separate from transactional database records.

---

## 3. Azure SQL Architecture Fundamentals

A **SQL logical server** can contain multiple **Azure SQL databases**, and each database can contain multiple **tables**.

### 3.1 Real-Life Example — Library Analogy

| Library Concept | Azure SQL Equivalent |
|---|---|
| Library building | SQL logical server |
| Individual department | SQL database |
| Bookshelf | Database table |
| Individual book | Database record |
| Library administrator | SQL administrator |
| Library access card | Database authentication and permissions |

An **Azure SQL logical server** is a logical administrative boundary, **not** a dedicated virtual machine that you manage. Microsoft manages the underlying infrastructure, operating system, and database engine maintenance. We manage our database configuration, access, data, performance, and recovery requirements.

---

## 4. Different Database Isolation Strategies

When designing database architecture for `DEV`, `UAT`, and `PROD`, there are three common options:
- **Option A — One database shared across all environments:** Lowest potential infrastructure cost, but unacceptable production data exposure and operational risk for ShopEasy.
- **Option B — Separate databases on one logical server:** Provides database-level separation but retains shared server administration, connectivity, and configuration risks.
- **Option C — Separate logical servers and databases:** Independent server-level configuration, database access, private connectivity, and administrative boundaries.

### 4.1 Architecture Comparison

| Criteria | Shared Database | Shared Server | Separate Servers |
|---|---|---|---|
| **Data isolation** | Poor | Good | Strong |
| **Administrative isolation** | Poor | Partial | Strong |
| **Independent network settings** | No | Limited | Yes |
| **Independent database recovery** | Limited | Yes | Yes |
| **Production protection** | Poor | Moderate | Strong |
| **Operational complexity** | Low | Moderate | Moderate |
| **ShopEasy suitability** | Rejected | Non-PROD alternative | **Preferred** |

> **Recommendation for ShopEasy:** Maintain **separate logical servers and databases** for `DEV`, `UAT`, and `PROD`. Creating an Azure SQL logical server does **not** itself introduce a separate SQL compute charge—the main costs depend on databases, compute tiers, storage, backup usage, and add-on services. Sharing a logical server does not automatically save significant money.

---

## 5. Proposed ShopEasy Azure SQL Architecture

*(Logical access relationships: Managed Identity supplies authentication; actual network traffic uses the Private Endpoint.)*

### 5.1 Proposed SQL Resource Inventory

| Environment | SQL Logical Server | Database |
|---|---|---|
| `DEV` | `sql-shopeasy-dev-cin` | `sqldb-shopeasy-dev` |
| `UAT` | `sql-shopeasy-uat-cin` | `sqldb-shopeasy-uat` |
| `PROD` | `sql-shopeasy-prod-cin` | `sqldb-shopeasy-prod` |
| `PROD DR` | `sql-shopeasy-prod-sin` | Production recovery database |

*(Server names are illustrative and subject to global name availability.)*

### 5.2 Existing Database Requirements (Approved Baseline)
- **Initial database size:** `1 GB`
- **Planned maximum size:** `5 GB`
- **Recovery Point Objective (RPO):** `30 minutes`
- **Recovery Time Objective (RTO):** `2 hours`

*(Actual database tier limits and recovery capabilities must be validated against these approved targets.)*

---

## 6. Understanding Azure SQL Elastic Pools

Suppose an organization has five databases that experience peak utilization at different times of the day. Purchasing dedicated compute for each leaves much of it unused. An **elastic pool** allows multiple databases on the same logical server to share a pool of database compute resources (subject to pool and per-database limits).

### 6.1 Real-Life Example — Shared Company Vehicles
Instead of purchasing five separate cars for five employees who travel at different times, the company provides a shared vehicle service based on demand. Similarly, an elastic pool lets databases consume shared capacity.

### 6.2 Should ShopEasy Use Elastic Pools?

| Scenario | Recommendation |
|---|---|
| Many `DEV` databases with variable utilization | Evaluate elastic pool |
| `DEV` and `UAT` sharing non-production compute | Possible alternative |
| `DEV` and `PROD` sharing the same elastic pool | **Avoid** |
| Small number of low-utilization databases | Compare individual database pricing |
| Multiple production databases | Evaluate a dedicated production pool |

For our small ShopEasy project, **individual low-cost databases** are our initial preference. We will evaluate elastic pools, DTU-based purchasing, vCore-based purchasing, and serverless compute during `HLD-11` (Database and Storage) — we should not introduce an elastic pool simply because it is an enterprise technology.

---

## 7. Development and Testing Data Isolation

If a developer asks for a copy of the production database to reproduce a discount-coupon bug, should we hand over real customer records? **Not by default.**

### 7.1 Different Types of Application Data

| Data Type | Meaning | ShopEasy Usage |
|---|---|---|
| **Production data** | Actual business and customer records | `PROD` |
| **Synthetic data** | Artificially generated records | `DEV` and `UAT` |
| **Sanitized data** | Sensitive information removed or transformed | Approved testing |
| **Masked data** | Sensitive values obscured under defined controls | Controlled access |
| **Test data** | Records designed for specific test scenarios | `DEV` and `UAT` |

### 7.2 Real-World Data Sanitization Example (Fictional Demo Data)

| Field | Sanitized Test Data |
|---|---|
| Customer ID | `TEST-001` |
| Customer name | `Test Customer 001` |
| Email | `customer001@example.test` |
| Phone | *Removed* |
| Address | `Test Address` |
| Order amount | `₹2,499` *(preserved)* |
| Order status | `Delivered` *(preserved)* |

Preserve useful business behavior while removing unnecessary personal information. *(Real sanitization must also address indirect identifiers and related tables.)*

### 7.3 Dynamic Data Masking vs. Data Sanitization

| Dynamic Data Masking | Data Sanitization |
|---|---|
| Obscures query results for applicable users | Transforms or removes sensitive stored values |
| Original data remains in the database | Test copy contains transformed data |
| Not a complete security boundary | Reduces exposure when correctly implemented |
| Useful for controlled access | **Preferred for non-production data copies** |

Dynamic data masking alone does not make a production database safe to distribute to developers. For ShopEasy, **synthetic data** will be our default `DEV` and `UAT` data source.

---

## 8. Azure Storage Account Isolation

### 8.1 Azure Storage Hierarchy (Warehouse Analogy)
Think of a **Storage Account** as a **warehouse**, a **blob container** as a **section** of that warehouse, and a **blob** as an **individual stored item**.

### 8.2 Different Storage Isolation Strategies

| Strategy | Advantage | Risk |
|---|---|---|
| One account, one container | Simple | No meaningful environment separation |
| One account, separate containers | Logical data separation | Shared account settings, keys, and administrative risks |
| **Separate Storage Accounts** | Independent configuration and access | Additional management |
| Separate accounts and subscriptions | Stronger administrative separation | More operational boundaries |

Our preferred architecture is **separate application Storage Accounts for each environment**.

### 8.3 Proposed ShopEasy Storage Account Inventory

| Environment | Proposed Name | Purpose |
|---|---|---|
| `DEV` | `stshopeasydevcin001` | Development files |
| `UAT` | `stshopeasyuatcin001` | Testing files |
| `PROD` | `stshopeasyprodcin001` | Production application files |
| `Platform` | `stshopeasytfstate001` | Terraform remote state |

*(A separate DR application Storage Account may be required depending on the recovery mechanism selected. Geo-redundant storage itself does not require manually creating another account for its built-in secondary replica. The Terraform backend Storage Account must remain separate from ordinary application storage so an app cleanup never affects infrastructure state.)*

---

## 9. How Customers View Product Images When Storage Is Private

Since production Blob Storage disables unnecessary public network access, customers still need to see product images:
- **Application-Mediated Delivery (ShopEasy starting point):** The backend retrieves the image from private Blob Storage and returns it to the customer through the approved public application entry point.
- **Enterprise Scale:** Evaluate **Azure Front Door** with supported private-origin connectivity and caching.
- **SAS Tokens:** Shared Access Signatures grant scoped *authorization*—they do **not** bypass Storage Account network restrictions.

---

## 10. Understanding Azure Storage Redundancy

### 10.1 LRS — Locally Redundant Storage
- **3 synchronous copies** within a single physical location in the primary region.
- Protects against local hardware failures; does **not** protect against location/regional outages.
- **ShopEasy usage:** Preferred for `DEV` and `UAT` application storage.

### 10.2 ZRS — Zone-Redundant Storage
- **3 synchronous copies** replicated across three availability zones in the primary region.
- Protects against availability-zone failures where supported; does **not** replicate to a secondary region.

### 10.3 GRS — Geo-Redundant Storage
- Local redundancy in the primary region + **asynchronous replication** to the Azure-selected secondary region.
- Protects against certain regional disasters, though async replication means very recent writes may not yet exist in the secondary region.
- **ShopEasy usage:** Approved **production** application storage direction.

### 10.4 GZRS — Geo-Zone-Redundant Storage
- Combines availability-zone protection in the primary region + asynchronous secondary-region replication (subject to regional/service support).

### 10.5 Complete Redundancy Comparison

| Feature | LRS | ZRS | GRS | GZRS |
|---|---|---|---|---|
| **Data copies** | 3 | 3 | 6 | 6 |
| **Local hardware protection** | Yes | Yes | Yes | Yes |
| **Primary zone protection** | No | Yes | No | Yes |
| **Secondary-region replica** | No | No | Yes | Yes |
| **Geo-replication** | No | No | Async | Async |
| **Relative cost** | Lowest | Higher | Higher | Typically highest |

*(**RA-GRS / RA-GZRS:** **RA** stands for **Read Access**, allowing supported read operations against the secondary endpoint without first failing over. The secondary endpoint is not normally writable.)*

### 10.6 Failure Survival Summary

| Simulated Failure | LRS | ZRS | GRS / GZRS |
|---|---|---|---|
| Single storage hardware failure | Survives | Survives | Survives |
| Entire primary storage zone unavailable | At risk | Survives | Survives (failover if GRS) |
| Entire primary region unavailable | Data unavailable | Data unavailable | **Secondary-region recovery possible** *(may require failover; possible loss of recent writes)* |

---

## 11. Replication vs. Backup

> **Critical Rule:** *Replication is **not** a replacement for backup.*

If a developer accidentally deletes an important product image from the primary Storage Account, geo-replication may replicate that deletion to the secondary region. Six copies of a deletion do not help recover your data.

| Replication | Backup |
|---|---|
| Maintains additional data copies | Maintains recoverable historical data |
| Supports availability and disaster recovery | Supports data restoration |
| **Can replicate incorrect changes** | **Can recover earlier valid data** |
| Often continuous or asynchronous | Uses defined recovery points and retention |

A production architecture normally requires **both** suitable redundancy and independent recovery capabilities.

---

## 12. ShopEasy Backup and Restore Isolation

### 12.1 Azure SQL Automated Backups
Azure SQL Database provides automated backups supporting **Point-in-Time Restore (PITR)** within the configured retention period. Our responsibility is configuring retention, backup redundancy, recovery permissions, and restoration testing.

| Environment | Proposed PITR Retention | Recovery Purpose |
|---|---|---|
| `DEV` | 7 days | Development recovery |
| `UAT` | 7 days | Testing recovery |
| `PROD` | 14–30 days | Production data recovery |

*(Subject to selected service tier and final cost review.)*

### 12.2 Point-in-Time Restore (PITR) Example
- **Incident:** Incorrect database update modifies product prices at `2:30 PM`; team notices at `2:45 PM`.
- **Selected recovery time:** `2:25 PM` (precedes the incorrect update; valid transactions in the 20-minute gap must be assessed and reconciled).
- **Important behavior:** Azure SQL PITR **creates a new database** rather than automatically overwriting the existing database—letting us validate recovered data before switching over or selectively restoring records.

### 12.3 Blob Storage Data Protection Controls

| Feature | Purpose |
|---|---|
| **Blob soft delete** | Recover deleted blobs within retention |
| **Container soft delete** | Recover deleted containers |
| **Blob versioning** | Retain previous blob versions |
| **Lifecycle management** | Manage older versions and storage costs |
| **Resource locks** | Protect against applicable management-plane deletion |
| **Independent backup** | Additional recovery protection where required |
| **Immutability** | Protect selected records against modification or deletion |

> **Important:** A Storage Account resource lock does **not** automatically prevent an authorized application from deleting individual blobs. Both management-plane and data-plane protections must be considered.

---

## 13. Production and Disaster Recovery Data Architecture

`Central India` is our primary region; `South India` is our DR region.

```mermaid
flowchart LR
    CIN["Central India (Primary - Active)<br/>PROD SQL + GRS Blob Storage"] -.->|"Async Geo-Replication / Backups<br/>(Validate RPO <= 30m, RTO <= 2h)"| SIN["South India (DR - Passive)<br/>Recovery SQL + Secondary Blob Replica"]
```

### 13.1 Azure SQL Recovery Options

| Technology | Purpose |
|---|---|
| **Point-in-time restore** | Recover from incorrect data changes |
| **Geo-restore** | Restore from available geo-redundant backups |
| **Active geo-replication** | Maintain a secondary database |
| **Failover groups** | Manage database failover and stable connection endpoints |
| **Long-term retention** | Retain selected backups for extended periods |

For our enterprise reference architecture, we evaluate failover groups and active geo-replication. For our affordable implementation, we compare geo-restore against a continuously replicated secondary database—**we must not assume geo-restore satisfies our approved 30-minute RPO and 2-hour RTO.**

### 13.2 Azure Blob Storage Recovery
Production direction remains **GRS**. We must validate secondary-region availability, replication lag, failover support, private endpoint connectivity, and DNS behavior. **GRS is not a guaranteed 30-minute recovery point mechanism.** *(Detailed failover/failback procedures will be covered in HLD-12.)*

---

## 14. Terraform and Database Protection

### 14.1 Terraform `prevent_destroy`
```hcl
resource "azurerm_mssql_database" "prod" {
  name      = "sqldb-shopeasy-prod"
  server_id = azurerm_mssql_server.prod.id

  lifecycle {
    prevent_destroy = true
  }
}
```
If a Terraform plan proposes destroying this resource while `prevent_destroy = true` remains, Terraform rejects the plan. However, removing the resource block also removes the protection, and it does not protect against operations outside Terraform.

### 14.2 Multiple Layers of Production Database Protection

```mermaid
flowchart TB
    L1["1. Separate data lifecycle<br/><i>App changes don't replace DBs</i>"] --> L2["2. Scoped deployment identity<br/><i>App pipelines lack DB delete permissions</i>"]
    L2 --> L3["3. Terraform lifecycle protection<br/><i>prevent_destroy rejects destructive plans</i>"]
    L3 --> L4["4. Azure resource locks<br/><i>CanNotDelete on management plane</i>"]
    L4 --> L5["5. Production approval gates<br/><i>Review destructive changes before apply</i>"]
    L5 --> L6["6. Backups & recovery tests<br/><i>Recover if preventive controls fail</i>"]
```

We will also evaluate separating critical production data resources into their own Terraform root configuration and state boundary as a refinement of our existing architecture.

### 14.3 Infrastructure Deployment vs. Database Schema Deployment

| Terraform Responsibility | Database Migration Responsibility |
|---|---|
| Create SQL logical server | Create application tables |
| Create database | Add new columns |
| Configure private endpoints | Modify database schema |
| Configure backup settings | Create application indexes |
| Configure infrastructure access | Execute versioned migration scripts |

Terraform manages infrastructure; for our `.NET` backend, we can evaluate **Entity Framework Core migrations** or another version-controlled migration mechanism run by a dedicated migration identity.

---

## 15. Cost Optimization for ShopEasy

### 15.1 Enterprise Reference vs. Practical Implementation

| Component | Enterprise Reference | ShopEasy Practical Approach |
|---|---|---|
| `DEV` SQL | Dedicated database | Small suitable tier |
| `UAT` SQL | Production-representative database | Small tier, on-demand where practical |
| `PROD` SQL | Business-sized database | Small suitable tier |
| `DR` SQL | Continuous secondary replica | Evaluate cost and recovery trade-offs |
| `DEV` Storage | Dedicated account | `LRS` |
| `UAT` Storage | Dedicated account | `LRS` |
| `PROD` Storage | Geo-redundant account | `GRS` |
| SQL backup | Business-defined retention | Minimum approved retention |
| Blob versioning | Enabled where required | Cost-controlled retention |
| Elastic pools | Workload dependent | Learning and evaluation |

### 15.2 Illustrative Monthly Data Infrastructure Budget (Hypothetical USD)

| Item | Illustrative Monthly Estimate |
|---|---|
| `DEV` SQL | `\$5.00` |
| `UAT` SQL | `\$5.00` |
| `PROD` SQL | `\$15.00` |
| Application Storage Accounts | `\$3.00` |
| Additional backup / data networking | `\$2.00` |
| **Estimated Data Subtotal** | **`\$30.00`** *(60% of a \$50 budget)* |
| **Remaining for other infra** | **`\$20.00`** |

*(Hypothetical planning example excluding compute, networking, ACR, monitoring, taxes, and any continuously running DR database. Verify actual prices in Azure Pricing Calculator during HLD-13.)*

---

## 16. Complete ShopEasy Data Isolation Matrix

| Component | DEV | UAT | PROD |
|---|---|---|---|
| **SQL logical server** | Separate | Separate | Separate |
| **SQL database** | Separate | Separate | Separate |
| **Database data** | Synthetic | Synthetic / sanitized | Real |
| **SQL authentication** | Managed identity | Managed identity | Managed identity |
| **Private endpoint** | Dedicated | Dedicated | Dedicated |
| **Public database access** | Disabled | Disabled | Disabled |
| **SQL PITR retention** | 7 days | 7 days | 14–30 days |
| **Storage Account** | Separate | Separate | Separate |
| **Storage type** | GPv2 | GPv2 | GPv2 |
| **Blob access tier** | Hot | Hot | Hot |
| **Storage redundancy** | `LRS` | `LRS` | `GRS` |
| **Storage capacity target** | Small | Small | 1–5 GB planned |
| **Blob soft delete** | Evaluate | Evaluate | Preferred |
| **Blob versioning** | Evaluate | Evaluate | Preferred |
| **Regional DR** | Not required | Not required | Required |
| **Destructive change approval** | Controlled | Controlled | Strict |
| **Production data protection** | No direct access | No direct access | Least privilege |

*(Storage capacity figures are planning estimates, not automatically enforced capacity limits.)*

---

## 17. Practical Implementation Learning Roadmap (20 Labs)

*(0/20 completed — no practical Azure labs have been executed yet.)*

- [ ] Lab 01 — Create Azure SQL logical servers using Terraform
- [ ] Lab 02 — Create environment-specific Azure SQL databases
- [ ] Lab 03 — Compare DTU, vCore, and serverless compute
- [ ] Lab 04 — Configure SQL private endpoints and private DNS
- [ ] Lab 05 — Connect to Azure SQL using Entra authentication
- [ ] Lab 06 — Generate synthetic ShopEasy test data
- [ ] Lab 07 — Configure SQL database permissions
- [ ] Lab 08 — Create Storage Accounts using Terraform
- [ ] Lab 09 — Create blob containers and upload product images
- [ ] Lab 10 — Access Blob Storage using managed identity
- [ ] Lab 11 — Configure `LRS` and `GRS` redundancy
- [ ] Lab 12 — Configure blob soft delete and versioning
- [ ] Lab 13 — Recover a deleted blob
- [ ] Lab 14 — Perform Azure SQL point-in-time restore
- [ ] Lab 15 — Evaluate geo-replication and failover groups
- [ ] Lab 16 — Configure Terraform lifecycle protection
- [ ] Lab 17 — Configure Azure resource locks
- [ ] Lab 18 — Implement controlled database schema migrations
- [ ] Lab 19 — Test unauthorized cross-environment data access
- [ ] Lab 20 — Measure database and storage costs

---

## 18. Proposed Architectural Decisions (`HLD04-61`–`HLD04-85`)

| Decision ID | Architectural Decision |
|---|---|
| `HLD04-61` | Maintain environment-specific Azure SQL databases |
| `HLD04-62` | Prefer separate SQL logical servers |
| `HLD04-63` | Prevent shared production and non-production databases |
| `HLD04-64` | Evaluate elastic pools for suitable workloads |
| `HLD04-65` | Prefer synthetic data in `DEV` and `UAT` |
| `HLD04-66` | Sanitize approved production-derived test data |
| `HLD04-67` | Restrict production data exports |
| `HLD04-68` | Separate application runtime and schema migration permissions |
| `HLD04-69` | Maintain environment-specific Storage Accounts |
| `HLD04-70` | Use GPv2 Storage Accounts for application blobs |
| `HLD04-71` | Separate structured and unstructured application data |
| `HLD04-72` | Maintain separate application and Terraform backend storage |
| `HLD04-73` | Deliver product images through an approved application path |
| `HLD04-74` | Maintain private data service connectivity |
| `HLD04-75` | Prefer `LRS` for `DEV` and `UAT` application storage |
| `HLD04-76` | Maintain `GRS` as the production storage baseline |
| `HLD04-77` | Evaluate `ZRS`, `GZRS`, and read-access redundancy options |
| `HLD04-78` | Maintain environment-specific SQL backup retention |
| `HLD04-79` | Evaluate blob soft delete and versioning |
| `HLD04-80` | Validate database and blob restoration |
| `HLD04-81` | Evaluate SQL geo-replication and failover groups |
| `HLD04-82` | Validate DR against approved RPO and RTO |
| `HLD04-83` | Protect critical data resources against unintended destruction |
| `HLD04-84` | Separate infrastructure provisioning from schema migration |
| `HLD04-85` | Validate data isolation, security, and cost before production |

---

## 19. HLD-04 Progress Review

- **Architectural decisions discussed:** 85 (`HLD04-01`–`HLD04-85` — proposed pending final approval)
- **Database and storage labs planned:** 20
- **Completed Topics:**
  - Application environment concepts
  - Environment isolation strategies
  - Subscription and resource boundaries
  - Detailed network isolation (Topic 4)
  - Detailed identity and access isolation (Topic 5)
  - Detailed database and storage isolation (Topic 6)
- **Upcoming Topics:**
  - Secrets and configuration isolation — **Next (Topic 7)**
  - Terraform state isolation
  - CI/CD and artifact promotion
  - Production protection
  - Environment cost optimization
  - Final architectural approval

### Official Microsoft References
- [Azure SQL Database overview](https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview)
- [Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
- [Azure SQL automated backups](https://learn.microsoft.com/en-us/azure/azure-sql/database/automated-backups-overview)

---

## 20. Interactive KT — Architecture Review Meeting

**Scenario:** Review the following existing (insecure/poorly isolated) architecture:

| Component | Existing Configuration |
|---|---|
| SQL logical server | Shared across all environments |
| Database | One shared database |
| Storage Account | Shared across all environments |
| Storage redundancy | `LRS` |
| Application data | Real customer data in `DEV` |
| SQL permissions | Application has `db_owner` |
| Backup recovery testing | Never performed |
| Terraform protection | None |

### Database and Storage Knowledge Check (7 Questions & Answers)

1. **Does creating three separate databases on one logical server provide complete server-level isolation?**  
   **Answer:** *No.*
2. **Which data should normally be used in `DEV`?**  
   **Answer:** *Synthetic or appropriately sanitized data.*
3. **Which redundancy protects against availability-zone failure and also maintains a secondary-region replica?**  
   **Answer:** *`GZRS`.*
4. **Does `GRS` eliminate the need for backup?**  
   **Answer:** *No.*
5. **What happens when you perform an Azure SQL point-in-time restore?**  
   **Answer:** *A new database is created.*
6. **Can a resource lock alone prevent an application from deleting blobs?**  
   **Answer:** *No.*
7. **Should a normal application deployment pipeline have unrestricted permission to delete production databases?**  
   **Answer:** *No.*
