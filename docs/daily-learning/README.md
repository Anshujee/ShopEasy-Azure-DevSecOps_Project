# ShopEasy — Daily Learning Log & Progress Analysis

Track hands-on learning sessions, concepts mastered, architectural decisions, commands, troubleshooting, and takeaways (`REQ-29`).

---

## Visual Learning Journey (Days 1–5)

```mermaid
flowchart LR
    D1["Day 1 (Dec 13)<br/>Reqs, WAF, CAF/ALZ,<br/>Billing & IAM"] --> D2["Day 2 (Dec 14)<br/>MGs, Subscriptions &<br/>Hub-Spoke Network"]
    D2 --> D3["Day 3 (Dec 15)<br/>Security, Monitor,<br/>Governance & Automation"]
    D3 --> D4["Day 4 (Dec 17 & 20)<br/>ADRs, Scaffolding &<br/>HLD-04 Topics 1–4"]
    D4 --> D5["Day 5 (Dec 21)<br/>HLD-04 Topics 5–7:<br/>IAM, Data & Secrets"]
```

---

## Day-Wise Learning Index

| Day | Date | Topics Covered | Decision IDs | Log File |
|---|---|---|---|---|
| **Day 1** | `2026-12-13` | Requirements v1.0, HLD-01 (WAF), HLD-02 (CAF/ALZ), Design Area 1 (Billing & Entra), Design Area 2 (IAM) | `REQ-01`–`30`, `IAM-01`–`13` | [2026-12-13-waf-caf-alz-billing-iam.md](./2026-12-13-waf-caf-alz-billing-iam.md) |
| **Day 2** | `2026-12-14` | HLD-02 Design Area 3 (MGs & Subscriptions), Design Area 4 (Hub-and-Spoke Networking) | `RO-01`–`13`, `NET-01`–`18` | [2026-12-14-mg-subscriptions-hub-spoke-networking.md](./2026-12-14-mg-subscriptions-hub-spoke-networking.md) |
| **Day 3** | `2026-12-15` | HLD-02 Design Area 5 (Security), 6 (Management), 7 (Governance), 8 (Platform Automation), HLD-09–14 Baselines | `SEC-01`–`20`, `MGT-01`–`22`, `GOV-01`–`26`, `POL-01`–`20`, `AUT-01`–`32` | [2026-12-15-security-monitoring-governance-automation.md](./2026-12-15-security-monitoring-governance-automation.md) |
| **Day 4** | `2026-12-17` & `2026-12-20` | Repo Alignment, `ADR-001`–`ADR-005`, HLD-04 Overview (13 topics) & Topic 4 (Network Isolation) | `HLD04-01`–`35` | [2026-12-20-hld04-environment-isolation-and-networking.md](./2026-12-20-hld04-environment-isolation-and-networking.md) |
| **Day 5** | `2026-12-21` | HLD-04 Topic 5 (Identity Isolation), Topic 6 (Database & Storage Isolation), Topic 7 (Secrets & Config Isolation) | `HLD04-36`–`125` | [2026-12-21-hld04-iam-data-secrets-isolation.md](./2026-12-21-hld04-iam-data-secrets-isolation.md) |

---

## Comprehensive Concept Coverage Analysis (As of 21 Dec 2026)

