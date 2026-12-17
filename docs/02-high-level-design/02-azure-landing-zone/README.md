# HLD-02 — Azure Landing Zone Architecture

**Project:** ShopEasy  
**Version:** 1.0 | **Date:** 17 December 2026  
**Status:** Approved architectural baseline; detailed design and implementation validation pending  
**Primary region:** Central India | **Secondary / DR region:** South India  
**IaC:** Terraform | **CI/CD:** Azure DevOps Pipelines | **Branching:** Git Flow

> **Companion Design-Area Documents:**
> - Design Areas 1–2 Deep Dive (`IAM-01`–`IAM-13`): [design-areas-1-2-iam-reference.md](./design-areas-1-2-iam-reference.md)
> - Design Area 3 (Resource Organization, `RO-01`–`RO-13`): [../03-management-groups-subscriptions/README.md](../03-management-groups-subscriptions/README.md)
> - Design Area 4 (Networking, `NET-01`–`NET-18`): [../04-hub-spoke-networking/README.md](../04-hub-spoke-networking/README.md)
> - Design Area 5 (Security, `SEC-01`–`SEC-20`): [../05-identity-security-governance/README.md](../05-identity-security-governance/README.md)
> - Design Area 6 (Management, `MGT-01`–`MGT-22`): [../06-monitoring-observability/README.md](../06-monitoring-observability/README.md)
> - Design Area 7 (Governance, `GOV-01`–`GOV-26`, `POL-01`–`POL-20`): [../07-governance/README.md](../07-governance/README.md)
> - Design Area 8 (Platform Automation & DevOps, `AUT-01`–`AUT-32`): [../08-platform-automation-devops/README.md](../08-platform-automation-devops/README.md)

---

## 1. Purpose and approval status

This document consolidates the ShopEasy Azure Landing Zone discussions across all eight design areas. It is the reference baseline for Low-Level Design (LLD), implementation planning, Terraform development, CI/CD engineering, testing, and operational documentation.

All eight design areas and the 32 proposed Platform Automation and DevOps decisions have been approved as architectural direction.

**Approval means** the design direction is accepted and work may proceed to LLD. **Approval does not mean** Azure resources have been deployed, Terraform has been tested or applied, pipelines have been implemented, or availability, RPO, RTO, security, and cost targets have been demonstrated.

Detailed configurations must be validated against the actual tenant, subscriptions, organizational policies, permissions, quotas, service availability, and budget.

## 2. Project context and requirements

ShopEasy is a new e-commerce application deployment on Azure, not a migration.

| Area | Approved direction |
|---|---|
| Application | ShopEasy e-commerce |
| Architecture | Multi-tier, microservices-oriented |
| Frontend | React |
| Backend | API-based services (`.NET 10 LTS` baseline per `REQ-02`; exact framework details and service boundaries to be confirmed in LLD) |
| Containers | Docker |
| OS | Linux |
| Database | Azure SQL |
| Cloud | Azure Global |
| Primary / secondary region | Central India / South India |
| Environments | DEV, UAT, PROD |
| IaC / CI/CD | Terraform / Azure DevOps Pipelines |
| Branching | Git Flow |
| Monitoring | Azure-native monitoring; Prometheus and Grafana for learning/evaluation |

### 2.1 Access model

| Tier | Access direction |
|---|---|
| DEV | Private only |
| UAT | Private only |
| PROD frontend | Public entry point |
| PROD backend | Private |
| PROD database | Private |

### 2.2 Availability, recovery, and scale

| Requirement | Target / direction |
|---|---|
| Availability objective | 99% for the demonstration project |
| RPO | 30 minutes |
| RTO | 2 hours |
| Initial database size | Approximately 1 GB |
| Initial database growth ceiling | Approximately 5 GB |
| Workload | Low initial/demo load (10 avg / 50 peak users; 20 peak RPS per `REQ-04`) |
| Cost | Minimum practical cost; Azure usage is personally funded (USD 30–50 preferred; USD 75 review; USD 130 ceiling per `REQ-26`) |

