# ShopEasy — HLD-04: Environment Isolation and Architecture

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Date:** 20 December 2026  
**Version:** 0.1 (Initial Draft — Topics 1–3 Documented; Topics 4–13 Upcoming)  
**Status:** Draft architectural baseline; proposed decisions `HLD04-01`–`HLD04-15` pending review and LLD validation  
**Baseline:** Approved ShopEasy Requirements v1.0 (`REQ-01`–`REQ-30`), [HLD-01 (WAF)](../01-well-architected-framework/README.md), [HLD-02 (Azure Landing Zone)](../02-azure-landing-zone/README.md), and [HLD-03 (Management Groups & Subscriptions)](../03-management-groups-subscriptions/README.md)

> **Folder Note:** `04-hub-spoke-networking/` holds Azure Landing Zone **Design Area 4 (Networking, `NET-01`–`NET-18`)**. This document (`04-environment-isolation/`) holds the dedicated **HLD-04: Environment Isolation and Architecture** design module.

---

## 1. Objective

Establish clear, defensible boundaries between **DEV**, **UAT**, and **PROD** for ShopEasy so that a mistake, failure, load test, or security incident in one environment does not unnecessarily affect another—while keeping personally funded Azure costs under control (`USD 30–50/month` preferred; `USD 75` review; `USD 130` ceiling per `REQ-26`).

---

## 2. Architecture Review Agenda

| # | Topic | Status |
|---|---|---|
| 1 | Understanding application environments | Documented below |
| 2 | Why environment isolation is required | Documented below |
| 3 | Different environment isolation strategies | Documented below |
| 4 | Subscription and resource group isolation | Upcoming |
| 5 | Network isolation | Upcoming |
| 6 | Identity and access isolation | Upcoming |
| 7 | Database and storage isolation | Upcoming |
| 8 | Secrets and configuration isolation | Upcoming |
| 9 | Terraform state isolation | Upcoming |
| 10 | CI/CD and artifact promotion | Upcoming |
| 11 | Production protection | Upcoming |
| 12 | Environment cost optimization | Upcoming |
| 13 | Architectural decisions and approval | Initial register (`HLD04-01`–`HLD04-15`) drafted |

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

---

## 5. Topic 3 — Environment Isolation Strategies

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

### 5.2 ShopEasy Logical Architecture (Primary Region — v0.1)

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

*Exact service instances and SKUs will be finalized in subsequent HLD and LLD discussions.*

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

*Example:* `DEV` and `PROD` can pull images from the same ACR, **provided** the `DEV` deployment identity cannot overwrite, untag, or delete approved `PROD` image tags/digests.

---

## 6. Proposed HLD-04 Architectural Decisions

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

---

## 7. Interactive KT — Architecture Review Question (Shared Database)

### Manager's Proposal
> *"Our Azure bill is increasing. Instead of creating separate Azure SQL databases for DEV, UAT and PROD, why don't we create one database and allow all three environments to use it? This will help us save money."*

### Senior DevOps Review Guide

1. **Would you approve this architecture?**  
   **No.** Sharing a single database across `DEV`, `UAT`, and `PROD` creates unacceptable security, reliability, and data-integrity risks that far outweigh the monthly savings.

2. **Key risks of sharing one database:**
   - **Data loss / corruption:** A `DEV` migration, seed script, or cleanup command can wipe or corrupt real `PROD` customer orders.
   - **Security & compliance exposure:** Developers and QA testers get indirect/direct exposure to real customer PII, violating least privilege and data isolation (`HLD04-14`).
   - **Blast radius & performance contention:** Heavy `UAT` load tests or buggy `DEV` queries consume DTUs/vCores and slow down or crash live customer checkout.
   - **Schema conflicts:** `DEV` schema changes (e.g., adding/dropping columns for a new feature) can break the older `PROD` application code immediately.

3. **How to reduce database costs *without* sacrificing isolation:**
   - Use **smallest SKUs** for `DEV` and `UAT` (e.g., Azure SQL Basic tier, Serverless with **auto-pause** when idle, or low DTU/vCore tiers).
   - **Spin down / destroy** temporary `DEV`/`UAT` databases outside working hours or after validation via Terraform (`REQ-27`).
   - Keep **synthetic / minimal test data** (< 1 GB) in non-production so storage and backup costs stay minimal.
   - Use **shorter backup retention** for `DEV`/`UAT` (e.g., 7 days, LRS) while keeping stronger retention/DR for `PROD` (`REQ-15`).
   - Consider sharing the **logical Azure SQL server** *only* if evaluated carefully for non-production (keeping `PROD` on its own isolated server and subscription boundary).

---

## 8. Next Steps

- Complete review and discussion of **Topics 4–12** (deep dives on network, identity, data, secrets, Terraform state, immutable Docker image promotion, production protection, and cost optimization).
- Formally approve or revise `HLD04-01`–`HLD04-15`.
- Record the final HLD-04 review note in `docs/meeting-notes/` and create corresponding ADRs in `docs/architecture-decisions/`.
