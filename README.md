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
| `docs/02-high-level-design/` | 14-module High-Level Design (WAF, Landing Zone, Networking, Compute, Data, Security, DR, CI/CD, Cost) |
| `docs/03-low-level-design/` | Detailed implementation specifications per domain |
| `docs/architecture-decisions/` | Architecture Decision Records (ADRs) |
| `docs/daily-learning/` | Daily learning logs, commands, troubleshooting, and takeaways |
| `architecture/` | HLD, LLD, network, and disaster recovery diagrams |
| `application/` | React frontend, .NET 10 LTS backend services, and tests |
| `terraform/` | Remote state bootstrap, reusable modules, and `dev` / `uat` / `prod` environments |
| `pipelines/` | Azure DevOps YAML pipelines and reusable templates |
| `scripts/` | PowerShell, Bash, and automation helper scripts |
| `monitoring/` | Azure Monitor, Prometheus, Grafana, and alert rules |
| `security/` | Azure Policy definitions and RBAC matrices |
| `testing/` | Infrastructure, performance (JMeter), security, and DR test suites |
| `runbooks/` | Operational runbooks for deployment, rollback, incidents, and DR |

## Current Progress

- [x] **Phase 1 — Requirements Baseline (`v1.0`)**: [docs/01-requirements/README.md](docs/01-requirements/README.md)
- [x] **Phase 2 — HLD-01 (Azure Well-Architected Framework)**: [docs/02-high-level-design/01-well-architected-framework/README.md](docs/02-high-level-design/01-well-architected-framework/README.md)
- [ ] **Phase 2 — HLD-02 (Azure Landing Zone & CAF)**: Next up