RPO and RTO are business objectives, not proven service guarantees. The selected database, backup, replication, failover, and recovery design must be tested. The 99% target is not an automatically achieved Azure SLA or a measured end-to-end availability result.

### 2.3 Reliability principles

Avoid placing the entire application on one virtual machine. Separate frontend, backend, and database responsibilities into suitable tiers or services, with controlled communication. Evaluate load balancing, health checks, private connectivity, backup, regional recovery, monitoring, and scaling in light of the requirements and budget.

## 3. Landing Zone design principles

The eight design areas are:

1. Billing and Microsoft Entra tenant
2. Identity and Access Management
3. Resource organization
4. Network topology and connectivity
5. Security
6. Management
7. Governance
8. Platform automation and DevOps

The Landing Zone is the governed platform foundation for ShopEasy, not merely a collection of application resources.

Principles:
- Security and least privilege by design.
- Isolation between environments.
- Repeatable, version-controlled infrastructure.
- Consistent naming, tagging, and policy.
- Operational observability and recoverability.
- Cost-aware service selection and lifecycle management.
- Traceability from requirement through code, approval, deployment, and operations.
- Progressive implementation, starting with foundations and DEV.

## 4. Design Area 1 — Billing and Microsoft Entra tenant

**Objective:** Establish the tenant, subscription, billing, and administrative context for ShopEasy.

**Direction:**
- Review and reuse the existing organizational Microsoft Entra tenant and subscription structure where appropriate.
- Existing management group hierarchy and subscriptions are understood to exist; inspect them before creating or changing platform resources.
- Confirm billing scope, subscription ownership, permissions, quotas, provider registrations, and regional service availability.
- Use Azure Global, Central India primary, and South India secondary/DR.
- Do not create duplicate tenant or subscription structures without a justified requirement.

**LLD checks:** tenant/subscription ownership; billing arrangement; required permissions; provider registrations; service quotas; regional availability; organizational region/SKU restrictions; budget access and notification recipients.

**Outcome:** Assess and reuse existing enterprise foundations where suitable. This HLD does not authorize tenant or subscription restructuring.

## 5. Design Area 2 — Identity and Access Management

**Objective:** Control human and workload access to Azure, application resources, data, and deployment workflows.

**Direction:**
- Use Microsoft Entra ID.
- Apply RBAC and least privilege.
- Separate human administrative access from workload and automation identities.
- Use managed identities where supported for Azure-hosted workloads.
- Use workload identity federation for Azure DevOps-to-Azure authentication where supported.
- Do not hardcode credentials, client secrets, keys, or passwords in source, pipeline YAML, or Terraform.
- Scope service connections and deployment identities to required environments and operations.
- Separate DEV, UAT, PROD, and DR deployment permissions as appropriate.
- Use privileged access controls and approvals for sensitive administrative operations where organizational capabilities support them.

**LLD checks:** role matrix; identity ownership; federated credential configuration; role assignment scopes; emergency access; privileged access; service-to-service access; private endpoint and Terraform backend permissions.

**Outcome:** Identity is a foundational control. Routine application and pipeline identities should not receive broad permanent Owner permissions. *(See [design-areas-1-2-iam-reference.md](./design-areas-1-2-iam-reference.md) for `IAM-01`–`IAM-13`.)*

## 6. Design Area 3 — Resource organization

**Objective:** Make ownership, policy inheritance, access, billing, and environment boundaries clear.

**Direction:**
- Review the existing management group and subscription hierarchy before changing it.
- Reuse existing organization structure where suitable.
- Distinguish shared platform services from application workload resources where the subscription model supports it.
- Maintain clear DEV, UAT, PROD, and DR boundaries.
- Use consistent naming and tagging.

The final subscription placement is subject to confirmation. This HLD does not assume a new subscription is required for every environment.

**Illustrative naming pattern:** `rg-shopeasy-dev-cin-001` (or `rg-shopeasy-<env>-<tier>-<region>-001` where split by tier—to be finalized in LLD against Azure naming restrictions and organizational standards).

Possible components: resource type, workload, environment, optional tier/purpose, region code, and instance number.

