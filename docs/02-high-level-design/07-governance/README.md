# ShopEasy — HLD-02 (Design Area 7): Governance

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Approved architectural baseline (HLD-02, 17 December 2026); policy/lock validation pending LLD  
**Objective:** Establish a standardized, secure, compliant, and cost-controlled Azure environment.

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
| 1 | What is cloud governance? |
| 2 | Governance vs. security vs. management |
| 3 | Azure governance disciplines |
| 4 | Azure Policy |
| 5 | Azure Policy vs. Azure RBAC |
| 6 | Policy definitions |
| 7 | Policy effects |
| 8 | Policy initiatives |
| 9 | Policy assignments and inheritance |
| 10 | Policy exemptions and exclusions |
| 11 | Policy compliance and remediation |
| 12 | Azure resource locks |
| 13 | Azure naming conventions |
| 14 | Resource tagging strategy |
| 15 | Cost governance |
| 16 | Regulatory compliance |
| 17 | Policy as Code |
| 18 | Enterprise policy migration |
| 19 | ShopEasy governance architecture |
| 20 | Architectural decisions |

---

## 2. What is Cloud Governance?

Cloud governance is a collection of rules, standards, processes, and controls that ensure cloud resources are deployed and operated according to organizational requirements.

### Real-Life Example — Residential Society (500 Apartments)

| Society Rule | Azure Governance Equivalent |
|---|---|
| Only approved building designs are permitted | Allowed resource types |
| Buildings cannot exceed approved heights | Allowed resource SKUs |
| Every apartment must have a number | Naming conventions |
| Every apartment must have an identified owner | Mandatory resource tags |
| Monthly maintenance expenses must be controlled | Azure budgets |
| Unauthorized construction is prohibited | Azure Policy `Deny` effect |
| Buildings must undergo safety inspections | Compliance assessments |
| Common infrastructure cannot be removed casually | Resource locks |

**ShopEasy Example:** If 5 DevOps engineers have valid deployment permissions, one might deploy to `East US`, another might deploy an expensive VM, another a public storage account, and another might omit tags. Governance prevents these inconsistencies.

---

## 3. Governance vs. Security vs. Management

- **Security:** Protect the environment (encryption, RBAC, private connectivity).
- **Management:** Monitor and operate the environment (availability, performance, errors).
- **Governance:** Enforce organizational standards (ensure every resource follows approved security and configuration rules).

---

## 4. Five Disciplines of Cloud Governance (CAF)

| Discipline | ShopEasy Implementation |
|---|---|
| **Cost Management** | Budgets, approved SKUs, and cost tracking |
| **Security Baseline** | Mandatory security configurations |
| **Resource Consistency** | Standard naming, tagging, and regions |
| **Identity Baseline** | RBAC and least-privilege standards |
| **Deployment Acceleration** | Reusable Terraform modules and CI/CD pipelines |

---

## 5. Azure Policy

**Azure Policy** evaluates resources against organizational rules and enforces supported configuration requirements (approved regions, mandatory tags, no public storage, approved VM SKUs, diagnostic settings).

```mermaid
flowchart LR
    TF["Terraform Deployment<br/>(location = 'eastus')"] --> ARM["Azure Resource Manager<br/>(AuthZ + Policy Evaluation)"]
    ARM --> Pol{"Azure Policy:<br/>Region Permitted?"}
    Pol -->|"Central India / South India"| Allow["Allowed"]
    Pol -->|"East US"| Deny["Deployment Denied"]
```

---

## 6. Azure Policy vs. Azure RBAC

| Azure RBAC | Azure Policy |
|---|---|
| Controls **who** can perform an operation | Controls **which** resource configurations are permitted |
| Authorization mechanism | Governance mechanism |
| Uses role definitions and assignments | Uses policy definitions and assignments |
| Example: `Contributor` role | Example: Allowed locations policy |

> **Real-Life Analogy:** **Driving license** = Azure RBAC (permission to drive). **Traffic rules & speed limits** = Azure Policy. Even a subscription `Owner` cannot bypass an applicable `Deny` policy.

---

## 7. Policy Definitions & Effects

- **Built-in vs. Custom:** Prefer Microsoft built-in policies whenever they satisfy requirements; create custom JSON policies where needed.
- **Policy Effects:**
  - `Audit`: Reports noncompliant resources without blocking.
  - `Deny`: Blocks noncompliant creation/updates (does not delete existing resources).
  - `Append`: Adds specified fields to requests.
  - `Modify`: Adds, changes, or removes supported properties (e.g., tag inheritance; requires managed identity + remediation for existing resources).
  - `AuditIfNotExists` / `DeployIfNotExists (DINE)`: Evaluates/deploys related configurations (e.g., Key Vault diagnostic settings).
  - `Disabled` / `DenyAction`: Disables rule or blocks supported actions (e.g., deletion).

