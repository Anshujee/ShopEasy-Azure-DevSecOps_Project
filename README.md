# ShopEasy-Azure-DevOps

Production-grade Azure & DevOps reference architecture and learning project for **ShopEasy** — a React and .NET 10 LTS microservices-based e-commerce application.

## Project Goals

- Design and implement a **production-grade enterprise reference architecture** on Microsoft Azure while maintaining a **cost-optimized learning budget** (USD 30–50/month preferred, USD 75 review threshold, USD 130 planned ceiling).
- Follow real-world engineering standards: Infrastructure as Code (Terraform), CI/CD (Azure DevOps Pipelines), Git Flow, containerization (Docker & ACR), private networking, Zero Trust identity, observability, and disaster recovery.
- Build and validate step by step, documenting every phase, decision (ADR), and daily learning note.

## Repository Structure

| Directory | Purpose |
|---|---|
| `docs/01-requirements/` | Approved business, technical, security, and cost requirements (`v1.0`) |
| `docs/02-high-level-design/` | High-Level Design modules (`01` WAF, `02` Azure Landing Zone baseline & Design Areas 3–8, `09`–`14` workload, data, DR, cost & sign-off) |
| `docs/03-low-level-design/` | Detailed implementation specifications and pre-LLD verification |
| `docs/architecture-decisions/` | Architecture Decision Records (ADRs) |
| `docs/daily-learning/` | Daily learning logs, commands, troubleshooting, and takeaways |
| `docs/meeting-notes/` | Stakeholder reviews, design discussions, and decision notes |
| `application/` | React frontend, .NET 10 LTS backend services (`frontend/`, `backend/`, `tests/`) |
| `terraform/` | Remote state `bootstrap/`, `platform/` (`governance/`, `networking/`), reusable `modules/`, and `environments/` (`dev`, `uat`, `prod`, `prod-dr`) |
| `pipelines/` | Azure DevOps YAML pipelines (`infrastructure/`, `application/`, `templates/`) |
| `scripts/` | `powershell/`, `bash/`, and `automation/` helper scripts |
| `monitoring/` | `azure-monitor/`, `prometheus/`, and `grafana/` dashboards and alert rules |
| `security/` | `azure-policy/`, `rbac/`, `threat-model/`, and `scanning/` configurations |
| `testing/` | `infrastructure/`, `performance/` (JMeter), and `security/` test suites |
| `runbooks/` | Operational runbooks (`deployment/`, `rollback/`, `terraform-state-recovery/`, `incident-management/`, `disaster-recovery/`) |

## Current Progress

- [x] **Phase 1 — Requirements Baseline (`v1.0`)**: [docs/01-requirements/README.md](docs/01-requirements/README.md)
- [x] **Phase 2 — HLD-01 (Azure Well-Architected Framework)**: [docs/02-high-level-design/01-well-architected-framework/README.md](docs/02-high-level-design/01-well-architected-framework/README.md)
- [x] **Phase 2 — HLD-02 (Azure Landing Zone Architecture — Approved Baseline, 17 Dec 2026)**: [docs/02-high-level-design/02-azure-landing-zone/README.md](docs/02-high-level-design/02-azure-landing-zone/README.md)
- [x] **Phase 2 — HLD-02 Design Areas 3–8 & HLD-09–HLD-14**: [docs/02-high-level-design/](docs/02-high-level-design/14-final-architecture/README.md) (consolidated under HLD-02; LLD validation pending)
- [ ] **Phase 2 — HLD-04 (Environment Isolation and Architecture)**: [docs/02-high-level-design/04-environment-isolation/README.md](docs/02-high-level-design/04-environment-isolation/README.md) — Draft v1.0 complete (all 13 topics covered; `HLD04-01`–`HLD04-15` pending review)
- [ ] **Phase 3 — Pre-LLD Inspection & Low-Level Design (LLD)**: [docs/03-low-level-design/README.md](docs/03-low-level-design/README.md) — Next up