**Tag categories:**
- **Mandatory (`REQ-28`):** `Application`, `Environment`, `Owner`, `CostCenter`, `ManagedBy`
- **Recommended / Conditional:** `Criticality`, `DataClassification`, `Project`, `BackupRequired`

**Outcome:** Resource organization must support clear ownership, access, policy scope, and cost attribution without duplicating enterprise structures unnecessarily. *(See [03-management-groups-subscriptions](../03-management-groups-subscriptions/README.md) for `RO-01`–`RO-13`.)*

## 7. Design Area 4 — Network topology and connectivity

**Objective:** Provide secure and predictable connectivity between platform services, application tiers, data services, administrators, and deployment systems.

**Approved direction:**
- New hub-and-spoke topology.
- Central India primary; South India secondary/DR.
- DEV and UAT private access.
- PROD frontend is the public entry point.
- PROD backend and database remain private.

### 7.1 Conceptual topology

```text
                 Users / Internet
                        |
               Approved public ingress
                        |
                PROD frontend tier
                        |
              Private application routing
                        |
        +---------------+----------------+
        |                                |
   Central India                    South India
   Primary region                   DR region
        |                                |
   Regional hub                    DR hub/network
        |                                |
   +----+----------+                     |
   |       |       |                     |
  DEV     UAT     PROD               PROD DR
 spokes  spokes   spoke              resources
                   |
            Private backend
                   |
            Private database
```

This is a logical illustration, not a finalized network diagram.

**LLD requirements:**
- Non-overlapping regional and spoke address spaces.
- Hub/spoke subnet design.
- NSGs, route tables, and any required firewall/egress inspection.
- Hub-to-spoke and regional connectivity.
- Private DNS resolution.
- Public ingress protection and TLS termination.
- Private connectivity to Azure SQL, Key Vault, Storage, and other selected services.
- Administrative and pipeline-agent connectivity.
- Network diagnostics and flow logging.
- DR routing and DNS failover.

Internet users should reach only the approved public frontend entry point. Backend APIs should not be directly exposed unless separately reviewed. Database connectivity remains private. Permit only required tier-to-tier traffic. A private endpoint alone does not guarantee DNS or network connectivity.

**Outcome:** Hub-and-spoke is approved; address spaces, routing, DNS, firewall, and failover details are for LLD. *(See [04-hub-spoke-networking](../04-hub-spoke-networking/README.md) for `NET-01`–`NET-18`.)*

## 8. Design Area 5 — Security

**Objective:** Protect identities, infrastructure, application code, images, data, and delivery workflows through layered controls.

| Area | Direction |
|---|---|
| Identity | Entra ID, least privilege, scoped RBAC |
| Workload authentication | Managed identities where supported |
| Pipeline authentication | Workload identity federation where supported |
| Secrets | Azure Key Vault and approved secret-management patterns |
| Network | Segmentation and private connectivity |
| Data | Encryption in transit and at rest; service-specific controls |
| Infrastructure | Terraform validation and IaC scanning |
| Source code | Secret detection and code security checks |
| Dependencies | Vulnerability and software composition analysis |
| Containers | Image scanning and controlled registry |
| Governance | Azure Policy and approved exceptions |
| Operations | Logging, alerting, investigation, and remediation |

Security checks will be integrated into CI/CD.

**Candidate tools:** Gitleaks or equivalent; Checkov or equivalent IaC scanner; TFLint; Trivy or equivalent container/dependency scanner; SonarQube or suitable code-analysis alternative; Azure Policy; Microsoft Defender for Cloud capabilities where appropriate.

The final toolchain must be selected after evaluating overlapping capabilities, licensing, cost, maintenance, and pipeline compatibility. The project need not deploy every candidate tool.

Define severity thresholds, exceptions, owners, expiry, and remediation expectations in LLD. Use defense in depth: pipeline checks do not replace Azure Policy or runtime security controls.

**Outcome:** Security is integrated into delivery. Tool selection and enforcement thresholds remain implementation decisions. *(See [05-identity-security-governance](../05-identity-security-governance/README.md) for `SEC-01`–`SEC-20`.)*

