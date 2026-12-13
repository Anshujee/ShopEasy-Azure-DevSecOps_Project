# ShopEasy — HLD-01: Azure Well-Architected Framework

**Date:** 13 December 2026  
**Version:** 1.1 (Production-Grade Revision)  
**Status:** HLD-01 approved; technical validation pending  
**Baseline:** Approved ShopEasy Requirements v1.0 (`REQ-01`–`REQ-30`)

## 1. Objective

Establish the architectural foundation for **ShopEasy**—a React and .NET 10 LTS microservices-based e-commerce platform (Catalog API, Order API, Background Worker, and Admin Portal)—using the five pillars of the **Azure Well-Architected Framework (WAF)**.

Our goal is to enforce **real-world, production-grade engineering standards** (Zero Trust identity, Infrastructure as Code, automated DevSecOps gates, observability, and tested disaster recovery) within a **cost-conscious learning budget**.

## 2. Approved Design Inputs

| Requirement | Baseline |
|---|---|
| Cloud & Regions | Azure Global — **Central India** (Primary) / **South India** (DR) (`REQ-06`) |
| Environments | `DEV`, `UAT`, `PROD` with strict isolation (`REQ-09`, `REQ-10`) |
| Application Stack | React frontend, .NET 10 LTS backend, Docker on Linux, ACR (`REQ-02`, `REQ-03`) |
| Production Availability | 99% monthly (max 7h 12m downtime / 30 days) (`REQ-13`) |
| RPO / RTO & DR | RPO 30 minutes / RTO 2 hours; Active-passive (`REQ-14`) |
| Traffic Targets | 10 average / 50 peak concurrent users; 20 peak requests/sec (`REQ-04`) |
| Budget Targets | USD 30–50/month preferred; review at USD 75; USD 130 ceiling (`REQ-26`) |
| Networking | Hub-and-spoke from scratch; private endpoints for data (`REQ-08`, `REQ-11`, `REQ-12`) |
| Hosting | Sequential evaluation: App Service, Container Apps, and AKS (`REQ-03`) |
| Delivery & IaC | Terraform, Azure DevOps Pipelines, Git Flow (`REQ-21`–`REQ-23`) |

> **Note:** These are planning targets, not demonstrated service levels or verified costs.

## 3. Five Pillars & Production-Grade Design Principles

### 3.1 Reliability

Reliability ensures the application remains functional and recovers from failures within defined objectives.

**Design principles:**
- **Eliminate Single Points of Failure (SPOF):** Separate frontend, backend APIs, background workers, and database (`REQ-02`).
- **Stateless & Resilient Services:** Design APIs to be stateless; use retries with exponential backoff, idempotency keys, and Dead-Letter Queues (DLQs) for asynchronous messaging (`REQ-05`).
- **Health Probes & Traffic Distribution:** Implement `/health/live` and `/health/ready` endpoints and route traffic only to healthy instances (`REQ-13`).
- **Availability & Redundancy:** Evaluate Availability Zones, replica counts, and autoscaling per hosting platform. (Availability sets apply to VMs, not PaaS/containers.)
- **Active-Passive DR:** Use Central India as primary and South India for recovery (`REQ-06`, `REQ-14`). Validate Azure SQL PITR/geo-replication and Blob GRS (`REQ-11`, `REQ-12`, `REQ-15`) through actual failover/restore drills—backups alone do not guarantee RPO/RTO.

### 3.2 Security

Security protects identities, workloads, and customer data following **Zero Trust** principles.

**Design principles:**
- **Secretless Authentication:** Use Microsoft Entra ID, least-privilege Azure RBAC, Managed Identities for runtime, and **Workload Identity Federation (OIDC)** for Azure DevOps pipelines (`REQ-16`). Never store static credentials in code, Git, or pipelines.
- **Secrets & Configuration:** Store secrets in **Azure Key Vault**; separate environment configurations (`REQ-18`).
- **Network Isolation:** Disable public network access on Azure SQL and use **Private Endpoints** (`REQ-11`). Keep `DEV`/`UAT` private; expose `PROD` only through controlled HTTPS ingress/WAF (`REQ-09`).
- **Governance & DevSecOps:** Enforce mandatory tags and guardrails via **Azure Policy** (`REQ-17`, `REQ-28`). Integrate IaC scanning (`tfsec`/`Checkov`), dependency scanning, container image scanning (`Trivy`), and secret scanning into CI/CD (`REQ-17`, `REQ-23`).

### 3.3 Cost Optimization

Cost optimization delivers production-grade patterns without unnecessary spend.

