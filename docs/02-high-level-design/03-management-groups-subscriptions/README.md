# ShopEasy — HLD-02 (Design Area 3): Management Group and Subscription Organization

**Date:** 14 December 2026 (Aligned with HLD-02 Baseline, 17 December 2026)  
**Version:** 1.1  
**Status:** Approved architectural baseline (part of HLD-02); LLD and tenant inspection pending  
**Baseline:** Approved ShopEasy Requirements v1.0 (`REQ-01`–`REQ-30`), HLD-01 (WAF), and [HLD-02 (Azure Landing Zone Architecture)](../02-azure-landing-zone/README.md)

---

## 1. Objective

Design a scalable, secure, and manageable Azure resource organization structure for **ShopEasy**.

Our approved requirements state that management groups and subscriptions already exist. Our responsibility is to **understand, assess, and utilize** that foundation rather than unnecessarily recreate it.

---

## 2. Learning Roadmap

| Step | Topic |
|---|---|
| 1 | Azure resource organization hierarchy |
| 2 | Management groups and their purpose |
| 3 | Enterprise management group architecture |
| 4 | Azure subscriptions and subscription boundaries |
| 5 | Platform and application subscriptions |
| 6 | Single vs. multiple subscription strategies |
| 7 | Resource group organization |
| 8 | Azure Policy inheritance |
| 9 | Subscription vending |
| 10 | ShopEasy resource organization design |
| 11 | Architectural decisions |

---

## 3. Understanding Azure Resource Organization

As an organization grows to operate multiple applications (e.g., ShopEasy, HR, Finance, Inventory, Customer Support), deploying thousands of resources without structure makes security, permissions, policies, and cost tracking unmanageable.

| Organizational Structure | Azure Equivalent |
|---|---|
| Entire organization | Microsoft Entra tenant |
| Corporate headquarters | Tenant root management group |
| Business divisions | Management groups |
| Departmental projects & budgets | Subscriptions |
| Individual project teams | Resource groups |
| Computers, equipment & tools | Azure resources |

---

## 4. What is an Azure Management Group?

An **Azure management group** is a governance container used to organize subscriptions and apply common policies and access controls across them.

**Real-Life Example:**  
Suppose your organization has 100 Azure subscriptions, and your security team introduces three requirements:
- Azure resources must be deployed only in approved regions.
- Resources must follow mandatory tagging standards.
- Public access to storage accounts must be restricted.

Instead of manually configuring these policies in all 100 subscriptions, you can assign appropriate Azure policies at a management group scope. Subscriptions underneath that management group inherit the applicable policies.

| Characteristic | Description |
|---|---|
| **Purpose** | Centralized governance |
| **Cost** | No additional charge for management groups themselves |
| **Hierarchy** | Supports nested management groups |
| **Policy inheritance** | Applicable policies flow down the hierarchy |
| **RBAC inheritance** | Role assignments can inherit downward |
| **Regional dependency** | Management groups are not regional resources |
| **Resource deployment** | Workloads are deployed into subscriptions, not directly into management groups |

> **Note:** Management groups are primarily **governance boundaries**, not network isolation boundaries.

---

## 5. Enterprise Azure Landing Zone Management Group Architecture

Microsoft provides a reference management group hierarchy as part of its Azure Landing Zone guidance:

```mermaid
flowchart TD
    Root["Tenant Root Group"] --> Org["Organization Root"]
    Org --> Platform["Platform"]
    Org --> LZ["Landing Zones"]
    Org --> Sandbox["Sandbox"]
    Org --> Decomm["Decommissioned"]

    Platform --> Conn["Connectivity<br/><i>Hubs, Firewalls, DNS</i>"]
    Platform --> Mgmt["Management<br/><i>Centralized Monitoring</i>"]
    Platform --> Id["Identity<br/><i>Shared Identity</i>"]

    LZ --> Corp["Corp<br/><i>Internal enterprise apps</i>"]
    LZ --> Online["Online<br/><i>Internet-facing apps (e.g., ShopEasy)</i>"]
```

- **Tenant Root Management Group:** Highest level; policies here affect the entire tenant—use extreme caution.
- **Platform Management Group:** Houses `Connectivity` (regional hubs, firewalls, gateways, shared DNS), `Management` (centralized monitoring/operations), and `Identity`.
- **Landing Zones Management Group:** Houses application workload subscriptions, typically split into `Corp` and `Online`:

| Corp | Online |
|---|---|
| Workloads requiring corporate connectivity | Workloads with internet-facing requirements |
| Internal enterprise applications | Public websites and APIs |
| Example: Internal HR portal | Example: E-commerce website |

*(These are governance archetypes, not simply labels for private and public subnets. The correct placement depends on the organization's connectivity and policy requirements.)*
- **Sandbox Management Group:** Controlled experimentation and PoCs (with security and cost controls).
- **Decommissioned Management Group:** Subscriptions being retired or decommissioned.

---

## 6. What is an Azure Subscription?

An **Azure subscription** is a logical container for Azure resources that provides boundaries for resource management, access control, service quotas, and cost tracking.

**Why enterprises use multiple subscriptions:**  
Suppose ShopEasy has only one subscription containing `DEV`, `UAT`, and `PROD` resources. A DevOps engineer accidentally runs a deployment or deletion operation against the wrong environment. Depending on their permissions, production resources could be affected. Separate subscriptions, combined with properly scoped access and automation, help reduce this risk (**reducing the blast radius**).

### 6.1 Single Subscription vs. Multiple Subscriptions

| Comparison | Single Subscription | Multiple Subscriptions |
|---|---|---|
| **Administration** | Simpler | More complex |
| **Environment isolation** | Resource group and network based | Stronger administrative separation |
| **Cost tracking** | Tags and resource groups | Separate subscription-level tracking |
| **Azure Policy** | Common subscription policies | Environment-specific assignments possible |
| **Service quotas** | Shared subscription quotas | Separate quotas where applicable |
| **Blast radius** | Potentially larger | Can be reduced |
| **Enterprise suitability** | Small workloads and labs | Larger production environments |

*(Additional subscriptions do not carry a recurring subscription fee, though duplicating infrastructure across them increases expenditure.)*

### 6.2 Three Subscription Strategies for ShopEasy

| Architecture | Subscription Count | Primary Advantage |
|---|---|---|
| **Enterprise reference** | 5–6 (platform + per-environment) | Dedicated platform and environment boundaries |
| **Balanced (Recommended)** | 3 (Platform, Nonprod, Prod) | Production isolation with simpler administration |
| **Cost-conscious learning** | 1 (logical RG/network/state separation) | Simplified setup and administration |

> **Recommendation:** Use the enterprise architecture as our learning reference and adopt the **Balanced (3-subscription) model** for practical deployment if existing subscriptions and permissions support it.

---

## 7. Resource Group Organization

Resources should be grouped by **ownership, purpose, and lifecycle** (e.g., redeploying `DEV` must never risk deleting shared hub networking).

| Resource Group Name | Purpose | Region |
|---|---|---|
| `rg-platform-network-cin` | Primary hub networking | Central India |
| `rg-platform-network-sin` | Secondary hub networking | South India |
| `rg-platform-monitoring-cin` | Shared monitoring resources | Central India |
| `rg-shopeasy-dev-network-cin` | `DEV` spoke networking | Central India |
| `rg-shopeasy-dev-app-cin` | `DEV` application hosting | Central India |
| `rg-shopeasy-dev-data-cin` | `DEV` database and storage | Central India |
| `rg-shopeasy-dev-security-cin` | `DEV` security resources | Central India |
| `rg-shopeasy-uat-network-cin` | `UAT` spoke networking | Central India |
| `rg-shopeasy-uat-app-cin` | `UAT` application hosting | Central India |
| `rg-shopeasy-uat-data-cin` | `UAT` database and storage | Central India |
| `rg-shopeasy-uat-security-cin` | `UAT` security resources | Central India |
| `rg-shopeasy-prod-network-cin` | `PROD` spoke networking | Central India |
| `rg-shopeasy-prod-app-cin` | `PROD` application hosting | Central India |
| `rg-shopeasy-prod-data-cin` | `PROD` database and storage | Central India |
| `rg-shopeasy-prod-security-cin` | `PROD` security resources | Central India |
| `rg-shopeasy-prod-network-sin` | DR spoke networking | South India |
| `rg-shopeasy-prod-app-sin` | DR application hosting | South India |
| `rg-shopeasy-prod-data-sin` | DR data resources | South India |

> **Understanding our naming convention (`rg-shopeasy-<env>-<tier>-<region>-001` vs. `rg-shopeasy-dev-cin-001`):**  
> - `rg`: Resource group  
> - `shopeasy`: Workload / application  
> - `<env>`: Environment (`dev`, `uat`, `prod`)  
> - `<tier>` *(optional when splitting by lifecycle)*: Purpose / tier (`app`, `data`, `network`, `security`)  
> - `<region>`: Region code (`cin` = Central India, `sin` = South India)  
> - `<instance>` *(recommended in HLD-02 / Design Area 7)*: Instance number (`001`)  
>
> The final convention will be locked in LLD after verifying Azure naming restrictions and organizational standards. A resource group's location stores its metadata; it does not automatically restrict resources inside it to that region (use Azure Policy for regional enforcement).

### 7.1 Pre-LLD Tenant & Subscription Checks (HLD-02 Section 4)
Before finalizing subscription placement or creating platform resources, verify:
- Tenant and subscription ownership and billing arrangement.
- Required IAM permissions, service quotas, and Azure resource provider registrations.
- Regional service availability and any organizational region or SKU restrictions.
- Budget access and alert notification recipients.

---

## 8. Azure Policy Inheritance & Troubleshooting

Policies assigned at higher scopes inherit downward, and lower-level assignments do not override more restrictive inherited policies.
- **Example:** Organization MG (approved regions) → Landing Zones MG (mandatory tags) → `PROD` Subscription (no public storage access).
- **DevOps Scenario:** If Terraform fails with `RequestDisallowedByPolicy`, inspect the inherited policy and update the Terraform configuration to comply—do not simply disable the policy.

---

## 9. Subscription Vending

**Subscription vending** is a standardized, often automated process through which application teams request and receive governed Azure subscriptions:
1. Application team submits a subscription request.
2. Platform and finance teams review the requirements.
3. Subscription is created or allocated.
4. Subscription is placed under the appropriate management group.
5. Required governance policies and RBAC are applied.
6. Networking, budgets, and monitoring are configured as required.
7. Subscription is handed over to the application team.

Large organizations often automate this using Terraform, Bicep, pipelines, and internal request systems. Building a complete vending solution is outside our current implementation scope because our subscriptions already exist, but we will learn the concept and its automation workflow.

---

## 10. Proposed ShopEasy Resource Organization (Balanced 3-Subscription Model)

```mermaid
flowchart LR
    subgraph Balanced["ShopEasy Balanced Three-Subscription Model"]
        Plat["Platform Subscription<br/><i>Regional hubs (CIN & SIN),<br/>shared connectivity, DNS & monitoring</i>"]
        NonProd["Nonproduction Subscription<br/><i>DEV & UAT with separate networks,<br/>RGs & deployment identities</i>"]
        Prod["Production Subscription<br/><i>Central India PROD workload &<br/>South India DR workload</i>"]
    end
```

*(Both Central India and South India resources can reside in the same Production subscription; a separate DR subscription is not required. Existing management group names and subscription availability still require assessment via Portal/CLI/PowerShell before LLD.)*

---

## 11. Proposed Architectural Decisions

| Decision ID | Architectural Decision |
|---|---|
| `RO-01` | Reuse the existing Microsoft Entra tenant |
| `RO-02` | Reuse and assess existing management groups |
| `RO-03` | Avoid unnecessary changes to organization-wide governance |
| `RO-04` | Maintain separate platform and workload responsibilities |
| `RO-05` | Prefer dedicated `PROD` subscription isolation |
| `RO-06` | Consider a shared nonproduction subscription for `DEV` and `UAT` |
| `RO-07` | Prefer a dedicated platform subscription for shared services |
| `RO-08` | Separate resource groups according to purpose and lifecycle |
| `RO-09` | Follow standardized naming and tagging conventions |
| `RO-10` | Review inherited policies before Terraform deployments |
| `RO-11` | Maintain environment-specific Terraform states and deployment identities |
| `RO-12` | Use the existing production subscription for both primary and DR resources where appropriate |
| `RO-13` | Learn subscription vending without building an unnecessary enterprise-wide solution |

---

## 12. Official Microsoft Learning References

- [Azure Landing Zone resource organization](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-organization)
- [Azure Management Groups](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
- [Azure subscription vending](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/subscription-vending)
- [Azure Resource Manager overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