## 9. Design Area 6 — Management

**Objective:** Provide operational visibility into platform health, application performance, security events, resource changes, and reliability.

**Direction:** Azure-native monitoring is the primary foundation. Prometheus and Grafana will be explored for learning and appropriate use, without committing to unnecessary always-on infrastructure.

**Candidate services:** Azure Monitor, Log Analytics, Application Insights, Azure Monitor alerts, Network Watcher/diagnostics, and relevant Defender for Cloud capabilities.

**Monitoring categories:**
- Infrastructure health and capacity.
- Network connectivity, DNS, and endpoint failures.
- Application request rate, latency, and failures.
- Database availability, performance, storage, and connections.
- Security events and policy findings.
- Pipeline and deployment outcomes.
- Budget consumption and unexpected resource growth.

**LLD requirements:** alert severity and routing; support ownership; log retention; diagnostic settings; health checks; incident response; backup/restore monitoring; access reviews.

Monitoring ingestion, retention, metrics, and third-party services can create recurring costs. Start with essential telemetry and expand when justified.

**Outcome:** Azure-native monitoring is the baseline; Prometheus and Grafana are learning/evaluation items. *(See [06-monitoring-observability](../06-monitoring-observability/README.md) for `MGT-01`–`MGT-22`.)*

## 10. Design Area 7 — Governance

**Objective:** Ensure resources are deployed and operated consistently with organizational security, naming, tagging, location, and cost requirements.

**Direction:**
- Inspect existing management groups, subscriptions, and policy assignments.
- Reuse suitable governance controls.
- Apply policy at appropriate scopes.
- Standardize naming and tagging.
- Restrict regions and resource types where required.
- Apply resource locks selectively to critical resources.
- Manage exemptions with owner, rationale, and expiry where supported.
- Configure budgets and notifications.

Azure Policy effects such as `Audit`, `Deny`, `Modify`, and `DeployIfNotExists` have different behavior. Select and test effects intentionally before broad assignment. `Audit` reports noncompliance; `Deny` can block a deployment. `Modify` and `DeployIfNotExists` have specific prerequisites.

Resource locks are safeguards, not a replacement for RBAC, backup, or change control. `CanNotDelete` prevents deletion while permitting otherwise-authorized updates; `ReadOnly` blocks updates and deletion. Understand inheritance and recovery implications before applying locks.

**Cost governance:** estimate before deployment; use minimal practical SKUs; schedule eligible nonproduction compute; clean up approved temporary resources; monitor storage, network, logging, database, registry, public IP, and compute costs.

**Outcome:** Governance is policy-driven and aligned with the existing enterprise hierarchy. Assignments, exemptions, locks, and budgets require validation before deployment. *(See [07-governance](../07-governance/README.md) for `GOV-01`–`GOV-26` and `POL-01`–`POL-20`.)*

## 11. Design Area 8 — Platform Automation and DevOps

**Objective:** Create repeatable, secure, version-controlled provisioning and application delivery.

### 11.1 Approved direction

| Component | Direction |
|---|---|
| IaC | Terraform |
| Source control | Git Flow |
| CI/CD | Azure DevOps Pipelines |
| Remote state | Azure Storage backend |
| Azure authentication | Workload identity federation where supported |
| Environment configuration | Separate DEV, UAT, PROD, DR roots as appropriate |
| Modules | Reusable Terraform modules |
| Production deployment | Controlled approval |
| Security | Integrated CI/CD checks |
| Drift | Scheduled detection and review |
| Recovery | Documented state, infrastructure, and application procedures |

### 11.2 Terraform architecture

Use HCL to describe desired infrastructure. Core concepts include providers, resources, data sources, variables, locals, outputs, modules, state, backends, dependency graph, plan, and apply.

AzureRM is the primary provider for Azure Resource Manager resources. Add other providers such as AzureAD or AzAPI only where a justified requirement exists. Control Terraform/provider versions and commit the dependency lock file (`.terraform.lock.hcl`) for applicable root configurations.