---

## 8. Policy Initiatives, Inheritance, Exemptions & Remediation

- **Initiatives (Policy Set Definitions):** Group related policies (e.g., *ShopEasy Security Baseline*, *ShopEasy Resource Consistency*, *ShopEasy Monitoring Baseline*).
- **Inheritance:** Policies assigned at higher scopes (Management Group → Subscription → Resource Group) inherit downward; child scopes cannot override restrictive parent policies.
- **Exclusions (`notScopes`) vs. Exemptions (`Waiver` / `Mitigated`):** Use documented, time-bound exemptions recording **owner, rationale, and expiry date** for approved business exceptions—never create permanent exceptions just to make Terraform pass.
- **Remediation Tasks:** Correct existing noncompliant resources for `Modify` and `DeployIfNotExists` policies. *(Avoid Terraform vs. Azure Policy drift by clearly defining which tool owns tags/properties.)*

### Phased Enterprise Policy Rollout Strategy

```mermaid
flowchart LR
    P1["1. Discover"] --> P2["2. Audit"]
    P2 --> P3["3. Assess Impact"]
    P3 --> P4["4. Remediate"]
    P4 --> P5["5. Pilot (DEV)"]
    P5 --> P6["6. Expand (UAT/PROD)"]
    P6 --> P7["7. Continuous Governance"]
```

---

## 9. Azure Resource Locks vs. Terraform `prevent_destroy`

| Lock Type | Read | Modify | Delete |
|---|---|---|---|
| `CanNotDelete` | Allowed* | Allowed* | Blocked |
| `ReadOnly` | Allowed* | Blocked | Blocked |

*(Locks are safeguards—not a replacement for RBAC, backup, or change control. They protect management-plane operations, not data-plane operations. `ReadOnly` can interfere with services using management-plane POST requests; always verify inheritance and recovery implications before applying locks.)*

- **Proposed ShopEasy Lock Strategy:** `CanNotDelete` on Production SQL, Storage, Key Vault, Log Analytics, Terraform state storage, and selective shared hub networking; `DEV` and `UAT` generally unlocked for controlled learning/cleanup.

---

## 10. Azure Naming Conventions & Tagging Strategy

- **Naming Pattern:** `<abbreviation>-shopeasy-<env>-<region>-<instance>` (e.g., `rg-shopeasy-dev-cin-001`, `vnet-shopeasy-prod-cin-001`, `stshopeasyprodcin001` without hyphens for Storage/ACR; optional `<tier>` segment where split by lifecycle, finalized in LLD).
- **Mandatory Tags (`REQ-28`):** `Application`, `Environment`, `Owner`, `CostCenter`, `ManagedBy`
- **Recommended / Conditional Tags (HLD-02 Section 6):** `Criticality`, `DataClassification`, `Project`, `BackupRequired`, `ExpiryDate` (for temporary labs).
- **Tag Inheritance:** Azure resources do **not** automatically inherit tags from resource groups; use Terraform `locals.common_tags` or Azure Policy `Modify`.

---

## 11. Cost Governance, Resource Graph & Compliance

- **Budget Boundaries:** \$30–\$50 preferred, \$75 review, \$130 max. **Azure budgets are not spending caps**—they send notifications (50%, 80%, 100%) and do not automatically stop resources.
- **Azure Resource Graph:** Query resource inventory and missing tags across subscriptions at scale using KQL.
- **Regulatory Compliance:** Reference **Microsoft Cloud Security Benchmark**; formal certification (ISO 27001, PCI DSS, SOC 2) is out of scope for ShopEasy v1.0.

---

## 12. Policy as Code & Policy Migration

Manage Azure Policy JSON, initiatives, assignments, and locks in Git via Terraform (`azurerm_policy_definition`, `azurerm_policy_set_definition`, `azurerm_*_policy_assignment`, `azurerm_management_lock`) and Azure DevOps Pipelines (`DEV` → `UAT` → `PROD` approval).

---

## 13. Proposed ShopEasy Governance Policy Baseline (`POL-01`–`POL-20`)