| Domain | Core Concepts Mastered (Design Level) | Real-World Analogies Used | Hands-On Labs Planned |
|---|---|---|---|
| **Cloud Adoption & Architecture** | CAF (Strategy/Plan/Ready/Adopt + Govern/Secure/Manage), ALZ (Platform vs. App), WAF (5 pillars), ADRs | Residential Society (ALZ) | — |
| **Billing, Tenant & Resource Org** | Single Entra tenant, MOSP/MCA/EA/MPA, Budgets ≠ spending caps, MGs, 3-subscription Balanced model, Subscription Vending | Multinational Company, 100-subscription Policy | — |
| **Identity & Access (IAM)** | AuthN vs. AuthZ, Entra groups, RBAC (`Principal + Role + Scope`), Managed Identities, WIF/OIDC, PIM/JIT, Mgmt vs. Data plane, SQL Entra Auth | Employee ID Card, Production Server Room (3 checkpoints) | 20 IAM Labs |
| **Networking & Isolation** | VNet, CIDR (5 reserved IPs), Hub-and-Spoke (6 VNets/2 regions), non-transitive peering, NSG/ASG/Firewall/UDR/NAT/AppGW/WAF/Front Door, Private Endpoints + Private DNS | Office Building, 20-app centralization, Corporate Office | — |
| **Database & Storage** | Azure SQL logical server vs. DB, Elastic Pools, Synthetic/Sanitized data vs. DDM, Blob Storage, `LRS`/`ZRS`/`GRS`/`GZRS`/`RA-*`, Replication ≠ Backup, PITR, `prevent_destroy` vs. migrations | Mobile Phone (`P001`–`P003`), Library, Shared Vehicles, Warehouse | 20 Data Labs |
| **Security & Secrets** | Shared Responsibility, Zero Trust, Defense in Depth, Defender (CSPM/CWPP) vs. Sentinel, CIA Triad, STRIDE, Key Vault (Secrets/Keys/Certs/RBAC/Soft Delete/Purge Protection), Encryption vs. Hashing vs. Base64, App Config & Feature Flags, Docker BuildKit secrets, React security, AKS WIF + CSI, `sensitive = true` myth | International Airport, Digital Locker Room | 30 Secrets Labs + 17 Security Items |
| **Monitoring & Observability** | Monitoring vs. Observability, Metrics/Logs/Traces, Azure Monitor, LAW, KQL, Diagnostic Settings, App Insights/OpenTelemetry, AMA/DCR, Alerts (`Sev 0`–`4`), Service vs. Resource Health, Prometheus/Grafana/PromQL, SLI/SLO/SLA, Incident Mgmt | Hospital Management | 22 Monitoring Items |
| **Governance** | Governance vs. Security vs. Management, Azure Policy vs. RBAC, Effects (`Audit`/`Deny`/`Modify`/`DINE`), Initiatives, Exemptions vs. Exclusions, Remediation, Resource Locks, Naming/Tagging, Resource Graph, Policy as Code | Residential Society Rules, Driving License vs. Traffic Rules | 24 Governance Items |
| **Platform Automation & DevOps** | IaC, Declarative vs. Imperative, Idempotency, Terraform Core/Modules/AVM/State/Locking/Bootstrap, Git Flow, Azure DevOps Pipelines & Agents, Immutable Image Promotion, Drift Detection (`-detailed-exitcode`), Rollback | Car Manufacturing Factory, Warehouse Inventory Register | 32 Automation Items |

---

## Overall Project Progress Snapshot

- **HLD-01 (WAF):** Complete
- **HLD-02 (Azure Landing Zone — 8/8 Design Areas):** Complete
- **HLD-03 (Management Groups & Subscriptions):** Complete
- **HLD-04 (Environment Isolation):** **7 / 12 topics complete** (`HLD04-01`–`HLD04-125` proposed)
- **HLD-09 through HLD-14:** Initialized & enriched (pending deep-dive review)
- **Total Architectural / Policy Decisions Documented:**
  - `IAM`: 13 | `RO`: 13 | `NET`: 18 | `SEC`: 20 | `MGT`: 22 | `GOV`: 26 | `POL`: 20 | `AUT`: 32 | `HLD04`: 125 → **289 documented decisions & policy items!**
- **Total Planned Practical Labs:** **70+ core topic labs** (plus HLD-02 implementation trackers) — *0 executed yet (currently completing HLD phase).*
- **Next Session:** **HLD-04 Topic 8 — Terraform State Isolation**.

---

## Session Template (`YYYY-MM-DD-topic.md`)

```markdown
# YYYY-MM-DD — <Session Topic>

## Goal
## Concepts Covered
## Commands / Configurations Tested
## Issues & Troubleshooting
## Cost Impact / Cleanup Performed
## Key Takeaways & Next Step
```
