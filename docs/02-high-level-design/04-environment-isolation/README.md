# ShopEasy — HLD-04: Environment Isolation and Architecture

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Date:** 20 December 2026  
**Version:** 1.0 (Complete Architecture Review Draft — All 13 Topics Covered)  
**Status:** Draft for review; proposed decisions `HLD04-01`–`HLD04-35` pending formal approval and LLD validation  
**Baseline:** Approved ShopEasy Requirements v1.0 (`REQ-01`–`REQ-30`), [HLD-01 (WAF)](../01-well-architected-framework/README.md), [HLD-02 (Azure Landing Zone)](../02-azure-landing-zone/README.md), and [HLD-03 (Management Groups & Subscriptions)](../03-management-groups-subscriptions/README.md)

> **Folder Note:** `04-hub-spoke-networking/` holds Azure Landing Zone **Design Area 4 (Networking, `NET-01`–`NET-18`)**. This document (`04-environment-isolation/`) holds the dedicated **HLD-04: Environment Isolation and Architecture** design module.  
> **Companion Deep Dives:**  
> - [Topic 4 — Detailed Network Isolation (`HLD04-16`–`HLD04-35`)](./topic-4-detailed-network-isolation.md)  
> - [Topic 5 — Detailed Identity and Access Isolation (`HLD04-36`–`HLD04-60`)](./topic-5-detailed-identity-access-isolation.md)  
> - [Topic 6 — Detailed Database and Storage Isolation (`HLD04-61`–`HLD04-85`)](./topic-6-detailed-database-storage-isolation.md)  
> - [Topic 7 — Detailed Secrets and Configuration Isolation (`HLD04-86`–`HLD04-125`)](./topic-7-detailed-secrets-configuration-isolation.md)

---

## 1. Objective

Establish clear, defensible boundaries between **DEV**, **UAT**, and **PROD** for ShopEasy so that a mistake, failure, load test, or security incident in one environment does not unnecessarily affect another—while keeping personally funded Azure costs under control (`USD 30–50/month` preferred; `USD 75` review; `USD 130` ceiling per `REQ-26`).

This document explains **every concept from scratch** so that even a beginner can understand not only *what* we isolate, but *why* we isolate it and *how* each layer works in production.

---

## 2. Architecture Review Agenda

| # | Topic | Status |
|---|---|---|
| 1 | Understanding application environments | Complete |
| 2 | Why environment isolation is required | Complete |
| 3 | Different environment isolation strategies | Complete |
| 4 | Subscription and resource group isolation | Complete |
| 5 | Network isolation (incl. Private Endpoint & DNS flow) | Complete |
| 6 | Identity and access isolation (incl. OIDC & Managed Identity) | Complete |
| 7 | Database and storage isolation (incl. RPO/RTO & LRS vs. GRS) | Complete |
| 8 | Secrets and configuration isolation | Complete |
| 9 | Terraform state isolation (incl. Bootstrap & locking) | Complete |
| 10 | CI/CD and immutable artifact promotion | Complete |
| 11 | Production protection (incl. RBAC vs. Policy vs. Locks) | Complete |
| 12 | Environment cost optimization | Complete |
| 13 | Architectural decisions, KT review & approval | Proposed (`HLD04-01`–`HLD04-15`) |

---

## 3. Topic 1 — Understanding Application Environments

### 3.1 Why Do We Need Multiple Environments?

Suppose ShopEasy is live in production and customers are placing orders every day. Your team adds a new **discount coupon** feature, but there is a bug in the discount calculation.

If developers deploy directly to production, customers could get wrong discounts, orders could fail, and the business loses money and trust.

To prevent this, organizations separate work into independent environments:

```mermaid
flowchart LR
    DEV["DEV — Development<br/><i>Developers build & debug<br/>Frequent changes</i>"]
    UAT["UAT — User Acceptance Testing<br/><i>QA & business validate<br/>Integration & release checks</i>"]
    PROD["PROD — Production<br/><i>Real customers & orders<br/>Strict security & monitoring</i>"]

    DEV -->|"Technical validation"| UAT
    UAT -->|"Production approval"| PROD
```