| ID | Policy Requirement | Proposed Effect |
|---|---|---|
| `POL-01` | Restrict resource deployment to approved regions | `Deny` |
| `POL-02` | Restrict resource group locations | `Deny` |
| `POL-03` | Require `Application` tag | `Deny` |
| `POL-04` | Require `Environment` tag | `Deny` |
| `POL-05` | Require `Owner` tag | `Deny` |
| `POL-06` | Inherit approved `CostCenter` tag | `Modify` |
| `POL-07` | Require `ManagedBy` tag | `Audit`, then `Deny` |
| `POL-08` | Restrict unapproved VM SKUs | `Deny` |
| `POL-09` | Restrict public SQL access | `Audit`, then `Deny` |
| `POL-10` | Restrict public storage access | `Audit`, then `Deny` |
| `POL-11` | Require secure storage transport | `Deny` |
| `POL-12` | Enforce supported minimum TLS settings | `Audit`, then `Deny` |
| `POL-13` | Restrict unapproved public IP creation | `Audit`, then `Deny` |
| `POL-14` | Require Key Vault purge protection in `PROD` | `Audit`, then `Deny` |
| `POL-15` | Configure Key Vault diagnostic settings | `DeployIfNotExists` |
| `POL-16` | Configure supported SQL diagnostic settings | `DeployIfNotExists` |
| `POL-17` | Configure supported storage diagnostic settings | `DeployIfNotExists` |
| `POL-18` | Configure subscription activity logging | `DeployIfNotExists` |
| `POL-19` | Audit required private connectivity | `AuditIfNotExists` |
| `POL-20` | Audit resource naming standards | `Audit`, then `Deny` |

---

## 14. Proposed Architectural Decisions (`GOV-01`–`GOV-26`)

| Decision ID | Architectural Decision |
|---|---|
| `GOV-01` | Adopt centralized Azure governance |
| `GOV-02` | Assess existing management groups and inherited policies |
| `GOV-03` | Prefer Microsoft built-in policies where suitable |
| `GOV-04` | Create custom policies for organization-specific requirements |
| `GOV-05` | Organize related policies into initiatives |
| `GOV-06` | Assign policies at appropriate governance scopes |
| `GOV-07` | Use phased Audit-to-Deny enforcement |
| `GOV-08` | Restrict deployment to approved Azure regions |
| `GOV-09` | Restrict unapproved and unnecessarily expensive SKUs |
| `GOV-10` | Implement standardized resource naming conventions |
| `GOV-11` | Enforce mandatory resource tagging |
| `GOV-12` | Implement appropriate tag inheritance |
| `GOV-13` | Enforce approved security configurations |
| `GOV-14` | Automate required monitoring configurations |
| `GOV-15` | Maintain policy compliance reporting |
| `GOV-16` | Implement controlled remediation tasks |
| `GOV-17` | Maintain documented, approved policy exemptions |
| `GOV-18` | Protect critical resources using appropriate resource locks |
| `GOV-19` | Evaluate Terraform destruction protection |
| `GOV-20` | Implement Azure budgets and cost governance |
| `GOV-21` | Use Azure Resource Graph for governance assessments |
| `GOV-22` | Adopt Policy as Code using Terraform and Git |
| `GOV-23` | Integrate governance validation into Azure DevOps Pipelines |
| `GOV-24` | Use Microsoft Cloud Security Benchmark as a reference |
| `GOV-25` | Prevent conflicting ownership between Terraform and Azure Policy |
| `GOV-26` | Apply appropriate governance controls to production DR |

---

## 15. Practical Implementation Learning Tracker (0/24 Completed)

- [ ] Explore Azure Policy in Azure Portal
- [ ] Understand built-in policy definitions
- [ ] Write custom policy JSON from scratch
- [ ] Understand policy aliases and modes
- [ ] Implement `Audit` policies
- [ ] Implement `Deny` policies
- [ ] Implement `Modify` policies
- [ ] Implement `AuditIfNotExists`
- [ ] Implement `DeployIfNotExists`
- [ ] Create policy initiatives
- [ ] Configure policy assignments and parameters
- [ ] Understand management group inheritance
- [ ] Create policy exemptions
- [ ] Perform remediation tasks
- [ ] Configure resource locks
- [ ] Implement Terraform `prevent_destroy`
- [ ] Create reusable naming logic
- [ ] Implement mandatory tagging
- [ ] Configure Azure budgets
- [ ] Query Azure Resource Graph
- [ ] Implement Policy as Code with Terraform
- [ ] Create governance validation pipelines
- [ ] Test Terraform and Azure Policy drift
- [ ] Generate compliance reports

---

## 16. Official Microsoft Learning References

- [Azure governance design area](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/governance)
- [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
- [Azure Policy effects](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-basics)
- [Policy definition structure](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/definition-structure-basics)
- [Azure Policy exemptions](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure)
- [Remediate noncompliant resources](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/remediate-resources)
- [Azure resource locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Azure resource naming recommendations](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)
- [Azure tagging strategy](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)
- [Azure Resource Graph overview](https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview)
- [Create and manage Azure budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