**Design principles:**
- **Right-Sizing & Ephemeral Labs:** Use smallest suitable tiers; spin up `DEV`, `UAT`, and DR labs on-demand and destroy costly resources (e.g., Azure Firewall, VPN Gateway, AKS) after validation (`REQ-27`).
- **Sequential Hosting Evaluation:** Deploy App Service, Container Apps, and AKS sequentially—never keep all three running simultaneously (`REQ-03`, `REQ-27`).
- **FinOps & Visibility:** Enforce mandatory tags (`Application`, `Environment`, `Owner`, `CostCenter`, `ManagedBy`) (`REQ-28`) and configure Azure Budget alerts at USD 50, USD 75, and USD 130 (`REQ-26`).
- **Honest Gap Tracking:** Distinguish the enterprise reference architecture from the cost-optimized learning implementation; document any temporary trade-offs.

> **Important:** Azure Budget alerts notify—they do not automatically stop spending.

### 3.4 Operational Excellence

Operational excellence ensures repeatable, auditable, and automated delivery.

**Design principles:**
- **Infrastructure as Code:** Use modular, version-pinned Terraform with remote Azure Blob state, state locking, and separate state files per environment (`REQ-21`).
- **Git Flow & Branch Protection:** Enforce `main`, `develop`, `feature/*`, `release/*`, and `hotfix/*` with Pull Requests, peer/self-review, and automated build validation (`REQ-22`).
- **Immutable Artifact Promotion:** Build, test, and scan Docker images once; promote the exact same immutable image tag across `DEV` -> `UAT` -> `PROD` (`REQ-23`).
- **Controlled Releases & Rollbacks:** Require manual approval for `PROD`, post-deployment smoke tests, and a documented rollback plan before every release (`REQ-24`).
- **Observability & Runbooks:** Implement Azure Monitor, Log Analytics, and Application Insights first, followed by Prometheus and Grafana (`REQ-19`). Maintain actionable runbooks (`runbooks/`) and daily learning notes (`docs/daily-learning/`) (`REQ-20`, `REQ-29`).

### 3.5 Performance Efficiency

Performance efficiency ensures the platform handles peak demand smoothly.

**Design principles:**
- **Scaling & Caching:** Evaluate horizontal autoscaling and caching (e.g., Redis) for catalog read-heavy workloads (`REQ-05`).
- **SLIs & SLOs:** Define explicit response-time (e.g., p95 latency) and error-rate acceptance criteria before load testing (`REQ-04`).
- **Load Validation:** Use JMeter to simulate 10 average / 50 peak concurrent users and 20 peak requests/sec (`REQ-04`, `REQ-25`).

## 4. Pillar-to-Control & Verification Matrix

| WAF Pillar | Production-Grade Control | Verification Method |
|---|---|---|
| **Reliability** | Multi-component separation, health probes, SQL PITR/GRS, Active-Passive DR | Smoke tests, failover & restore drills (`testing/disaster-recovery/`) |
| **Security** | Entra ID, Managed Identities, OIDC, Key Vault, Private Endpoints, Azure Policy | CI/CD SAST/IaC/Container scans (`testing/security/`), RBAC audit |
| **Cost Optimization** | Mandatory tags, Budget alerts, sequential hosting, teardown scripts | Azure Cost Management review, `terraform destroy` verification |
| **Operational Excellence** | Modular Terraform, Git Flow, Azure DevOps YAML, immutable images, runbooks | PR checks, `terraform plan` review, pipeline gates |
| **Performance Efficiency** | Autoscaling rules, caching evaluation, Application Insights | JMeter 20 RPS load test (`testing/performance/`) |

## 5. Architecture Trade-Offs

| Design Choice | Benefit | Trade-Off |
|---|---|---|
| Multiple replicas | Eliminates single-instance SPOF | Higher compute cost |
| Private Endpoints | Zero public exposure for data | Per-endpoint cost + Private DNS complexity |
| Secondary region (South India) | Meets 2h RTO / 30m RPO | Replication & standby cost |
| Autoscaling | Handles 10 -> 50 user spikes | Tuning & cold-start complexity |
| Centralized monitoring | Faster MTTR & root-cause analysis | Log ingestion & retention cost |

## 6. Decisions & Open Items

- **Decided:** The five WAF pillars and production-grade controls above govern all subsequent HLD and LLD modules.
- **Open (to be resolved in HLD-02 through HLD-14):** Final hosting platform, exact SKUs, VNet CIDRs, ingress/WAF/Firewall topology, SQL replication tier, and p95 latency SLOs.
- **Status:** No Azure resources were provisioned in HLD-01.

## 7. References

- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)
- [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/)
- [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/)
- [Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/)
- [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/)
- [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/)

## 8. Next Step

Proceed to **HLD-02: Cloud Adoption Framework & Azure Landing Zones** (`docs/02-high-level-design/02-azure-landing-zone/README.md`) to assess existing management groups, subscriptions, and policies, and design the hub-and-spoke foundation.