Reusable module candidates include naming/tagging, resource groups, networking, private endpoints/DNS, Key Vault, managed identity integrations, storage, Azure SQL, registry, hosting, monitoring, and policy. Evaluate Azure Verified Modules where suitable.

### 11.3 Terraform state and backend

Terraform state maps configuration to managed infrastructure and may contain sensitive values.

- Use Azure Storage as the remote backend.
- Use Microsoft Entra authentication where supported and configured.
- Grant scoped storage data-plane access.
- Protect storage networking and anonymous access.
- Enable suitable recovery protections such as blob versioning and soft delete where supported and cost-appropriate.
- Use backend-supported state locking.
- Never commit state, saved plan files, or secrets to Git.
- Separate state boundaries to reduce blast radius.
- Restrict access to state and saved plans.

The exact number of state files will be finalized in LLD. Too few can create a large blast radius; too many can increase dependency and operational complexity.

### 11.4 Bootstrap

The backend must exist before a normal Terraform root configuration can use it. A dedicated bootstrap process will create the initial backend using an approved temporary method. Document state migration and recovery. The ordinary workload pipeline must not be able to destroy the backend it depends on.

### 11.5 Environment separation

Use reusable modules with separate environment root configurations, appropriately separated state, and scoped deployment identities.

```text
terraform/
├── bootstrap/
├── modules/
│   ├── networking/
│   ├── private-endpoint/
│   ├── key-vault/
│   ├── azure-sql/
│   └── monitoring/
└── environments/
    ├── dev/
    ├── uat/
    ├── prod/
    └── prod-dr/
```

Further separation by platform, networking, application, or data lifecycle (such as `platform/governance/` and `platform/networking/`) may be used where justified.

### 11.6 Git and branching

Git Flow is the initial approved strategy. Use protected branches, pull requests, reviewers, and status checks.

- `feature/*`: development and validation.
- `develop`: integration and DEV workflow.
- `release/*`: release stabilization and UAT workflow.
- `main`: approved production release workflow.
- `hotfix/*`: urgent controlled fixes.

Branch names alone do not secure deployment. Pipeline permissions, protected environments, service connection authorization, and approval checks are also required.

### 11.7 Infrastructure pipeline

Conceptual flow:
1. Checkout source.
2. Terraform format and validate.
3. Lint and scan IaC.
4. Generate environment-specific plan.
5. Publish the plan securely for review.
6. Require protected-environment approval and review risky changes.
7. Apply the reviewed saved plan.
8. Validate resources.
9. Publish deployment results.

A saved plan must be protected, associated with the correct source/configuration and state, and regenerated if stale. Plan files can contain sensitive data.

### 11.8 Application pipeline

Conceptual flow:
1. Checkout source.
2. Build and test frontend/backend.
3. Scan source and dependencies.
4. Build Docker images.
5. Scan images and generate relevant metadata/SBOM where selected.
6. Push approved images to Azure Container Registry.
7. Deploy and validate DEV.
8. Promote the same immutable image digest to UAT.
9. Obtain production approval.
10. Deploy and validate PROD.

Environment-specific configuration and secrets are supplied separately from the immutable application artifact.

### 11.9 Agents and private connectivity

Microsoft-hosted agents may be appropriate for validation, build, and jobs without private network access. Network-connected/self-hosted agents may be needed for Terraform backend or private resource operations.

Validate private DNS, routing, storage backend reachability, management-plane versus data-plane access, agent patching, security, concurrency, and cost. A Microsoft-hosted agent does not automatically reach a private endpoint; RBAC alone does not solve DNS or network reachability.

### 11.10 Service connections and security gates

Use workload identity federation where supported. Separate deployment identities by environment and purpose. Authorize service connections only to pipelines that require them. Separate infrastructure and application permissions where practical.

Production changes require appropriate review and approval. Destructive or replacement operations require explicit scrutiny. Configure checks on protected Azure DevOps resources/environments where possible, rather than relying only on editable YAML.

### 11.11 Drift detection

A scheduled `terraform plan -detailed-exitcode` can help detect differences:
- `0`: successful plan with no changes.
- `1`: error.
- `2`: successful plan with proposed changes.

