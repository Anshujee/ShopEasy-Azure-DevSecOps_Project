# ShopEasy — HLD-02 (Design Area 8): Platform Automation and DevOps

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Approved architectural baseline (HLD-02, 17 December 2026); module interfaces & YAML pending LLD  
**Objective:** Design a secure, scalable, reusable, and automated infrastructure deployment platform.

| Design Area | Status |
|---|---|
| 1. Azure billing and Microsoft Entra tenant | Approved baseline |
| 2. Identity and access management | Approved baseline |
| 3. Management group and subscription organization | Approved baseline |
| 4. Network topology and connectivity | Approved baseline |
| 5. Security | Approved baseline |
| 6. Management | Approved baseline |
| 7. Governance | Approved baseline |
| 8. Platform automation and DevOps | Approved baseline |

---

## 1. Learning Roadmap

| Step | Concept |
|---|---|
| 1 | Platform automation |
| 2 | Infrastructure as Code |
| 3 | Declarative vs. imperative automation |
| 4 | Terraform architecture |
| 5 | Terraform providers and resources |
| 6 | Terraform modules |
| 7 | Terraform state |
| 8 | Remote backend and state locking |
| 9 | Terraform environment separation |
| 10 | Terraform bootstrapping |
| 11 | Git and source control architecture |
| 12 | Azure DevOps architecture |
| 13 | CI/CD fundamentals |
| 14 | Azure DevOps agents |
| 15 | Service connections |
| 16 | Infrastructure CI/CD pipelines |
| 17 | Application CI/CD pipelines |
| 18 | DevSecOps |
| 19 | Approval gates |
| 20 | Terraform drift detection |
| 21 | Rollback and recovery |
| 22 | Platform engineering |
| 23 | ShopEasy automation architecture |
| 24 | Repository structure |
| 25 | Architectural decisions |

---

## 2. What is Platform Automation?

Platform automation is the process of automatically provisioning, configuring, securing, and managing the infrastructure and shared services required by applications.

### Real-Life Example — Car Manufacturing Factory
Imagine a company that manufactures 1,000 cars every month. Without standardized instructions, manual assembly causes inconsistent quality, human errors, delays, and higher costs. Instead, the company establishes an automated production line:

| Car Manufacturing Factory | Azure Platform Automation |
|---|---|
| Car design | Infrastructure architecture — HLD and LLD |
| Manufacturing instructions | Terraform configuration |
| Assembly line | Azure DevOps Pipelines |
| Quality inspection | Automated testing and security checks |
| Final approval | Production deployment approval |
| Finished vehicle | Deployed Azure infrastructure |
| Maintenance | Monitoring and operational automation |

### Manual Deployment vs. Automated Deployment
Deploying 18 resource types across `DEV`, `UAT`, and `PROD` equals ~54 resource instances (excluding shared infrastructure and DR).

| Manual Deployment | Automated Deployment |
|---|---|
| Azure portal configuration | Terraform configuration |
| Higher risk of human error | Repeatable deployment |
| Difficult to reproduce | Reusable code |
| Changes may be undocumented | Git version history |
| Manual security verification | Automated security checks |
| Difficult environment consistency | Standardized environments |
| Manual recovery procedures | Repeatable recovery workflows |

---

## 3. Infrastructure as Code (IaC) & Declarative vs. Imperative

**Infrastructure as Code (IaC)** defines and manages infrastructure using machine-readable configuration files. **Terraform** is our approved primary IaC tool for ShopEasy.

| Imperative (e.g., PowerShell `New-AzResourceGroup`) | Declarative (e.g., Terraform `azurerm_resource_group`) |
|---|---|
| Describes **how** to perform a task | Describes the **desired result** |
| Explicit execution instructions | Tool determines required changes |
| Common in scripts | Common in IaC |

### Idempotency
Repeatedly executing an operation produces the same intended result without unnecessary additional changes (1st `apply` creates 1 VNet; 2nd and 3rd `apply` make no changes).

---

## 4. Terraform Architecture, Providers & Lifecycle

- **Core Components:** Terraform Core, HCL, Provider (`AzureRM`, `AzureAD`, `AzAPI`, `Random`, `Kubernetes`, `Helm`), Resource (manages infrastructure), Data Source (reads existing infrastructure without managing it), Module, State, Backend.
- **Lifecycle:** `terraform init` → `terraform fmt` → `terraform validate` → `terraform plan` → `terraform apply` → (`terraform destroy` when removing).
- **Plan Review:** Always review `+ Create`, `~ Update`, `− Destroy`, and **replacement** operations before applying.

---

## 5. Terraform Modules & Reusability