### 3.2 Real-World Analogy

Think of an automobile manufacturer:

| Environment | Automobile Industry Example |
|---|---|
| **DEV** | Engineers build and test a new braking system in a workshop |
| **UAT** | Test drivers validate the braking system on a controlled test track |
| **PROD** | Customers drive the approved cars on public roads |

You would never test an experimental braking system directly on a customer's car. The same rule applies to software and cloud infrastructure.

### 3.3 Environment Comparison for ShopEasy

| Parameter | DEV | UAT | PROD |
|---|---|---|---|
| **Purpose** | Development | Acceptance testing | Live business |
| **Users** | Developers | QA and business testers | Real customers |
| **Data** | Synthetic test data | Representative sanitized data | Real customer data |
| **Internet Access** | Private only | Private only | Approved public entry point |
| **Deployment Frequency** | Frequent | Controlled | Strictly controlled |
| **Infrastructure Size** | Small | Small or representative | Business-driven |
| **Downtime Tolerance** | Higher | Moderate | Low (99% target) |
| **Security Controls** | Required | Required | Strictest |
| **Deployment Approval** | Automated checks | Controlled | Mandatory manual approval |
| **Cost Priority** | Minimize | Minimize | Balance cost and reliability |

> **Cost Insight:** UAT should behave like production enough to catch integration bugs, but it does **not** need production-scale capacity. Right-sizing UAT keeps Azure costs low.

---

## 4. Topic 2 — Why Environment Isolation Is Required

### 4.1 What Is Environment Isolation?

**Environment isolation** means creating boundaries between environments so that an activity, failure, or security incident in one environment does not unnecessarily affect another.

```mermaid
flowchart TB
    subgraph Bad["Architecture A — Poor Isolation (High Blast Radius)"]
        direction LR
        B1["DEV / UAT / PROD<br/>sharing DB, VNet, State & Identity"]
        B2["One mistake impacts<br/>ALL 3 environments"]
        B1 --> B2
    end

    subgraph Good["Architecture B — Proper Isolation (ShopEasy Direction)"]
        direction LR
        GDev["DEV Workload Boundary"]
        GUat["UAT Workload Boundary"]
        GProd["PROD Workload Boundary"]
        GShared["Controlled Shared Platform<br/><i>Hub, DNS, Monitoring</i>"]
        GDev -.-> GShared
        GUat -.-> GShared
        GProd -.-> GShared
    end
```

> **Note:** Proper isolation does **not** mean duplicating every Azure service. Selected platform services can be shared safely when their access, availability, and failure risks are controlled.

### 4.2 Six Practical Failure Scenarios (What Goes Wrong Without Isolation)

| # | Scenario | What Happens Without Isolation | Primary Prevention Control |
|---|---|---|---|
| 1 | **Accidental database deletion** | A developer runs a cleanup script meant for `DEV` and deletes real `PROD` customer records | Separate databases, credentials, and DB permissions |
| 2 | **Network misconfiguration** | An engineer edits a shared route table or NSG during testing and breaks `PROD` traffic | Separate workload VNets, NSGs, routing controls, and scoped permissions |
| 3 | **Credential compromise** | A leaked `DEV` credential gives an attacker access to `PROD` resources | Separate identities, Key Vaults, and least-privilege RBAC |
| 4 | **Terraform destruction** | Running `terraform destroy` on temporary `DEV` infra wipes `PROD` because of shared state | Separate Terraform roots, state files, and deployment identities |
| 5 | **Performance degradation** | A heavy QA load test in `UAT` saturates shared compute and slows down `PROD` customers | Separate workload capacity and resource limits |
| 6 | **Incorrect production deployment** | Experimental code is auto-deployed to `PROD` by a misconfigured pipeline | Protected branches, separate stages, scoped service connections, and `PROD` approvals |

### 4.3 Blast-Radius Comparison Summary