Exit code 2 means changes exist; it does not prove unauthorized drift. Review findings. The initial approach is detect, report, and investigate—not automatic production remediation.

### 11.12 Rollback and recovery

Application rollback and infrastructure recovery are different:
- Application rollback may redeploy a previously approved immutable image, subject to database/API compatibility.
- Infrastructure recovery requires inspection of the failed operation, actual resources, state, and a new plan.
- Terraform has no universal safe rollback for every infrastructure change.
- Restoring state does not restore Azure resources or data.
- Database recovery uses service-supported backup and restore.
- State recovery must be controlled and documented.

**Outcome:** Terraform and Azure DevOps are the approved automation foundation. Module interfaces, state boundaries, YAML, agent topology, tool selection, and permissions will be finalized in LLD. *(See [08-platform-automation-devops](../08-platform-automation-devops/README.md) for expanded notes.)*

## 12. Availability, backup, and disaster recovery

**Regional direction:** Central India primary; South India secondary/DR.  
**Objectives:** RPO 30 minutes; RTO 2 hours.

The detailed design must specify:
- Primary and secondary service placement.
- Database replication and backup approach.
- Backup redundancy and retention.
- Application images and configuration availability in DR.
- Network, DNS, and traffic failover.
- Key Vault, secrets, certificates, and identity dependencies.
- Recovery ownership, runbooks, and test schedule.
- How RPO and RTO are measured.

Azure SQL is the selected database direction, with private endpoint connectivity. Initial data size is approximately 1 GB, with an initial ceiling of approximately 5 GB. Service tier, backup redundancy, geo-replication/failover, and cost must be evaluated against recovery objectives.

A previously discussed low-cost redundancy preference must not be treated as a finalized Azure SQL DR design. LRS, where applicable, is a storage redundancy option and does not by itself provide regional database disaster recovery.

Availability design will evaluate supported zones, service redundancy, load balancing, health probes, autoscaling, database high availability, regional recovery, and degraded-mode behavior. The lowest-cost option is not acceptable if it cannot meet the required recovery objectives.

## 13. Hosting platform decision

AKS, Azure Container Apps, and Azure App Service remain candidates for comparison and learning. The final ShopEasy hosting platform has **not** been selected in this HLD.

Compare:
- Low-utilization monthly cost.
- Operational complexity.
- Scaling model.
- Private networking.
- Ingress and TLS.
- Deployment and rollback.
- Monitoring and learning value.
- Production suitability.

Any proof of concept must have a cost estimate, defined scope, and cleanup plan.

## 14. Cost management

The user is funding Azure consumption personally. Cost control is a core design constraint.

- Start with the smallest practical SKUs.
- Avoid unnecessary always-on compute.
- Schedule DEV/UAT where suitable.
- Create temporary learning environments only when needed.
- Remove temporary resources only through an approved cleanup process.
- Estimate before increasing capacity or adding services.
- Configure budgets and notifications.
- Include storage, networking, logs, databases, registries, public IPs, and compute in reviews.
- Do not destroy production resources for cost savings.

## 15. Implementation sequence

| Phase | Work |
|---|---|
| 0 | Inspect tenant, subscriptions, policies, permissions, quotas, and costs |
| 1 | Establish Terraform bootstrap and remote state |
| 2 | Confirm governance, naming, tagging, and policy baseline |
| 3 | Design/deploy shared regional network foundations |
| 4 | Deploy environment spokes, segmentation, routing, and private DNS |
| 5 | Deploy shared security, identity, registry, and monitoring foundations |
| 6 | Deploy data services and private connectivity |
| 7 | Select and deploy application hosting |
| 8 | Build and deploy ShopEasy containers |
| 9 | Validate security, connectivity, performance, and operations |
| 10 | Test backup restoration and regional recovery |

Begin with DEV, validate, then progress through UAT and controlled PROD deployment. Actual dependencies and parallel work will be confirmed in LLD.

## 16. Proposed repository structure