A **Terraform module** packages reusable infrastructure (`main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `README.md`) so `DEV`, `UAT`, and `PROD` can call the same module with different parameters. We will also evaluate **Azure Verified Modules (AVM)**.

---

## 6. Terraform State, Remote Backend & State Locking

- **Terraform State:** Maps configuration to real Azure resources (like a warehouse inventory register). **Never commit `.tfstate` to Git** (it can contain sensitive attributes).
- **Remote Backend:** Azure Storage Account (`use_azuread_auth = true` with Entra ID, scoped RBAC, public blob access disabled, Private Endpoint preferred, blob versioning, soft delete, and selective `CanNotDelete` lock).
- **State Locking:** Azure Blob Storage leases block concurrent `terraform apply` runs against the same state. Never force-unlock without investigating.

---

## 7. Environment Separation, Blast Radius & Bootstrapping

- **Recommended Approach:** Reusable modules + separate environment root configurations (`dev/`, `uat/`, `prod/`, `prod-dr/`, plus `platform/governance/` and `platform/networking/` where justified) + independent state files + scoped deployment identities.
- **State Boundary Trade-off (HLD-02 Section 11.3):** Exact state count will be finalized in LLD—too few states create a large blast radius, while too many increase dependency and operational complexity. Commit `.terraform.lock.hcl` for reproducible provider versions (`AUT-05`).
- **Bootstrapping & Backend Protection (HLD-02 Section 11.4):** Create the Terraform backend storage account/containers via a dedicated bootstrap process (approved temporary method) before initializing remote state, and document state migration/recovery. **The ordinary workload pipeline must never be able to destroy the backend it depends on.**

---

## 8. Git Flow, Azure DevOps & CI/CD Fundamentals

- **Git Flow:** `feature/*` (validate/scan/plan) → `develop` (`DEV`) → `release/*` (`UAT`) → `main` (`PROD`) → `hotfix/*` (urgent fixes). Protected branches, PRs, and approvals are mandatory.
- **Azure DevOps:** Azure Boards (work items), Azure Repos / GitHub, Azure Pipelines (CI/CD), Azure Test Plans, Azure Artifacts.
- **CI vs. Continuous Delivery vs. Continuous Deployment:** ShopEasy `PROD` uses **Continuous Delivery** with manual production approval.

---

## 9. Azure DevOps Agents & Service Connections

- **Agents:** Microsoft-hosted agents for formatting, validation, compilation, and public scanning; **network-connected / self-hosted agents** for private Terraform backend access, private app deployment, and private testing. **A Microsoft-hosted agent does not automatically reach a private endpoint; RBAC alone does not solve DNS or network reachability.** Validate private DNS, routing, backend reachability, patching, concurrency, and cost.
- **Service Connections & Gates:** Use **Workload Identity Federation (WIF)** with separate identities (`sc-shopeasy-platform`, `sc-shopeasy-dev`, `sc-shopeasy-uat`, `sc-shopeasy-prod`, `sc-shopeasy-prod-dr`), authorized only to pipelines that require them. Configure approval checks on **protected Azure DevOps environments/resources** rather than relying solely on editable YAML.

---

## 10. Infrastructure & Application CI/CD Pipelines

```mermaid
flowchart LR
    S1["1. Source<br/>(Git PR)"] --> S2["2. Validate<br/>(fmt, init, validate, lint)"]
    S2 --> S3["3. Security<br/>(Checkov, Gitleaks, policy)"]
    S3 --> S4["4. Plan<br/>(terraform plan -out=tfplan)"]
    S4 --> S5["5. Approve<br/>(Review changes & costs)"]
    S5 --> S6["6. Apply<br/>(terraform apply tfplan)"]
    S6 --> S7["7. Verify & Handover<br/>(Compliance & monitoring)"]
```

- **Infrastructure Pipeline (9-Step Flow, HLD-02 Section 11.7):** Checkout source → Terraform `fmt` & `validate` → IaC lint & security scan (`TFLint`/`Checkov`) → generate environment-specific plan → publish saved plan securely → protected-environment approval & destructive-change review → apply reviewed saved plan → validate resources → publish results. **Saved plans must be protected, tied to the exact commit and state, regenerated if stale, and never committed to Git (plan files can contain sensitive data).**
- **Application Pipeline (10-Step Flow, HLD-02 Section 11.8):** Checkout source → build & test frontend/backend → scan source & dependencies → build Docker images → scan images & generate SBOM where selected → push approved images to ACR → deploy & validate `DEV` → promote the **same immutable image digest** to `UAT` → obtain `PROD` approval → deploy & validate `PROD`. Environment-specific config and secrets are injected separately from the immutable artifact.
- **DevSecOps Tools:** `TFLint`, `Checkov`, `Trivy`, `Gitleaks`, `SonarQube`, `Azure Policy`, `Microsoft Defender for Cloud`, `Syft` (SBOM) — final selection evaluated in LLD to avoid unnecessary overlap.

---

## 11. Drift Detection, Rollback & Platform Engineering

- **Drift Detection:** Scheduled `terraform plan -detailed-exitcode` (`0` = no changes, `1` = error, `2` = changes detected). Detect and report drift rather than auto-remediating production.
- **Rollback:** App rollback restores the previous immutable image (checking DB schema compatibility). Infrastructure rollback requires careful plan/reconciliation—restoring an old state file does not restore data.
- **Platform Engineering:** Standardized Terraform modules and pipeline templates form a **golden path** for application delivery.

---

## 12. Infrastructure Deployment Sequence & Cost Optimization

- **Phased Sequence:** Phase 0 (Assessment) → Phase 1 (Bootstrap) → Phase 2 (Governance) → Phase 3 (Shared Networking) → Phase 4 (App Networking) → Phase 5 (Shared App Services) → Phase 6 (Data Services) → Phase 7 (App Hosting) → Phase 8 (App Deployment) → Phase 9 (Validation) → Phase 10 (Recovery Validation).
- **Cost Optimization:** On-demand `DEV`/`UAT` labs, scheduled VM deallocation, temporary AKS clusters, and automated cleanup (e.g., 4 hrs/day × 15 days = ~\$6/month vs. \$72/month continuous).

---

## 13. Proposed Architectural Decisions (`AUT-01`–`AUT-32`)

| Decision ID | Architectural Decision |
|---|---|
| `AUT-01` | Adopt Infrastructure as Code as the primary provisioning approach |
| `AUT-02` | Use Terraform as the primary infrastructure automation tool |
| `AUT-03` | Implement reusable Terraform modules |
| `AUT-04` | Evaluate Azure Verified Modules where appropriate |
| `AUT-05` | Control Terraform and provider versions |
| `AUT-06` | Use Azure Storage for remote Terraform state |
| `AUT-07` | Implement backend encryption and scoped access |
| `AUT-08` | Enable appropriate state recovery protections |
| `AUT-09` | Use backend-supported state locking |
| `AUT-10` | Separate `DEV`, `UAT`, and `PROD` Terraform configurations |
| `AUT-11` | Maintain separate state boundaries to reduce blast radius |
| `AUT-12` | Maintain a dedicated bootstrap process |
| `AUT-13` | Reuse existing Azure infrastructure where appropriate |
| `AUT-14` | Use Git Flow as the initial branching strategy |
| `AUT-15` | Implement pull requests and protected branches |
| `AUT-16` | Use Azure DevOps Pipelines for CI/CD |
| `AUT-17` | Separate infrastructure and application pipelines |
| `AUT-18` | Implement reusable pipeline templates |
| `AUT-19` | Use workload identity federation for Azure service connections |
| `AUT-20` | Separate environment deployment identities |
| `AUT-21` | Use network-connected agents for private resource operations |
| `AUT-22` | Integrate automated Terraform validation and linting |
| `AUT-23` | Implement DevSecOps security scanning |
| `AUT-24` | Separate Terraform plan and apply stages |
| `AUT-25` | Require production approval and destructive-change review |
| `AUT-26` | Promote immutable application artifacts across environments |
| `AUT-27` | Implement post-deployment validation |
| `AUT-28` | Implement scheduled infrastructure drift detection |
| `AUT-29` | Maintain infrastructure and application recovery runbooks |
| `AUT-30` | Automate approved nonproduction cleanup and cost controls |
| `AUT-31` | Protect secrets, state files, and execution plans |
| `AUT-32` | Maintain traceability between work items, code, and deployments |

---

## 14. Practical Implementation Learning Tracker (0/32 Completed)

- [ ] Install and configure Terraform
- [ ] Understand HCL syntax from scratch
- [ ] Configure AzureRM provider
- [ ] Create Terraform resources & use data sources
- [ ] Understand variables, locals, and outputs
- [ ] Create reusable Terraform modules & explore AVM
- [ ] Implement remote backend, state locking, and state recovery
- [ ] Learn `terraform import` & separate environment configurations
- [ ] Configure Git branch protection & Azure DevOps YAML
- [ ] Configure Microsoft-hosted and self-hosted Linux agents
- [ ] Configure federated service connections
- [ ] Create Terraform CI/CD pipelines, templates, and approval gates
- [ ] Implement `Checkov`, `TFLint`, `Gitleaks`, and container scanning
- [ ] Build Docker images, push to ACR, and deploy through pipelines
- [ ] Implement drift detection, rollback/recovery, lab cleanup, and cost estimation

---

## 15. HLD-02 — Overall Azure Landing Zone Review (8/8)

1. Azure billing and Entra tenant — Approved baseline
2. Identity and access management — Approved baseline
3. Resource organization — Approved baseline
4. Network topology and connectivity — Approved baseline
5. Security — Approved baseline
6. Management — Approved baseline
7. Governance — Approved baseline
8. Platform automation and DevOps — Approved baseline (`AUT-01`–`AUT-32` in [HLD-02](../02-azure-landing-zone/README.md))

---

## 16. Official Learning References

- [Platform automation and DevOps](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/platform-automation-devops)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [AzureRM backend](https://developer.hashicorp.com/terraform/language/backend/azurerm)
- [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/)
- [Azure DevOps documentation](https://learn.microsoft.com/en-us/azure/devops/)
- [Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/)
- [Checkov documentation](https://www.checkov.io/)
- [Trivy documentation](https://trivy.dev/)