| Incident Originating in DEV | Shared Resources (Environments Affected) | Isolated Resources (Environments Affected) | Production Exposure |
|---|---|---|---|
| Accidental DB cleanup | **3 of 3** (`DEV`, `UAT`, `PROD`) | **1 of 3** (`DEV` only) | Protected |
| Bad NSG / route edit | **3 of 3** | **1 of 3** (`DEV` only) | Protected |
| Leaked app credential | **3 of 3** | **1 of 3** (`DEV` only) | Protected |
| Accidental `terraform destroy` | **3 of 3** | **1 of 3** (`DEV` only) | Protected |
| Heavy load test | **3 of 3** | **1 of 3** (`DEV`/`UAT` only) | Protected |

*Note: This is a simplified educational model. Shared platform services (hub network, ACR, DNS, monitoring) can still create cross-environment risk if misconfigured—which is why strict RBAC and change control apply to the Platform subscription.*

---

## 5. Topic 3 — Different Environment Isolation Strategies

### 5.1 The Seven Layers of Environment Isolation (Defense in Depth)

Creating three resource groups alone is **not** enough. ShopEasy applies isolation across seven layers:

```mermaid
flowchart TD
    L1["1. Subscription Isolation — Administrative & governance boundaries"]
    L2["2. Resource Group Isolation — Ownership & resource lifecycle"]
    L3["3. Network Isolation — Separate spoke VNets, subnets & controlled traffic"]
    L4["4. Identity Isolation — Independent RBAC, Managed Identities & WIF"]
    L5["5. Data Isolation — Separate databases & storage accounts"]
    L6["6. Configuration Isolation — Separate Key Vaults, secrets & settings"]
    L7["7. Deployment Isolation — Separate Terraform states & CI/CD pipelines"]

    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7
```

### 5.2 ShopEasy Logical Architecture (Primary Region — Central India)

```mermaid
flowchart TB
    subgraph Plat["Platform Subscription (Shared, Controlled)"]
        Hub["Regional Hub VNet<br/>Central India"]
        DNS["Private DNS Zones"]
        ACR["Container Registry<br/><i>Evaluate sharing</i>"]
        Mon["Monitoring Infrastructure"]
        TFState["Terraform Remote State Backend"]
    end

    subgraph NonProd["Non-PROD Subscription"]
        subgraph DEV["DEV Boundary"]
            DNet["DEV Spoke VNet"]
            DApp["DEV App & Key Vault"]
            DDB["DEV Azure SQL & Storage"]
            DApp --> DDB
        end
        subgraph UAT["UAT Boundary"]
            UNet["UAT Spoke VNet"]
            UApp["UAT App & Key Vault"]
            UDB["UAT Azure SQL & Storage"]
            UApp --> UDB
        end
    end

    subgraph ProdSub["PROD Subscription"]
        subgraph PROD["PROD Boundary (Central India)"]
            PNet["PROD Spoke VNet"]
            PApp["PROD App & Key Vault"]
            PDB["PROD Azure SQL & Storage"]
            PApp --> PDB
        end
    end

    DNet -.-> Hub
    UNet -.-> Hub
    PNet -.-> Hub
```

*Logical primary-region view. Production DR in **South India** will have its own secondary-region workload and deployment boundary. Dashed lines represent controlled shared platform relationships, not unrestricted network access.*

### 5.3 Resource Isolation Matrix

| Azure Component | DEV | UAT | PROD | Strategy |
|---|---|---|---|---|
| **Subscription** | Non-PROD | Non-PROD | PROD | Partial separation (Balanced 3-sub model) |
| **Resource groups** | Dedicated | Dedicated | Dedicated | Separate |
| **Spoke VNet** | Dedicated | Dedicated | Dedicated | Separate |
| **Application hosting** | Dedicated | Dedicated | Dedicated | Separate |
| **Azure SQL database** | Dedicated | Dedicated | Dedicated | Separate |
| **Storage Account** | Dedicated | Dedicated | Dedicated | Separate |
| **Key Vault** | Dedicated | Dedicated | Dedicated | Separate |
| **Deployment identity** | Dedicated | Dedicated | Dedicated | Separate |
| **Terraform state** | Dedicated | Dedicated | Dedicated | Separate |
| **Container Registry (ACR)** | Evaluate | Evaluate | Evaluate | Controlled sharing possible |
| **Regional hub** | Shared | Shared | Shared | Centralized |
| **Private DNS** | Shared where suitable | Shared where suitable | Shared where suitable | Controlled |
| **Monitoring** | Non-PROD | Non-PROD | PROD | Logical separation |