```text
ShopEasy-Azure-DevOps/
├── README.md
├── .gitignore
├── docs/
│   ├── 01-requirements/
│   ├── 02-high-level-design/
│   │   └── 02-azure-landing-zone/
│   │       └── README.md
│   ├── 03-low-level-design/
│   ├── architecture-decisions/
│   ├── daily-learning/
│   └── meeting-notes/
├── terraform/
│   ├── bootstrap/
│   ├── platform/
│   │   ├── governance/
│   │   └── networking/
│   ├── modules/
│   └── environments/
│       ├── dev/
│       ├── uat/
│       ├── prod/
│       └── prod-dr/
├── application/
│   ├── frontend/
│   ├── backend/
│   └── tests/
├── pipelines/
│   ├── infrastructure/
│   ├── application/
│   └── templates/
├── scripts/
│   ├── powershell/
│   ├── bash/
│   └── automation/
├── security/
│   └── azure-policy/
├── monitoring/
│   ├── azure-monitor/
│   ├── prometheus/
│   └── grafana/
├── testing/
│   ├── infrastructure/
│   ├── performance/
│   └── security/
└── runbooks/
    ├── deployment/
    ├── rollback/
    ├── terraform-state-recovery/
    ├── incident-management/
    └── disaster-recovery/
```

Directories and files will be created progressively. Terraform state, saved plans, local credentials, private keys, and secret variable files must not be committed. `.gitignore` is not a substitute for secret scanning. Commit the Terraform dependency lock file for applicable root configurations.

## 17. Platform Automation decision register

| ID | Decision |
|---|---|
| AUT-01 | Adopt Infrastructure as Code as the primary provisioning approach. |
| AUT-02 | Use Terraform as the primary infrastructure automation tool. |
| AUT-03 | Implement reusable Terraform modules. |
| AUT-04 | Evaluate Azure Verified Modules where appropriate. |
| AUT-05 | Control Terraform and provider versions. |
| AUT-06 | Use Azure Storage for remote Terraform state. |
| AUT-07 | Implement backend encryption and scoped access. |
| AUT-08 | Enable appropriate state recovery protections. |
| AUT-09 | Use backend-supported state locking. |
| AUT-10 | Separate DEV, UAT, and PROD Terraform configurations. |
| AUT-11 | Maintain separate state boundaries to reduce blast radius. |
| AUT-12 | Maintain a dedicated bootstrap process. |
| AUT-13 | Reuse existing Azure infrastructure where appropriate. |
| AUT-14 | Use Git Flow as the initial branching strategy. |
| AUT-15 | Implement pull requests and protected branches. |
| AUT-16 | Use Azure DevOps Pipelines for CI/CD. |
| AUT-17 | Separate infrastructure and application pipelines. |
| AUT-18 | Implement reusable pipeline templates. |
| AUT-19 | Use workload identity federation for Azure service connections where supported. |
| AUT-20 | Separate environment deployment identities. |
| AUT-21 | Use network-connected agents for private resource operations. |
| AUT-22 | Integrate automated Terraform validation and linting. |
| AUT-23 | Implement DevSecOps security scanning. |
| AUT-24 | Separate Terraform plan and apply stages. |
| AUT-25 | Require production approval and destructive-change review. |
| AUT-26 | Promote immutable application artifacts across environments. |
| AUT-27 | Implement post-deployment validation. |
| AUT-28 | Implement scheduled infrastructure drift detection. |
| AUT-29 | Maintain infrastructure and application recovery runbooks. |
| AUT-30 | Automate approved nonproduction cleanup and cost controls. |
| AUT-31 | Protect secrets, state files, and execution plans. |
| AUT-32 | Maintain traceability between work items, code, and deployments. |

## 18. Open items for LLD and implementation

These items are not rejected decisions; they require detailed design, evidence, or testing.

**Tenant and governance**
- Confirm management group and subscription layout.
- Inspect policy assignments and exemptions.
- Confirm region restrictions, quotas, provider registrations, billing scope, and budget recipients.

**Identity and security**
- Complete role and identity matrix.
- Confirm federated credential and service connection scopes.
- Define privileged/emergency access.
- Select security tools and severity gates.
- Define secret rotation and certificate lifecycle.

