# ShopEasy — Complete Beginner-to-Enterprise Azure & DevSecOps Guide

> **Welcome!** This `README.md` is your **single master guide** for the **ShopEasy** project.  
> It is written in **plain English, step by step**, for someone learning DevOps from scratch to enterprise level—connecting **every infrastructure and application concept** to a **real-world example** so you understand *why* we build each piece, *how* the pieces talk to each other, *how* we secure them, *how* we automate them, and *how* we run them safely in production.

> [!IMPORTANT]
> **Honest Status Check:** Every milestone checked off below is a **design & documentation milestone**, **not** deployed or technically tested Azure infrastructure. We design first, verify costs and permissions second, and deploy with Terraform third.

---

## Table of Contents

1. [What Exactly Are We Building? (The Big Picture)](#1-what-exactly-are-we-building-the-big-picture)
2. [Current Project Status & Milestones](#2-current-project-status--milestones)
3. [Where We Are in the Project Lifecycle](#3-where-we-are-in-the-project-lifecycle)
4. [ShopEasy Application Architecture (Application Side)](#4-shopeasy-application-architecture-application-side)
5. [Core Approved Architectural Decisions](#5-core-approved-architectural-decisions)
6. [Azure Landing Zone & Resource Organization (HLD-02 & HLD-03)](#6-azure-landing-zone--resource-organization-hld-02--hld-03)
7. [Environment Isolation — DEV, UAT & PROD (HLD-04)](#7-environment-isolation--dev-uat--prod-hld-04)
8. [Networking & Private Connectivity (Office Building Analogy)](#8-networking--private-connectivity-office-building-analogy)
9. [Identity, Security & DevSecOps (Zero Trust Explained Simply)](#9-identity-security--devsecops-zero-trust-explained-simply)
10. [Monitoring & Observability (Hospital Analogy)](#10-monitoring--observability-hospital-analogy)
11. [Governance — Policies, Locks, Naming & Tags (Society Analogy)](#11-governance--policies-locks-naming--tags-society-analogy)
12. [Terraform & CI/CD Automation (Car Factory Analogy)](#12-terraform--cicd-automation-car-factory-analogy)
13. [Database, Storage, Availability & Disaster Recovery](#13-database-storage-availability--disaster-recovery)
14. [Cost Control & Learning Budget](#14-cost-control--learning-budget)
15. [14-Phase Architecture Roadmap](#15-14-phase-architecture-roadmap)
16. [Repository Structure & Complete Document Index](#16-repository-structure--complete-document-index)
17. [Quick Plain-English Glossary](#17-quick-plain-english-glossary)
18. [Senior DevOps Mentor Advice (3 Golden Rules)](#18-senior-devops-mentor-advice-3-golden-rules)

---

## 1. What Exactly Are We Building? (The Big Picture)

Our original assignment was:
> *"Create full production-grade infrastructure for an application deployment on Microsoft Azure using Terraform and Azure best practices."*

Instead of building random disconnected Azure resources, we turned that broad goal into a **real greenfield e-commerce project** called **ShopEasy** (a *brand-new* deployment, not migrating an old app).

| Component | Selected Technology | Plain-English Role |
|---|---|---|
| **Application** | ShopEasy (E-commerce) | Online shopping store where customers browse products and place orders |
| **Frontend** | React | The website screens customers see and click in their browser |
| **Backend** | `.NET 10 LTS` microservices-oriented APIs | The "brain" behind the scenes (Catalog API, Order API, Background Worker, Admin Portal) |
| **Containers** | Docker + Azure Container Registry (ACR) | Packages each app + its dependencies into a portable box that runs the same everywhere |
| **Operating System** | Linux | Lightweight, secure, standard OS for containers |
| **Database** | Azure SQL Database | Stores structured customer, product, and order records |
| **File Storage** | Azure Blob Storage | Stores product images and unstructured files |
| **Cloud Platform** | Microsoft Azure (Global) | Where everything runs |
| **Infrastructure as Code (IaC)** | Terraform | Builds Azure infrastructure using version-controlled code instead of manual clicking |
| **CI/CD Pipelines** | Azure DevOps Pipelines | Automatically tests, scans, builds, and deploys both code and infrastructure |
| **Source Control & Branching** | GitHub + Git Flow | Tracks every code change and controls how features move to production |

**Why not put everything on one Virtual Machine (VM)?**  
Imagine running an entire shopping mall—cash register, warehouse, electricity, and vault—inside a single tiny kiosk. If that kiosk breaks, *everything* goes down and anyone breaking in gets *everything*. Separating frontend, backend, and database gives us **independent scaling, better security, cleaner updates, and proper recovery**.

---

## 2. Current Project Status & Milestones

| Milestone | Status | What Was Achieved | Detailed Doc |
|---|---|---|---|
| **Requirements (`v1.0`)** | Approved | ShopEasy requirements (`REQ-01`–`REQ-30`) covering business, workload, capacity, security, recovery, and budget | [docs/01-requirements/README.md](docs/01-requirements/README.md) |
| **HLD-01 — Architecture Foundation (WAF)** | Reviewed / Approved | Multi-tier app design, reliability targets (99%, RPO 30m, RTO 2h), and the 5 Azure Well-Architected Framework pillars | [01-well-architected-framework](docs/02-high-level-design/01-well-architected-framework/README.md) |
| **HLD-02 — Azure Landing Zone** | Closed / Approved (17 Dec 2026) | All 8 Azure Landing Zone design areas + 32 Platform Automation decisions (`AUT-01`–`AUT-32`) | [02-azure-landing-zone](docs/02-high-level-design/02-azure-landing-zone/README.md) |
| **HLD-03 — Management Groups & Subscriptions** | Approved baseline | Management groups, preferred 3-subscription model, resource groups, naming, tagging, policy inheritance, subscription vending, and Terraform boundaries | [03-management-groups-subscriptions](docs/02-high-level-design/03-management-groups-subscriptions/README.md) |
| **HLD-04 — Environment Isolation** | Draft v1.0 (In review) | Full 13-topic design for separating `DEV`, `UAT`, and `PROD` across 7 layers (`HLD04-01`–`HLD04-15` proposed) | [04-environment-isolation](docs/02-high-level-design/04-environment-isolation/README.md) |
| **HLD-02 Consolidated / Design Areas 4–8** | Approved baseline | Deep-dive docs for Networking (`04`), Security (`05`), Monitoring (`06`), Governance (`07`), and Automation (`08`) | [docs/02-high-level-design/](docs/02-high-level-design/) |
| **HLD-09 to HLD-14** | Outlines / Pending LLD | DNS/traffic flow, hosting comparison, DB/storage, HA/DR, cost estimate, and final consolidated checklist | [14-final-architecture](docs/02-high-level-design/14-final-architecture/README.md) |
| **Phase 3 — Pre-LLD Inspection & LLD** | Upcoming | Exact IP CIDRs, subnets, SKUs, RBAC matrix, Terraform modules, and pipeline YAML | [docs/03-low-level-design/README.md](docs/03-low-level-design/README.md) |

---

## 3. Where We Are in the Project Lifecycle

Every real-world enterprise cloud project follows these stages in order:

```mermaid
flowchart LR
    S1["1. Requirements<br/><i>Complete</i>"] --> S2["2. HLD (High-Level Design)<br/><i>In progress (HLD-04)</i>"]
    S2 --> S3["3. LLD (Low-Level Design)<br/><i>Upcoming</i>"]
    S3 --> S4["4. Terraform Implementation<br/><i>Upcoming</i>"]
    S4 --> S5["5. CI/CD Implementation<br/><i>Upcoming</i>"]
    S5 --> S6["6. Testing & DR Validation<br/><i>Upcoming</i>"]
    S6 --> S7["7. Operational Handover<br/><i>Upcoming</i>"]
```

- **Requirements:** *What* does the business need?
- **HLD (We are here):** *What* is the overall architecture and *why* did we choose each piece?
- **LLD:** *Exactly* what IP ranges, subnet sizes, SKUs, permissions, and Terraform modules will we configure?
- **Implementation & CI/CD:** Write the Terraform code and Azure DevOps pipelines.
- **Testing & Validation:** Prove security, load handling, backups, and failover actually work.
- **Operational Handover:** Runbooks, alerts, incident response, and ongoing maintenance.

---

## 4. ShopEasy Application Architecture (Application Side)

Think of ShopEasy like a **restaurant**:

| ShopEasy Layer | Restaurant Analogy | What It Does |
|---|---|---|
| **Customers / Browser** | Hungry diners | Open ShopEasy on their laptop or phone |
| **Frontend (React)** | Dining room & menu | Shows products, shopping cart, and checkout buttons |
| **Backend (`.NET 10 LTS` APIs)** | Kitchen & chef | Checks prices, applies coupons, authenticates users, processes orders (Catalog API, Order API, Background Worker, Admin Portal) |
| **Database (Azure SQL)** | Pantry & order ledger | Safely stores customers, products, inventory, and orders |
| **Blob Storage** | Photo album / storeroom | Stores product images and uploaded files |

```mermaid
flowchart LR
    User["Customers / Users<br/><i>Web Browser</i>"]
    FE["Frontend — React<br/><i>Shopping UI & Product Catalog</i>"]
    BE["Backend — .NET 10 LTS APIs<br/><i>Catalog, Order, Worker, Admin</i>"]
    DB["Azure SQL Database<br/><i>Customer, Product & Order Data</i>"]
    Blob["Azure Blob Storage<br/><i>Product Images & Files</i>"]

    User -->|"HTTPS (PROD public entry)"| FE
    FE -->|"Private API calls"| BE
    BE -->|"Private Endpoint (port 1433)"| DB
    BE -->|"Private Endpoint"| Blob
```

### Real-Time Example: What Happens When a Customer Buys a Shoe?
1. The customer clicks **Buy Now** in the **React Frontend**.
2. The Frontend sends the order request to the **Order API** (Backend).
3. The Backend checks the user's identity, verifies stock, and fetches the database password securely from **Azure Key Vault** (using its **Managed Identity**, never a hardcoded password).
4. The Backend saves the order into **Azure SQL** over a **private network path** (Private Endpoint)—never over the public internet.
5. A **Background Worker** picks up follow-up tasks (like sending an order confirmation email) asynchronously so the customer doesn't have to wait.

---

## 5. Core Approved Architectural Decisions

### 5.1 Cloud & Regional Architecture

| Decision | Approved Direction | Plain-English Reason |
|---|---|---|
| **Cloud** | Azure Global | Standard enterprise cloud platform |
| **Primary Region** | **Central India** | Where `DEV`, `UAT`, and live `PROD` run day-to-day |
| **Secondary / DR Region** | **South India** | Backup region if Central India experiences a major outage |
| **Network Topology** | Hub-and-Spoke (build new) | Central hub manages shared traffic/DNS; each environment lives in its own isolated spoke |
| **Environments** | `DEV`, `UAT`, `PROD` | Separate safe places to build, test, and run live |

### 5.2 Environment Access Model

| Environment | Frontend | Backend | Database | Why? |
|---|---|---|---|---|
| **DEV** | Private | Private | Private | Developers only—no reason to expose unfinished code to the internet |
| **UAT** | Private | Private | Private | QA/business testers only |
| **PROD** | **Public entry point (HTTPS)** | Private | Private | Customers need to reach the website, **never** our internal APIs or database directly |

### 5.3 Reliability, Recovery & Scale Objectives

| Objective | Target | Real-World Meaning |
|---|---|---|
| **Availability** | **99% monthly** | At most ~7 hours 12 minutes downtime per 30 days (demo project target) |
| **RPO (Recovery Point Objective)** | **30 minutes** | If disaster strikes, we target losing at most **30 minutes** of new orders |
| **RTO (Recovery Time Objective)** | **2 hours** | Target time to get ShopEasy back online after a major outage |
| **Initial DB Size / Ceiling** | **~1 GB / 5 GB** | Small starting footprint to keep learning costs low |
| **Traffic Target** | **10 avg / 50 peak users** | ~20 peak requests per second (`REQ-04`) |

> **Remember:** These are *targets*, not automatic guarantees. We still must choose the right SKUs, configure replication/backups, and run real recovery drills to prove them.

### 5.4 Hosting Platform Decision (Intentionally Postponed)
We have deliberately **not** locked in the final container host yet. When we reach that phase, we will evaluate all three **one at a time** (never running all three simultaneously, to save money):
- **Azure App Service** — Easiest managed web hosting (*renting a furnished apartment*)
- **Azure Container Apps (ACA)** — Serverless containers with great microservices support (*modern modular home*)
- **Azure Kubernetes Service (AKS)** — Full enterprise Kubernetes power (*running your own apartment complex*)

---

## 6. Azure Landing Zone & Resource Organization (HLD-02 & HLD-03)

Think of Azure's organization like a **large company**:

| Company Structure | Azure Equivalent | What It Controls |
|---|---|---|
| Entire company | **Microsoft Entra Tenant** | All users, apps, and identities |
| Corporate headquarters | **Tenant Root Management Group** | Top-level governance (use carefully!) |
| Business divisions | **Management Groups** | Shared rules (Azure Policy) & access inheritance |
| Department budgets | **Subscriptions** | Billing, quotas, and administrative blast-radius boundaries |
| Project teams / folders | **Resource Groups** | Groups resources that live and die together |
| Desks, laptops, tools | **Azure Resources** | Actual services (SQL, VNet, Key Vault, App) |

### Proposed Balanced 3-Subscription Model

```mermaid
flowchart TD
    Tenant["Existing Microsoft Entra Tenant"]
    MG["Existing Management Group Hierarchy<br/><i>Governance & Policy Inheritance</i>"]

    Plat["Platform Subscription<br/><i>Shared Hub VNet, DNS,<br/>Monitoring & Terraform State Backend</i>"]
    NonProd["Non-PROD Subscription<br/><i>DEV & UAT<br/>Separate Resource Groups & VNets</i>"]
    Prod["PROD Subscription<br/><i>Central India (Live) +<br/>South India (DR)</i>"]

    Tenant --> MG
    MG --> Plat
    MG --> NonProd
    MG --> Prod
```

**Why this model?**
- **Management groups** handle *governance*.
- **Subscriptions** handle *billing and admin separation*.
- **Resource groups** handle *lifecycle* (e.g., deleting `DEV` compute won't accidentally touch `DEV` networking).
- We **reuse** existing tenant/management groups and only create subscriptions if organizational rules and budgets allow it.

**Naming Pattern Example:** `rg-shopeasy-dev-network-cin`  
`rg` (resource group) · `shopeasy` (app) · `dev` (env) · `network` (tier) · `cin` (Central India; `sin` = South India).

**Mandatory Tags (`REQ-28`):** `Application`, `Environment`, `Owner`, `CostCenter`, `ManagedBy`.

---

## 7. Environment Isolation — DEV, UAT & PROD (HLD-04)

Think of manufacturing **cars**:
- **DEV** = Workshop where engineers build and test a new brake system.
- **UAT** = Controlled test track where test drivers verify it behaves properly.
- **PROD** = Public roads where real customers drive the approved car.

### Why Isolation Matters (6 Real Failure Scenarios)
Without isolation, a single mistake in `DEV` can hit `PROD`:
1. **Accidental DB deletion** — A `DEV` cleanup script wipes live `PROD` customer orders.
2. **Network misconfiguration** — Editing a shared NSG/route table breaks `PROD` traffic.
3. **Credential compromise** — A leaked `DEV` password opens `PROD` doors.
4. **Terraform destruction** — Running `terraform destroy` on a shared state wipes `PROD`.
5. **Performance degradation** — A heavy `UAT` load test slows down live `PROD` checkout.
6. **Wrong deployment** — Experimental code auto-deploys straight to `PROD`.

### The 7 Layers of Isolation (Defense in Depth)
Creating 3 resource groups is **not enough**. We isolate across 7 layers:
1. **Subscription** (`Non-PROD` vs `PROD` vs `Platform`)
2. **Resource Group** (separate per env & tier)
3. **Network** (separate spoke VNets, non-overlapping CIDRs, NSGs)
4. **Identity** (separate RBAC, Managed Identities, and CI/CD service connections)
5. **Data** (separate Azure SQL DBs & Storage Accounts; synthetic data in `DEV`/`UAT`)
6. **Configuration & Secrets** (separate Key Vaults per env)
7. **Deployment** (separate Terraform state files & approval-gated pipelines)

**Cost-Smart Rule:** Isolate *workload* resources (apps, DBs, Key Vaults, states). Carefully *share* platform services (hub network, Private DNS, Terraform backend, monitoring) where risks are controlled.

> **Read the full 13-topic deep dive (including the Manager's Shared Database KT Question):** [docs/02-high-level-design/04-environment-isolation/README.md](docs/02-high-level-design/04-environment-isolation/README.md)

---

## 8. Networking & Private Connectivity (Office Building Analogy)

| Office Building | Azure Networking Term | Plain-English Meaning |
|---|---|---|
| Building | **VNet (Virtual Network)** | Private isolated network in Azure |
| Departments | **Subnets** | Smaller rooms inside the building (e.g., frontend, backend, data) |
| Desk numbers | **Private IP / CIDR** | Address ranges (note: Azure reserves **5 IPs** per subnet, so a `/24` has **251** usable IPs) |
| Security guards | **NSG (Network Security Group)** | Allows/blocks traffic by port & IP |
| Central checkpoint | **Azure Firewall** | Inspects and filters traffic across spokes (used carefully due to cost) |
| Hallways between buildings | **VNet Peering** | Connects Hub VNet to Spoke VNets |
| Phone directory | **Private DNS Zone** | Translates a service name to its private IP |
| Private back door | **Private Endpoint** | Lets Azure SQL / Key Vault live privately inside our VNet with **public access disabled** |

### How Private Endpoint + Private DNS Work Together
1. Backend API asks for `sql-shopeasy-prod.database.windows.net`.
2. **Private DNS Zone** replies with a **private IP** (e.g., `10.x.x.x`) instead of a public internet IP.
3. Traffic enters the **Private Endpoint** inside our VNet and travels securely over Microsoft's private backbone to Azure SQL.
4. *Beginner tip:* A **Microsoft-hosted Azure DevOps agent** lives outside our VNet, so it **cannot** reach a Private Endpoint automatically—we need a **network-connected / self-hosted agent** for private data-plane operations.

> **Deep dive:** [04-hub-spoke-networking/README.md](docs/02-high-level-design/04-hub-spoke-networking/README.md)

---

## 9. Identity, Security & DevSecOps (Zero Trust Explained Simply)

We follow **Zero Trust** ("never trust blindly, always verify") and **Defense in Depth** (multiple security layers so if one fails, another still protects us).

### Secretless Authentication (No Passwords in Code!)

| Method | Who Uses It? | Where Is the Password? | Verdict |
|---|---|---|---|
| **Client Secret** | Legacy apps / pipelines | Stored manually (can leak or expire) | **Avoid** |
| **Managed Identity** | Azure apps (API, App Service, Container Apps) | **No password!** Azure manages tokens automatically | **Use for runtime** |
| **Workload Identity Federation (OIDC)** | Azure DevOps Pipelines | **No static secret!** Uses short-lived signed tokens | **Use for CI/CD** |

### Shared Responsibility Model
Even on Azure, **Microsoft secures the cloud** (physical datacenters, hardware), while **we secure what we put in it** (our data, identities, app code, network rules, and permissions).

### DevSecOps (Security Inside CI/CD)
Candidate automated checks built into pipelines (final tool selection in LLD):
- **Secret scanning** (e.g., Gitleaks) — catches accidentally committed passwords
- **IaC scanning** (e.g., Checkov, TFLint) — checks Terraform for misconfigurations
- **Container & dependency scanning** (e.g., Trivy) — catches vulnerable libraries/images
- **Code quality & security** (e.g., SonarQube or equivalent)

> **Deep dive:** [05-identity-security-governance/README.md](docs/02-high-level-design/05-identity-security-governance/README.md) · [IAM Reference](docs/02-high-level-design/02-azure-landing-zone/design-areas-1-2-iam-reference.md)

---

## 10. Monitoring & Observability (Hospital Analogy)

Building ShopEasy is like building a **hospital**—once open, you need CCTV, alarms, and checkups:
- **Monitoring** tells you ***that*** something is wrong (e.g., *"Checkout takes 4.5 seconds instead of 250 ms!"*).
- **Observability** tells you ***why*** it is wrong (e.g., *"A slow SQL query is causing the delay!"*).

| Hospital Equivalent | Azure Service | Purpose |
|---|---|---|
| CCTV & records | **Log Analytics Workspace** | Stores logs (queried using **KQL**) |
| Heart-rate monitor | **Application Insights** | Tracks API speed, errors, and traces |
| Emergency alarms | **Azure Monitor Alerts & Action Groups** | Sends notifications when something breaks |
| Extra learning tools | **Prometheus & Grafana** | Explored later for metrics & dashboards (without unnecessary always-on cost) |

> **Deep dive:** [06-monitoring-observability/README.md](docs/02-high-level-design/06-monitoring-observability/README.md)

---

## 11. Governance — Policies, Locks, Naming & Tags (Society Analogy)

Like rules in a **500-apartment residential society** that keep everything safe, clean, and affordable:

| Control | Question It Answers | ShopEasy Example |
|---|---|---|
| **Azure RBAC** | ***Who*** can act? | Only the `PROD` pipeline identity can deploy to `PROD` |
| **Azure Policy** | ***What rules*** must resources follow? | `Deny` resources outside Central/South India or missing mandatory tags (`Audit`, `Deny`, `Modify`, `DeployIfNotExists`) |
| **Resource Locks** | ***Can it be accidentally deleted?*** | `CanNotDelete` lock on `PROD` SQL DB and Terraform state storage |

> **Deep dive:** [07-governance/README.md](docs/02-high-level-design/07-governance/README.md)

---

## 12. Terraform & CI/CD Automation (Car Factory Analogy)

Instead of clicking around in the Azure Portal manually (which causes mistakes and inconsistency), we run an **automated factory**:
- **Blueprint (HLD/LLD)** → Architecture docs
- **Assembly Instructions (Terraform)** → Declarative code describing *what* we want
- **Assembly Line (Azure DevOps Pipelines)** → Runs tests, scans, `plan`, approval, and `apply`
- **Quality Inspection** → Automated security checks & smoke tests

### Key Terraform Concepts Every Beginner Must Know
- **State file (`terraform.tfstate`):** Terraform's memory map of what it created in Azure. **Never commit it to Git** (it can hold secrets!).
- **Remote Backend (Azure Storage):** Stores state centrally with **state locking** so two people can't overwrite each other.
- **Separate State per Environment:** `dev.tfstate`, `uat.tfstate`, `prod.tfstate`, `prod-dr.tfstate` so a `DEV` mistake never touches `PROD`.
- **Bootstrap (Chicken-and-Egg Problem):** A tiny one-time `terraform/bootstrap/` step creates the Storage Account *before* other Terraform configs can use it.
- **Drift Detection:** Scheduled `terraform plan -detailed-exitcode` (`0` = clean, `1` = error, `2` = changes detected).
- **Important Caveat:** Restoring an old state file does **not** restore deleted Azure resources or database data!

### Immutable Docker Image Promotion (Build Once, Deploy Everywhere)

```mermaid
flowchart LR
    Code["Git Commit<br/>(Git Flow)"] --> Build["Build & Test<br/>Frontend + .NET API"]
    Build --> Scan["Security Scan<br/>SAST, Deps, Trivy"]
    Scan --> Push["Push ONCE to ACR<br/><i>Immutable digest</i>"]
    Push --> DEV["Deploy to DEV<br/><i>+ DEV config/Key Vault</i>"]
    DEV --> UAT["Promote SAME Image to UAT<br/><i>+ UAT config/Key Vault</i>"]
    UAT --> Gate{"Manual PROD<br/>Approval"}
    Gate --> PROD["Promote SAME Image to PROD<br/><i>+ PROD config/Key Vault</i>"]
```

We **never rebuild** the Docker image separately for `UAT` or `PROD`—only environment config and Key Vault secrets change. That prevents *"it worked in DEV, broke in PROD!"* surprises.

**Git Flow Branches:** `feature/*` (development) → `develop` (`DEV`) → `release/*` (`UAT`) → `main` (`PROD`, manual approval) · `hotfix/*` (urgent `PROD` fix).

> **Deep dive:** [08-platform-automation-devops/README.md](docs/02-high-level-design/08-platform-automation-devops/README.md)

---

## 13. Database, Storage, Availability & Disaster Recovery

| Environment | Data Allowed | Backup Retention | Redundancy |
|---|---|---|---|
| **DEV** | Synthetic fake data only | Short (~7 days) | `LRS` (3 copies in 1 region — lowest cost) |
| **UAT** | Representative sanitized data | Short (~7 days) | `LRS` |
| **PROD** | Real customer data (PII) | Longer (14–30 days) | `GRS` / Geo-replication to **South India** |

- **Critical beginner lesson:** `LRS` protects against a local disk failure—it does **NOT** protect against a full **Central India** region outage!
- **Backups alone don't prove DR:** We must run actual restore and failover drills later to prove our **RPO 30 min** and **RTO 2 hr** targets.

---

## 14. Cost Control & Learning Budget

Because Azure is personally funded, cost is a first-class architectural constraint:

| Budget Threshold | Action |
|---|---|
| **USD 30–50 / month** | Preferred operating range |
| **USD 75 / month** | Review threshold (~58% of ceiling — investigate spend) |
| **USD 130 / month** | Planned ceiling (100%) |

**How we stay within budget:**
- Right-size `DEV`/`UAT` (smallest SKUs, Azure SQL Basic or Serverless auto-pause).
- Spin up costly labs (Azure Firewall, VPN Gateway, AKS) **only temporarily** for learning and destroy them via Terraform afterward.
- Evaluate App Service → Container Apps → AKS **one at a time**, never all three together.
- Configure **Azure Budget alerts** *(remember: alerts only notify—they do **not** automatically stop billing!)*.

---

## 15. 14-Phase Architecture Roadmap

| Phase | Subject | Status in Repo |
|---|---|---|
| **HLD-01** | Architecture Foundation (Well-Architected Framework) | Reviewed / Approved |
| **HLD-02** | Azure Landing Zone (8 Design Areas) | Closed / Approved |
| **HLD-03** | Management Groups & Subscriptions | Approved baseline |
| **HLD-04** | Environment Isolation (`DEV`, `UAT`, `PROD`) | Draft v1.0 (Complete — pending review) |
| **HLD-05** | Hub-and-Spoke Networking | Baseline in `04-hub-spoke-networking/` (LLD pending) |
| **HLD-06** | DNS, Routing & Traffic Flow | Outline in `09-dns-routing-traffic-flow/` |
| **HLD-07** | Application Hosting & Container Platform Selection | Outline in `10-application-hosting/` |
| **HLD-08** | Database, Storage & Backup | Outline in `11-database-storage/` |
| **HLD-09** | Security & Identity Implementation Design | Baseline in `05-identity-security-governance/` |
| **HLD-10** | Availability, DR & Failover | Outline in `12-high-availability-disaster-recovery/` |
| **HLD-11** | Monitoring & Observability | Baseline in `06-monitoring-observability/` |
| **HLD-12** | Terraform Architecture & Azure DevOps CI/CD | Baseline in `08-platform-automation-devops/` |
| **HLD-13** | Cost Estimation & Optimization | Outline in `13-cost-estimation/` |
| **HLD-14** | Consolidated Architecture Review & Approval | Checklist in `14-final-architecture/` |

---

## 16. Repository Structure & Complete Document Index

For every design phase, we keep **three** things: the **HLD doc** (what & why), **ADRs** (alternatives & trade-offs), and **Daily Learning / Meeting Notes** (commands, errors, fixes, and reviews).

| Directory | Purpose |
|---|---|
| [docs/01-requirements/](docs/01-requirements/README.md) | Approved ShopEasy v1.0 requirements (`REQ-01`–`REQ-30`) |
| [docs/02-high-level-design/](docs/02-high-level-design/) | All HLD modules (`01` WAF, `02` ALZ, `03` MG/Subs, `04` Environment Isolation, `04` Networking, `05` Security, `06` Monitoring, `07` Governance, `08` Automation, `09`–`14` outlines & sign-off) |
| [docs/03-low-level-design/](docs/03-low-level-design/README.md) | Pre-LLD inspection checklist & detailed implementation specs |
| [docs/architecture-decisions/](docs/architecture-decisions/README.md) | Architecture Decision Records (`ADR-001`–`ADR-005`) |
| [docs/daily-learning/](docs/daily-learning/README.md) | Daily hands-on learning logs, commands & troubleshooting |
| [docs/meeting-notes/](docs/meeting-notes/README.md) | Architecture review & decision history |
| `application/` | React frontend, `.NET 10 LTS` backend APIs, and tests |
| `terraform/` | `bootstrap/`, `platform/` (`governance/`, `networking/`), reusable `modules/`, and `environments/` (`dev`, `uat`, `prod`, `prod-dr`) |
| `pipelines/` | Azure DevOps YAML pipelines (`infrastructure/`, `application/`, `templates/`) |
| `scripts/` | `powershell/`, `bash/`, and `automation/` helper scripts |
| `security/` | `azure-policy/`, `rbac/`, `threat-model/`, and `scanning/` configs |
| `monitoring/` | `azure-monitor/`, `prometheus/`, and `grafana/` configs |
| `testing/` | `infrastructure/`, `performance/` (JMeter), and `security/` test suites |
| `runbooks/` | Operational procedures (`deployment/`, `rollback/`, `terraform-state-recovery/`, `incident-management/`, `disaster-recovery/`) |

*We build files progressively rather than filling the repo with empty placeholders. Never commit secrets, `.tfstate`, or `.tfplan` files to Git.*

---

## 17. Quick Plain-English Glossary

| Term | 1-Line Plain-English Explanation |
|---|---|
| **Blast Radius** | How much gets damaged if something breaks (smaller = safer) |
| **Landing Zone** | Pre-built, secure, governed Azure foundation before deploying apps |
| **Hub-and-Spoke** | One central network hub connected to isolated environment spoke networks |
| **Private Endpoint** | A private IP door inside your VNet for Azure SQL, Key Vault, or Storage |
| **Managed Identity** | Automatic, password-free identity for Azure apps |
| **OIDC / WIF** | Password-free trust between Azure DevOps and Azure |
| **Immutable Image** | A Docker container built once and promoted unchanged from `DEV` → `UAT` → `PROD` |
| **Idempotency** | Running the same action twice produces the same safe result without duplicates |
| **Drift** | When real Azure resources no longer match what is written in Terraform code |
| **RPO / RTO** | Max acceptable *data loss* time (RPO) / max acceptable *downtime* to recover (RTO) |
| **Runbook** | Step-by-step emergency/operations checklist for fixing issues |

---

## 18. Senior DevOps Mentor Advice (3 Golden Rules)

1. **Understand the architecture, not just the Azure service name.**  
   Don't just memorize "Private Endpoint." Understand *why* we need it, *how* Private DNS resolves the name to a private IP, *how* the backend reaches Azure SQL, and *why* a hosted pipeline agent can't reach it automatically.
2. **Always check the cost before deploying.**  
   Learn enterprise tools, but estimate first—especially for AKS, Azure Firewall, VPN Gateways, databases, and Log Analytics ingestion.
3. **Learn Terraform by building it yourself.**  
   Don't copy-paste blindly. Understand providers, resources, variables, modules, remote state, backends, dependency graphs, `plan`, `apply`, and pipelines. That is how you become independent.