### 5.4 Dedicated vs. Shared Services (Cost-Aware Principle)

Deploying three separate Azure Firewalls, three VPN Gateways, three container registries, and three monitoring stacks adds heavy cost and operational burden with limited extra benefit.

**ShopEasy Design Principle:**
> Isolate **workload resources and sensitive access boundaries**. Share **suitable platform services** only where risks are understood and controlled.

| Dedicated Workload Services | Potential Shared Platform Services |
|---|---|
| Application hosting | Regional hub network |
| Workload spoke VNets | Shared firewall (when deployed) |
| Databases (Azure SQL) | VPN Gateway (when deployed) |
| Storage Accounts | Private DNS Zones |
| Key Vaults | Container Registry (ACR) |
| Workload & deployment identities | Monitoring infrastructure |
| Terraform state boundaries | Terraform backend infrastructure |

---

## 6. Topic 4 — Subscription and Resource Group Isolation

### 6.1 Why Use a Balanced 3-Subscription Model?

- **Platform Subscription:** Hosts shared connectivity (hub VNet, DNS), centralized monitoring, and Terraform remote state backend. Only platform engineers and platform pipelines have write access.
- **Non-PROD Subscription:** Hosts both `DEV` and `UAT`, separated by distinct resource groups, VNets, identities, and Terraform states. Keeping them in one non-production subscription reduces administrative overhead while still keeping them completely isolated from `PROD`.
- **PROD Subscription:** Dedicated exclusively to live production (`Central India`) and DR (`South India`). A compromised identity or mistake in `Non-PROD` cannot reach `PROD` by default.

*(If existing tenant constraints only allow a single subscription, we fall back to strict Resource Group + VNet + RBAC + Terraform state isolation and document the trade-off.)*

### 6.2 Resource Group Separation by Lifecycle

Resources with different lifetimes should live in different resource groups. For example, deleting `DEV` compute for cost savings must never touch `DEV` networking or data.

| Environment | Network RG | App RG | Data RG | Security RG |
|---|---|---|---|---|
| **DEV** | `rg-shopeasy-dev-network-cin` | `rg-shopeasy-dev-app-cin` | `rg-shopeasy-dev-data-cin` | `rg-shopeasy-dev-security-cin` |
| **UAT** | `rg-shopeasy-uat-network-cin` | `rg-shopeasy-uat-app-cin` | `rg-shopeasy-uat-data-cin` | `rg-shopeasy-uat-security-cin` |
| **PROD (Primary)** | `rg-shopeasy-prod-network-cin` | `rg-shopeasy-prod-app-cin` | `rg-shopeasy-prod-data-cin` | `rg-shopeasy-prod-security-cin` |
| **PROD (DR)** | `rg-shopeasy-prod-network-sin` | `rg-shopeasy-prod-app-sin` | `rg-shopeasy-prod-data-sin` | — |

---

## 7. Topic 5 — Network Isolation

### 7.1 Spoke VNets & Traffic Rules

Each environment gets its own **Spoke VNet** with **non-overlapping IP address ranges (CIDRs)** so routing between spokes and the hub never conflicts.

- **No direct spoke-to-spoke peering** (`DEV` cannot talk directly to `UAT` or `PROD`).
- **Hub-and-Spoke peering** allows controlled access to shared services (DNS, ACR, monitoring, egress).
- **Network Security Groups (NSGs)** on every subnet enforce *least-privilege traffic* (e.g., frontend subnet → backend subnet → database Private Endpoint subnet only).
- **Public access rules:** `DEV` and `UAT` remain **private only**. Only the `PROD` frontend has an approved public HTTPS entry point; `PROD` backend and database stay private.

### 7.2 How Private Endpoint + Private DNS Actually Work (Beginner Walkthrough)