**Networking**
- Approve CIDR ranges and subnet sizing.
- Define hub services, routing, DNS, and egress inspection.
- Define private endpoint and private DNS patterns.
- Confirm pipeline-agent connectivity.
- Define regional DR network and traffic failover.

**Application platform**
- Confirm backend framework and service boundaries.
- Compare AKS, Azure Container Apps, and App Service.
- Confirm ingress, TLS, autoscaling, and private access.
- Define image lifecycle and registry access.

**Data and recovery**
- Select Azure SQL tier and capacity.
- Select backup retention and redundancy.
- Confirm regional replication/failover.
- Demonstrate RPO 30 minutes and RTO 2 hours.
- Define restore and application compatibility procedures.

**Terraform and CI/CD**
- Confirm root-module and state boundaries.
- Design bootstrap.
- Select hosted/network-connected agent model.
- Define YAML templates and artifact retention.
- Define saved-plan handling and destructive-change policy.
- Test state recovery and drift detection.

**Cost and operations**
- Prepare service-by-service estimate.
- Configure budgets and alerts.
- Define DEV/UAT schedules and cleanup safeguards.
- Define monitoring retention and alert ownership.
- Create deployment, incident, rollback, and DR runbooks.

## 19. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Cost exceeds budget | Estimate before deployment, use small SKUs, schedule nonproduction, monitor budgets |
| Existing policy blocks deployment | Inspect policy and permissions before implementation; use approved exceptions only |
| Terraform state loss/exposure | Remote backend, scoped access, recovery protections, no state in Git |
| Concurrent Terraform operations | Backend state locking and pipeline concurrency controls |
| Private endpoint deployment failure | Validate DNS, routing, agent connectivity, and permissions |
| Destructive production change | Saved-plan review, protected approvals, explicit destructive-change checks |
| RPO/RTO not achieved | Select suitable service capabilities and conduct recovery exercises |
| Hosting platform chosen too early | Compare cost, operational burden, network needs, and learning goals |
| Monitoring cost grows | Start with essential telemetry; tune retention and ingestion |
| Uncontrolled manual changes | Drift detection, change process, and code-based reconciliation |

## 20. HLD-02 acceptance criteria

HLD-02 is complete as an architectural discussion and documentation baseline when:
- All eight Landing Zone areas are represented.
- Project context and regional direction are recorded.
- Environment access principles are documented.
- Networking, security, governance, management, and automation directions are captured.
- Terraform and Azure DevOps are identified as primary IaC and CI/CD tools.
- Recovery objectives and cost constraints are recorded.
- The 32 Platform Automation decisions are listed.
- Outstanding LLD and implementation items are explicit.
- The document does not claim unimplemented controls have been tested.

**Status:** Architectural discussion closed; consolidated baseline approved for progression to LLD. Technical validation remains outstanding.

## 21. Suggested next steps

1. Review this document for any mismatch with the approved requirements.
2. Save it in the repository at `docs/02-high-level-design/02-azure-landing-zone/README.md`. *(Done)*
3. Create individual ADRs for decisions needing detailed alternatives, rationale, and consequences.
4. Proceed to detailed management group, subscription, and environment organization design.
5. Maintain a daily learning note for each implementation session.
6. Do not deploy billable production resources until detailed design, cost estimate, access model, and approvals are reviewed.

## 22. Reference documentation

- [Azure landing zones — Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/)
- [Azure landing zone design areas](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-areas)
- [Platform automation and DevOps design area](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/platform-automation-devops)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [Terraform AzureRM backend](https://developer.hashicorp.com/terraform/language/backend/azurerm)
- [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/)
- [Azure DevOps documentation](https://learn.microsoft.com/en-us/azure/devops/)
- [Azure Pipelines documentation](https://learn.microsoft.com/en-us/azure/devops/pipelines/)
- [Azure Policy documentation](https://learn.microsoft.com/en-us/azure/governance/policy/overview)

---

**End of HLD-02 — Azure Landing Zone Architecture**

*Document owner: ShopEasy project team*  
*Status: Approved architectural baseline; implementation details subject to LLD and technical validation.*