A **Private Endpoint** gives a PaaS service (like Azure SQL or Key Vault) a private IP address inside your VNet. However, **creating a Private Endpoint alone is not enough**—DNS must also point the service's hostname to that private IP.

```mermaid
sequenceDiagram
    participant App as Backend API<br/>(in Spoke VNet)
    participant DNS as Azure Private DNS Zone<br/>(privatelink.database.windows.net)
    participant PE as Private Endpoint NIC<br/>(Private IP in Data Subnet)
    participant SQL as Azure SQL Database<br/>(Public Access Disabled)

    App->>DNS: 1. Resolve sql-shopeasy-prod.database.windows.net
    DNS-->>App: 2. Returns Private IP (e.g., 10.x.x.x)
    App->>PE: 3. Connects over private VNet (port 1433)
    PE->>SQL: 4. Routes privately over Azure backbone
    SQL-->>App: 5. Response returns privately (never touches public internet)
```

> **Key Takeaway for Beginners:** A **Microsoft-hosted Azure DevOps agent** lives outside your VNet, so it **cannot** automatically reach a Private Endpoint—even if it has Owner RBAC. Operations that hit private data planes (like SQL migrations or Key Vault secrets on private endpoints) require a **network-connected / self-hosted agent** inside the VNet (or peered network).

---

## 8. Topic 6 — Identity and Access Isolation

### 8.1 Separate Identities per Environment

We separate **human users**, **application runtime identities**, and **CI/CD deployment identities**. A `DEV` deployment identity should never have write access to `UAT` or `PROD`.

| Identity Type | DEV | UAT | PROD | Example Role Scope |
|---|---|---|---|---|
| **Human (Admin/Ops)** | Contributor (scoped) | Reader / Controlled | Restricted / Approval-gated | Environment RG or Subscription |
| **App Runtime** | `DEV` Managed Identity | `UAT` Managed Identity | `PROD` Managed Identity | Read own Key Vault & DB only |
| **CI/CD Pipeline** | `DEV` Service Connection (WIF) | `UAT` Service Connection (WIF) | `PROD` Service Connection (WIF) | Deploy to that environment only |

### 8.2 Secretless Authentication Explained (Beginner Comparison)

| Method | Who Uses It? | Where Is the Password/Secret? | Why Do We Prefer It? |
|---|---|---|---|
| **Client Secret / Password** | Legacy apps & pipelines | Stored manually in Git/YAML/variables | **Avoid:** Can be leaked, forgotten, or expire unexpectedly |
| **Managed Identity** | Azure-hosted workloads (API, App Service, Container Apps) | **No secret at all** — Azure manages the token automatically | **Best for runtime:** Zero credentials to rotate or leak |
| **Workload Identity Federation (OIDC)** | Azure DevOps Pipelines deploying to Azure | **No static secret** — Azure DevOps exchanges a short-lived signed token with Entra ID | **Best for CI/CD:** Eliminates stored service-principal secrets |

---

## 9. Topic 7 — Database and Storage Isolation

### 9.1 Separate Data Tiers & Data Classification

| Environment | Azure SQL Database | Blob Storage Account | Data Allowed | Backup Retention | Storage Redundancy |
|---|---|---|---|---|---|
| **DEV** | Dedicated (`DEV`) | Dedicated (`DEV`) | Synthetic fake data only | Short (e.g., 7 days) | `LRS` (lowest cost) |
| **UAT** | Dedicated (`UAT`) | Dedicated (`UAT`) | Representative sanitized data | Short (e.g., 7 days) | `LRS` (lowest cost) |
| **PROD** | Dedicated (`PROD`) | Dedicated (`PROD`) | Real customer data (PII) | Longer (14–30 days) | `GRS` / Regional DR |

> **Never** copy raw production customer emails, addresses, or payment records into `DEV` or `UAT`. If realistic volume is needed for testing, generate synthetic data or sanitize/mask PII first.

### 9.2 Understanding Availability, RPO, RTO & LRS vs. GRS

| Term | Plain-English Meaning | ShopEasy PROD Target |
|---|---|---|
| **Availability (99%)** | Percentage of time the app is up per month | **99%** ≈ up to **7h 12m downtime / 30 days** |
| **RPO (Recovery Point Objective)** | Maximum acceptable *data loss* measured in time | **30 minutes** (at most 30 min of lost orders) |
| **RTO (Recovery Time Objective)** | Maximum acceptable *recovery time* to come back online | **2 hours** to restore service |
| **LRS (Locally Redundant)** | 3 copies in a **single** datacenter/region | Protects against disk failure — **NOT** a regional outage |
| **GRS (Geo-Redundant)** | Replicated to a **paired secondary region** (South India) | Required foundation for regional disaster recovery |

---

## 10. Topic 8 — Secrets and Configuration Isolation

Each environment has its **own Azure Key Vault** and its **own configuration settings**:

- **Non-sensitive configuration** (API URLs, log level, feature flags) → environment-specific app settings / Terraform variables.
- **Sensitive secrets** (connection strings, API keys, certificates) → environment-specific **Azure Key Vault**.
- **Access method:** Applications fetch secrets using their **Managed Identity** + least-privilege Key Vault RBAC (`Key Vault Secrets User`).
- **Rule:** Never hardcode secrets in Git, Dockerfiles, or pipeline YAML. Never let `DEV` apps read `PROD` Key Vault secrets.

---

## 11. Topic 9 — Terraform State Isolation

### 11.1 Why Separate State Files?

Terraform tracks every Azure resource it manages inside a **state file** (`terraform.tfstate`).

- If `DEV`, `UAT`, and `PROD` share **one** state file, a bad change or `terraform destroy` in `DEV` can wipe out `PROD`.
- Therefore, each environment has its own **root directory**, **state file**, and **scoped deployment identity**:
  - `terraform/environments/dev/` → `dev.tfstate`
  - `terraform/environments/uat/` → `uat.tfstate`
  - `terraform/environments/prod/` → `prod.tfstate`
  - `terraform/environments/prod-dr/` → `prod-dr.tfstate`
- Shared **reusable modules** (`terraform/modules/`) avoid copy-pasting code while keeping states strictly separated.

### 11.2 Remote Backend, Locking & the Bootstrap Problem

1. **Remote Backend (Azure Storage):** Stores state centrally with encryption, blob versioning, soft delete, and **state locking** (prevents two engineers/pipelines from overwriting state at the same time).
2. **Never commit state to Git:** `terraform.tfstate` and saved plan files (`*.tfplan`) can contain sensitive passwords and keys.
3. **The Bootstrap (Chicken-and-Egg) Problem:** Terraform needs an Azure Storage Account to store its state—so **what creates that Storage Account?** A dedicated one-time `terraform/bootstrap/` step creates the backend storage first. Regular workload pipelines must **never** have permission to delete the backend they depend on.
4. **State Recovery Caveat:** Restoring an old `terraform.tfstate` file from blob versioning **does not restore deleted Azure resources or database data**—it only restores Terraform's map of what it thinks exists.

---

## 12. Topic 10 — CI/CD and Immutable Artifact Promotion

### 12.1 Git Flow Branch Mapping

| Branch | Purpose | Target Environment |
|---|---|---|
| `feature/*` | New features & experiments | Local / PR validation |
| `develop` | Integration branch | `DEV` (auto-deploy after checks) |
| `release/*` | Stabilization & QA | `UAT` (controlled release) |
| `main` | Approved production releases | `PROD` (manual approval required) |
| `hotfix/*` | Urgent production fixes | `PROD` (expedited controlled approval) |

*Branch names alone do not secure production—combine them with branch protection policies, PR reviews, scoped service connections, and Azure DevOps protected environments.*

### 12.2 Immutable Docker Image Promotion (Build Once, Deploy Everywhere)

A common beginner mistake is **rebuilding the Docker image separately for DEV, UAT, and PROD**. That risks subtle dependency differences ("it worked in DEV, broke in PROD!").

Instead, ShopEasy **builds and scans the Docker image ONCE**, pushes it to Azure Container Registry (ACR) with an immutable digest (`sha256:...`), and promotes that **exact same image** across all environments:

```mermaid
flowchart LR
    Code["Git Commit<br/>(Feature / Release)"] --> Build["Build & Test<br/>(Frontend + .NET API)"]
    Build --> Scan["Security Scan<br/>(SAST, Deps, Trivy)"]
    Scan --> Push["Push ONCE to ACR<br/><i>Immutable tag/digest</i>"]
    Push --> DEV["Deploy to DEV<br/><i>+ DEV config/Key Vault</i>"]
    DEV --> UAT["Promote SAME Image to UAT<br/><i>+ UAT config/Key Vault</i>"]
    UAT --> Gate{"Manual PROD<br/>Approval"}
    Gate --> PROD["Promote SAME Image to PROD<br/><i>+ PROD config/Key Vault</i>"]
```

*Only environment-specific configuration and Key Vault secrets change between environments—the compiled application artifact never changes.*

*(If ACR is shared across environments, `DEV` identities must not have permission to overwrite, re-tag, or delete approved `PROD` digests.)*

---

## 13. Topic 11 — Production Protection

### 13.1 Safeguards Protecting PROD

- **Protected Branches & PRs:** No direct commits to `main` or `develop`; require automated build, lint, and security checks.
- **Separated `plan` and `apply`:** Review the exact saved `terraform plan` before applying changes—especially any `destroy` or `replace` actions.
- **Azure DevOps Protected Environments:** Require manual human approval before any `PROD` deployment runs (configured on the environment itself, not just in editable YAML).
- **Post-Deployment Smoke Tests:** Automatically check `/health/live` and `/health/ready` after deployment.
- **Rollback Readiness:** Keep previously approved immutable image tags in ACR so application rollback is fast and predictable (always check database schema compatibility first).

### 13.2 RBAC vs. Azure Policy vs. Resource Locks (Beginner Table)

| Control | Question It Answers | Example in ShopEasy |
|---|---|---|
| **Azure RBAC** | ***Who*** is allowed to act? | Only the `PROD` release pipeline identity can deploy to `PROD` |
| **Azure Policy** | ***What rules*** must resources obey? | Deny any resource missing mandatory tags (`Environment`, `Owner`, `CostCenter`) or outside Central/South India |
| **Resource Locks** | ***Can this critical resource be accidentally deleted or modified?*** | `CanNotDelete` lock on the `PROD` Azure SQL database and Terraform state storage account |

*Resource locks are safety nets, not replacements for RBAC, backups, or change control.*

---

## 14. Topic 12 — Environment Cost Optimization

Because ShopEasy is personally funded (`USD 30–50/month` preferred; `USD 75` review; `USD 130` ceiling), isolation must stay **cost-conscious**:

| Strategy | How It Saves Money | Environments |
|---|---|---|
| **Right-sizing SKUs** | Use smallest functional tiers (e.g., Azure SQL Basic / Serverless with auto-pause) | `DEV`, `UAT` |
| **Ephemeral labs & scheduling** | Start non-prod only during working/testing sessions; destroy costly labs (Firewall, VPN GW, AKS) after validation | `DEV`, `UAT`, DR labs |
| **Controlled platform sharing** | Share one hub network, Private DNS, ACR (if RBAC-scoped), and Terraform backend instead of duplicating 3× | All |
| **Shorter log & backup retention** | 7-day LRS backups and minimal log ingestion in non-prod | `DEV`, `UAT` |
| **Sequential hosting evaluation** | Evaluate App Service → Container Apps → AKS **one at a time**, never all three running together | All |
| **Budget alerts & tags** | Track cost per environment using `Environment` tag; set alerts at `USD 50`, `USD 75`, `USD 130` *(alerts notify, they do not stop spend)* | All |

---

## 15. Topic 13 — Architectural Decisions & KT Review

### 15.1 Proposed HLD-04 Architectural Decisions

| Decision ID | Proposed Decision | Status |
|---|---|---|
| `HLD04-01` | Maintain three independent application environments (`DEV`, `UAT`, `PROD`) | Proposed |
| `HLD04-02` | Maintain a dedicated production subscription where available | Proposed |
| `HLD04-03` | Allow `DEV` and `UAT` to share a non-production subscription | Proposed |
| `HLD04-04` | Maintain separate workload resource groups | Proposed |
| `HLD04-05` | Maintain separate spoke VNets | Proposed |
| `HLD04-06` | Maintain independent application deployment boundaries | Proposed |
| `HLD04-07` | Maintain separate databases and storage accounts | Proposed |
| `HLD04-08` | Maintain environment-specific Key Vaults | Proposed |
| `HLD04-09` | Maintain separate workload and deployment identities | Proposed |
| `HLD04-10` | Maintain separate Terraform state boundaries | Proposed |
| `HLD04-11` | Allow controlled sharing of suitable platform services | Proposed |
| `HLD04-12` | Use cost-optimized non-production infrastructure | Proposed |
| `HLD04-13` | Prevent unauthorized cross-environment access | Proposed |
| `HLD04-14` | Use synthetic or appropriately sanitized non-production data | Proposed |
| `HLD04-15` | Require controlled production deployments with manual approval | Proposed |

> **Important:** These are proposed HLD-04 design decisions building on HLD-03. No Azure resources have been deployed or validated yet.

### 15.2 Interactive KT — Architecture Review Question (Shared Database)

**Manager's Proposal:**
> *"Our Azure bill is increasing. Instead of creating separate Azure SQL databases for DEV, UAT and PROD, why don't we create one database and allow all three environments to use it? This will help us save money."*

**Senior DevOps Review Guide:**

1. **Would you approve this architecture?**  
   **No.** Sharing a single database across `DEV`, `UAT`, and `PROD` creates unacceptable security, reliability, and data-integrity risks that far outweigh the monthly savings.

2. **Key risks of sharing one database:**
   - **Data loss / corruption:** A `DEV` migration, seed script, or cleanup command can wipe or corrupt real `PROD` customer orders.
   - **Security & compliance exposure:** Developers and QA testers get exposure to real customer PII, violating least privilege and data isolation (`HLD04-14`).
   - **Blast radius & performance contention:** Heavy `UAT` load tests or buggy `DEV` queries consume DTUs/vCores and slow down or crash live customer checkout.
   - **Schema conflicts:** `DEV` schema changes (e.g., adding/dropping columns for a new feature) can break the older `PROD` application code immediately.

3. **How to reduce database costs *without* sacrificing isolation:**
   - Use **smallest SKUs** for `DEV` and `UAT` (e.g., Azure SQL Basic tier or Serverless with **auto-pause** when idle).
   - **Spin down / destroy** temporary `DEV`/`UAT` databases outside working hours or after validation via Terraform (`REQ-27`).
   - Keep **synthetic / minimal test data** (< 1 GB) in non-production so storage and backup costs stay minimal.
   - Use **shorter backup retention** for `DEV`/`UAT` (7 days, `LRS`) while keeping stronger retention/DR for `PROD` (`REQ-15`).
   - Consider sharing a **logical Azure SQL server** *only* for non-production (`DEV` + `UAT`) if evaluated carefully—while keeping `PROD` on its own isolated server and subscription boundary.

---

## 16. Open Items for LLD & Official References

### Open Items to Finalize in LLD
- Confirm exact CIDR ranges and NSG rules for `DEV`, `UAT`, `PROD`, and `PROD DR` spokes.
- Confirm whether `ACR` will be shared across environments (with RBAC/repository-scoped permissions) or dedicated for `PROD`.
- Select exact Azure SQL tiers/SKUs and verify auto-pause/Serverless vs. Basic cost for `DEV`/`UAT`.
- Finalize Azure DevOps protected environment approval rules and self-hosted agent topology for private endpoint access.

### Official Microsoft Learning References
- [Azure Landing Zone — Environment Design Considerations](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-organization)
- [Azure Private Link and Private DNS Integration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)
- [Workload Identity Federation for Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/connect-to-azure)
- [Azure Key Vault Best Practices](https://learn.microsoft.com/en-us/azure/key-vault/general/best-practices)
- [Terraform Remote State in Azure Storage](https://developer.hashicorp.com/terraform/language/backend/azurerm)
- [Azure Resource Locks Overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
