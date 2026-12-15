# ShopEasy — HLD-02: Cloud Adoption Framework and Azure Landing Zones

**Date:** 13 December 2026  
**Version:** 1.0  
**Status:** In progress  
**Baseline:** Approved ShopEasy Requirements v1.0 (`REQ-01`–`REQ-30`) and HLD-01 (WAF)

---

## 1. Objective

Understand the Azure foundation on which **ShopEasy** will be deployed, following enterprise architecture best practices from the **Microsoft Cloud Adoption Framework (CAF)** and **Azure Landing Zones (ALZ)**.

During this High-Level Design (HLD) phase, we focus on **architectural decisions and boundaries**. Detailed configurations and Terraform implementation will follow in the Low-Level Design (LLD) and implementation phases.

---

## 2. Learning Roadmap for HLD-02

| Step | Topic |
|---|---|
| 1 | What is the Cloud Adoption Framework (CAF)? |
| 2 | Difference between CAF, WAF, and Azure Landing Zones |
| 3 | What is an Azure Landing Zone? |
| 4 | Why organizations need Landing Zones |
| 5 | Platform Landing Zone |
| 6 | Application Landing Zone |
| 7 | Eight Azure Landing Zone design areas |
| 8 | Enterprise Azure Landing Zone architecture |
| 9 | Existing infrastructure assessment |
| 10 | ShopEasy Landing Zone design |
| 11 | Architectural decisions and documentation |

---

## 3. What is the Cloud Adoption Framework (CAF)?

The **Microsoft Cloud Adoption Framework for Azure (CAF)** is a collection of guidance, methodologies, best practices, and tools that helps organizations adopt and manage Azure in a structured manner.

In simple English, CAF helps an organization understand **how to move into Azure and operate there successfully**.

### Real-Life Example
Suppose an e-commerce company has been running its applications in its own physical datacenter for the last ten years. Management decides to move its applications to Azure. Before migrating, the organization needs to answer several foundational questions:
- Why are we moving to Azure?
- What is our cloud budget?
- Who will manage the infrastructure?
- How will we organize subscriptions and applications?
- How will we secure our resources?
- How will we deploy and monitor applications?
- How will we maintain governance and compliance?

CAF provides structured guidance to help organizations address these questions systematically.

---

## 4. Cloud Adoption Framework Methodologies

CAF organizes cloud adoption into **core lifecycle phases** and **continuous operational disciplines**:

### Core Lifecycle Phases
- **Strategy:** Understand business objectives and why the organization needs Azure.
- **Plan:** Prepare the cloud adoption roadmap, budget, skills, and workload requirements.
- **Ready:** Prepare the Azure foundation, including Azure Landing Zones.
- **Adopt:** Migrate existing applications or develop new cloud-native applications.

### Continuous Activities Throughout Cloud Adoption
- **Govern:** Policies, cost controls, and compliance.
- **Secure:** Protect resources, identities, and data.
- **Manage:** Operate, monitor, and maintain reliability.

> **Note:** These methodologies are not strictly one-time sequential activities. Organizations continuously iterate and improve their cloud environments.

### How CAF Relates to ShopEasy

| CAF Methodology | ShopEasy Activity |
|---|---|
| **Strategy** | Deploy a production-grade e-commerce application |
| **Plan** | Requirement analysis (`REQ-01`–`REQ-30`), budget (`REQ-26`), and project roadmap |
| **Ready** | Landing Zone, hub-spoke networking, identity, and governance |
| **Adopt** | Deploy ShopEasy as a greenfield cloud-native application |
| **Govern** | Azure Policy, naming conventions, tagging, and compliance |
| **Secure** | RBAC, Key Vault, Managed Identities, and private connectivity |
| **Manage** | Monitoring, alerts, incident management, and runbooks |

---

## 5. Difference Between CAF, WAF, and Azure Landing Zones

This is a core architectural distinction for every Azure DevOps engineer:

```mermaid
flowchart LR
    CAF["Cloud Adoption Framework (CAF)<br/><i>Organization-level strategy & journey</i>"] --> ALZ["Azure Landing Zone (ALZ)<br/><i>Standardized Azure environment foundation</i>"]
    ALZ --> WAF["Well-Architected Framework (WAF)<br/><i>Workload-level quality & 5 pillars</i>"]
```

| Dimension | CAF | Azure Landing Zone | WAF |
|---|---|---|---|
| **Purpose** | Cloud adoption guidance | Azure infrastructure foundation | Workload architecture guidance |
| **Scope** | Organization | Cloud environment | Individual workload |
| **Focus** | Strategy and cloud adoption | Networking, identity, and governance | Five architectural pillars |
| **ShopEasy Example** | Overall project planning | Environment hosting ShopEasy | Designing ShopEasy reliably and securely |

> **Key Formula:**  
> **CAF** guides the journey. **Landing Zones** provide the foundation. **WAF** guides workload quality.

---

## 6. What is an Azure Landing Zone?

An **Azure Landing Zone** is a standardized, scalable, and governed Azure environment that provides the foundation for deploying applications and workloads.

It is **not** a single Azure resource that you create by clicking a button. It is an architectural approach involving multiple Azure services, configurations, and governance controls.

### Why Organizations Need Landing Zones (Residential Society Analogy)
Imagine a construction company building a residential society containing multiple apartment buildings. Before constructing individual buildings, the company prepares shared facilities such as roads, electricity, water supply, security gates, and drainage systems. Each building then uses those common facilities.

Similarly, an organization prepares an Azure Landing Zone before deploying individual applications so that every application team does not independently design networking, security, and governance from scratch.

| Residential Society | Azure Landing Zone |
|---|---|
| Society administration | Management groups |
| Individual buildings | Application subscriptions |
| Roads | Virtual networks and connectivity |
| Security gates | Firewalls and network controls |
| Resident access cards | Identity and RBAC |
| Society rules | Azure Policy |
| CCTV cameras | Monitoring and logging |
| Individual apartments | Application resources |

---

## 7. Azure Landing Zone Conceptual Architecture

An enterprise Azure Landing Zone separates **shared platform services** from **application-specific workloads**:

```mermaid
flowchart TB
    subgraph Tenant["Microsoft Entra ID Tenant & Management Groups"]
        subgraph Platform["Platform Landing Zone (Shared Services)"]
            Hub["Hub VNet<br/>(Firewall / Bastion / VPN)"]
            DNS["Centralized DNS<br/>(Private DNS Zones)"]
            Mon["Centralized Monitoring<br/>(Log Analytics)"]
        end

        subgraph AppLZ["Application Landing Zone (ShopEasy)"]
            Spoke["Spoke VNet<br/>(DEV / UAT / PROD)"]
            Compute["App Hosting<br/>(App Service / ACA / AKS)"]
            Data["Data & Secrets<br/>(Azure SQL, Blob, Key Vault)"]
        end
    end

    Platform <-->|"VNet Peering / Shared Services"| AppLZ
```

### 7.1 Platform Landing Zone
Provides shared infrastructure and services that multiple applications can consume:
- Hub networking and shared connectivity
- Centralized DNS (Private DNS Zones)
- Centralized monitoring and logging
- Shared identity services where needed

Usually managed by a **central cloud platform team**.

### 7.2 Application Landing Zone
Provides an isolated environment where a particular application team deploys its workload. For **ShopEasy**, this contains:
- Spoke networking (`DEV`, `UAT`, `PROD`)
- Application hosting (App Service / Container Apps / AKS)
- Azure SQL Database, Blob Storage, Key Vault, and other application-specific resources

Usually managed by an **application or workload team** within organizational governance boundaries.

---

## 8. Eight Azure Landing Zone Design Areas

Microsoft defines **8 design areas** when planning and implementing an Azure Landing Zone. Below is how each applies to ShopEasy:

| # | Design Area | Focus | ShopEasy Relevance |
|---|---|---|---|
| 1 | **Azure Billing & Entra ID Tenant** | Tenant structure, billing, and enterprise enrollment | Existing Entra ID tenant and subscriptions |
| 2 | **Identity & Access Management** | RBAC, Managed Identities, Privileged Identity Management | Least-privilege RBAC and Managed Identities for services |
| 3 | **Resource Organization** | Management groups, subscriptions, naming, and tagging | Review existing hierarchy; enforce environment tags (`DEV`, `UAT`, `PROD`) |
| 4 | **Network Topology & Connectivity** | Hub-and-spoke, VNet peering, Private Endpoints, DNS | Design hub-and-spoke from scratch (`REQ-08`, `REQ-11`, `REQ-12`) |
| 5 | **Security** | Key Vault, NSGs, Defender for Cloud, Zero Trust | Private endpoints for data, Key Vault for secrets, no public DB access |
| 6 | **Management** | Monitoring, Log Analytics, alerts, backup, DR | Centralized monitoring integration + Active-Passive DR (`REQ-14`) |
| 7 | **Governance** | Azure Policy, cost management, compliance guardrails | Assess existing policies; enforce budget alerts (`REQ-26`) |
| 8 | **Platform Automation & DevOps** | Infrastructure as Code (Terraform) and CI/CD pipelines | Terraform + Azure DevOps Pipelines (`REQ-21`–`REQ-23`) |

---

## 9. Existing Infrastructure Assessment (ShopEasy)

During requirement analysis, we established that some Azure foundations already exist, while others must be designed and built:

| Infrastructure Component | Current Understanding | Our Responsibility |
|---|---|---|
| **Microsoft Entra tenant** | Existing | Review |
| **Management groups** | Existing | Review |
| **Subscriptions** | Existing | Review |
| **Azure Policy** | Existing | Assess applicable policies |
| **RBAC** | Existing | Review permissions |
| **Hub networking** | Not available | Design and implement |
| **Spoke networking** | New requirement | Design and implement |
| **Application infrastructure** | Greenfield | Design and implement |
| **Monitoring infrastructure** | To be assessed | Design and integrate |
| **Disaster recovery infrastructure** | New requirement | Design and implement |

> **Key Takeaway:** We are **not** building an entire enterprise Azure Landing Zone from scratch. We are **extending an existing Azure foundation** by designing shared networking capabilities and the application infrastructure required for ShopEasy.  
> *Note: The actual management group hierarchy, subscription assignments, and existing policy configurations have not yet been inspected and will be assessed before finalizing the architecture.*

---

## 10. Proposed Responsibility Model

| Platform Responsibilities | Application Responsibilities |
|---|---|
| Regional hub networks | Application spoke networks |
| Shared network connectivity | Application hosting |
| Centralized DNS architecture | Azure SQL Database |
| Shared security controls | Blob Storage |
| Shared monitoring capabilities | Application monitoring |
| Governance integration | Application CI/CD |

> **Learning Note:** For learning purposes in this project, we will perform **both roles** so that we gain hands-on understanding of both a **Cloud Platform Engineer** and an **Azure DevOps Engineer**.

---

## 11. Design Area 1 — Azure Billing and Microsoft Entra Tenant

### 11.1 What is a Microsoft Entra Tenant?
A **Microsoft Entra tenant** is a dedicated identity directory representing an organization in Microsoft's cloud. It manages identities, authentication, applications, groups, and access to organizational resources. *(Previously known as Azure Active Directory / Azure AD.)*

**Real-World Example (ShopEasy Organization):**  
Suppose ShopEasy has 500 employees across different departments:

| Department | Responsibility |
|---|---|
| **Developers** | Application development |
| **DevOps engineers** | Infrastructure and deployment |
| **Security team** | Security and compliance |
| **Finance team** | Azure expenditure |
| **Cloud platform team** | Shared Azure infrastructure |
| **Operations team** | Monitoring and incident management |

Instead of creating separate credentials for every Azure resource, employee identities are managed centrally in Microsoft Entra ID. When a new DevOps engineer joins, an administrator provisions their identity and assigns permissions; when they leave, disabling the account revokes access.

### 11.2 Azure Resource Hierarchy
Before understanding billing, it is essential to understand how Azure resources are organized *(note: Azure billing account structures are separate from this resource hierarchy)*:

```mermaid
flowchart TD
    T["Microsoft Entra Tenant<br/><i>Identity management</i>"] --> MG["Management Group<br/><i>Centralized governance</i>"]
    MG --> S["Subscription<br/><i>Resource management, access & cost tracking</i>"]
    S --> RG["Resource Group<br/><i>Logical grouping & lifecycle management</i>"]
    RG --> R["Resource<br/><i>Individual Azure service</i>"]
```

*(Management groups and subscriptions will be explored in detail during HLD-03.)*

### 11.3 Single-Tenant vs. Multiple-Tenant Architecture

| Comparison | Single Tenant | Multiple Tenants |
|---|---|---|
| **Identity management** | Centralized | Separate |
| **Administration** | Simpler | More complex |
| **Governance** | Easier to standardize | Requires coordination |
| **Cross-tenant access** | Generally unnecessary | May be required |
| **Typical use case** | One organization | Acquisitions, independent businesses, or strict isolation |

> **Recommendation for ShopEasy:** Use our **existing single Microsoft Entra tenant** for `DEV`, `UAT`, and `PROD`. Environment isolation will be achieved using subscription boundaries, RBAC, networking, and governance controls.

### 11.4 What is Azure Billing?
**Azure billing** is the mechanism through which Microsoft calculates and charges for Azure service consumption. Creating an Azure resource and paying for it are separate administrative responsibilities (e.g., a DevOps engineer may deploy an AKS cluster without billing account access, while Finance may review expenditure without permission to delete VMs).

### 11.5 Azure Billing Account Types

| Billing Arrangement | Typical Use Case |
|---|---|
| **Microsoft Online Services Program (MOSP)** | Individual and traditional pay-as-you-go accounts |
| **Microsoft Customer Agreement (MCA)** | Individuals and organizations under the newer customer agreement |
| **Enterprise Agreement (EA)** | Large enterprise organizations |
| **Microsoft Partner Agreement (MPA)** | Cloud Solution Provider partners |

For ShopEasy, we will inspect the existing billing arrangement rather than assume which agreement is in use.

### 11.6 How We Will Manage ShopEasy Expenditure
- **Preferred Monthly Operating Budget:** **\$30–\$50** *(approved planning targets, not automatic spending limits)*.
- **Cost Governance Controls:**
  - Azure Cost Management and budget alerts *(note: budget alerts do **not** automatically stop resources when exceeded)*
  - Environment-specific cost tracking and standardized resource tagging
  - Azure Pricing Calculator estimation before provisioning resources
  - Regular reviews of unused/unnecessary resources
  - Terraform-based cleanup of temporary learning infrastructure

### 11.7 Existing Azure Foundation Assessment Checklist

| Assessment | Azure Portal Location |
|---|---|
| **Tenant details** | Microsoft Entra ID → Overview |
| **Existing subscriptions** | Subscriptions |
| **Management group hierarchy** | Management groups |
| **Billing account type** | Cost Management + Billing |
| **Existing budgets** | Cost Management → Budgets |
| **Access permissions** | Access control (IAM) |
| **Existing governance** | Azure Policy |

*(We will also retrieve this information via Azure CLI and PowerShell during implementation.)*

### 11.8 Proposed Architectural Decisions — Design Area 1

| Decision | Recommendation |
|---|---|
| **Cloud environment** | Azure Global |
| **Tenant strategy** | Single existing Microsoft Entra tenant |
| **New tenant creation** | Not required |
| **Billing arrangement** | Reuse and assess existing arrangement |
| **Subscription strategy** | Reuse existing subscriptions, subject to assessment |
| **Cost management** | Azure Cost Management |
| **Budget monitoring** | Budget alerts and expenditure reviews |
| **Cost allocation** | Environment and application tags |
| **Billing permissions** | Least privilege |
| **New infrastructure provisioning** | Only after cost estimation |

> *Note: The actual tenant configuration, billing agreement, subscriptions, and permissions have not yet been inspected. These are proposed architectural decisions based on approved requirements.*

---

## 12. Design Area 2 — Identity and Access Management (IAM)

### 12.1 What is Identity and Access Management?
**Identity and Access Management (IAM)** is a combination of processes, technologies, and security controls that determines:
- Who is accessing our infrastructure?
- How do we verify their identity?
- Which resources can they access?
- What operations are they allowed to perform?
- How do we monitor and revoke their access?

IAM applies not only to human users but also to applications, automation scripts, Terraform, and CI/CD pipelines.

**Real-Life Example (Employee ID Card Analogy):**

| Real-Life Example | Azure Concept |
|---|---|
| Employee identity | Entra ID user |
| Employee ID card | Identity credential |
| Security verification | Authentication (AuthN) |
| Department access permission | Authorization (AuthZ) |
| Employee job responsibilities | RBAC role |
| Restricted office area | RBAC scope |
| Security entry records | Audit and sign-in logs |
| Temporary server room access | Privileged Identity Management (PIM) |

### 12.2 Authentication (AuthN) vs. Authorization (AuthZ)

```mermaid
flowchart LR
    U["ShopEasy DevOps Engineer"] -->|"1. Sign in + MFA"| AuthN["Authentication (AuthN)<br/><i>Verifies identity in Entra ID</i>"]
    AuthN -->|"2. Check RBAC Role & Scope"| AuthZ["Authorization (AuthZ)<br/><i>Determines permitted actions</i>"]
    AuthZ -->|"3. Allowed / Denied"| Res["Azure Resource"]
```

- **Authentication (AuthN):** Verifies your identity (e.g., signing into Azure Portal using your organizational account and MFA).
- **Authorization (AuthZ):** Determines what you are permitted to do after your identity has been verified. Successfully logging into Azure Portal does not mean you have permission to create, modify, or delete Azure resources.

### 12.3 Different Types of Identities in Azure

| Identity Type | Purpose | ShopEasy Example |
|---|---|---|
| **User identity** | Represents a human person | DevOps engineer |
| **Security group** | Groups identities for access management | ShopEasy developers |
| **Service principal** | Application or automation identity in a tenant | Azure DevOps pipeline |
| **System-assigned managed identity** | Identity tied to an Azure resource's lifecycle | Application accessing Key Vault |
| **User-assigned managed identity** | Independently managed, reusable Azure identity | Identity shared by selected workloads |

#### System-Assigned vs. User-Assigned Managed Identity

| Feature | System-Assigned | User-Assigned |
|---|---|---|
| **Lifecycle** | Tied to Azure resource | Independent |
| **Created separately** | No | Yes |
| **Reusable across resources** | No | Yes |
| **Deleted with associated resource** | Yes | No |
| **Typical use** | Individual workload | Selected workloads requiring a stable identity |

> **Key Practice:** Engineers use individual accounts (never shared admin credentials), groups are used for team-level RBAC, and workloads/pipelines use **Managed Identities** or **Workload Identity Federation** instead of long-lived secrets.

### 12.4 Azure Role-Based Access Control (RBAC)
Every Azure RBAC role assignment consists of three elements:
1. **Security Principal:** Who needs access? (e.g., Developer group)
2. **Role:** What can they do? (e.g., `Reader`)
3. **Scope:** Where can they do it? (e.g., `DEV` resource group)

**Common Azure Built-in Roles:**

| Role | Permissions |
|---|---|
| **Owner** | Manage resources and assign Azure RBAC access |
| **Contributor** | Manage resources, but generally cannot assign Azure RBAC roles |
| **Reader** | View resource configurations without modifying them |
| **User Access Administrator** | Manage access to Azure resources |
| **Network Contributor** | Manage networking resources |
| **Key Vault Secrets User** | Read secret contents from authorized Key Vaults using Azure RBAC |
| **Storage Blob Data Contributor** | Read, write, and delete blob data within the assigned scope |

> **Scope & Inheritance:** Permissions assigned at a parent scope (e.g., Subscription) are inherited by child scopes (Resource Groups and Resources). Always assign roles at the **narrowest required scope**.

### 12.5 Principle of Least Privilege & Proposed ShopEasy Access Matrix

| Team or Identity | DEV | UAT | PROD |
|---|---|---|---|
| **Developers** | Limited development access | Reader as needed | No access by default |
| **DevOps engineers** | Scoped Contributor | Scoped Contributor | Reader; temporary elevated access if needed |
| **QA engineers** | Reader as needed | Reader and application testing access | No access by default |
| **Operations team** | Monitoring Reader | Monitoring Reader | Monitoring Reader |
| **Security team** | Security Reader | Security Reader | Security Reader |
| **Terraform pipeline** | Scoped deployment permissions | Scoped deployment permissions | Separate approved deployment identity |

*(Application-level testing access is separate from Azure resource management access.)*

### 12.6 Workload Identity Federation (WIF)
Traditionally, CI/CD pipelines authenticated to Azure using service principals with client secrets, introducing secret expiration, rotation overhead, and credential exposure risks. **Workload Identity Federation (WIF)** allows Azure DevOps Pipelines to authenticate using short-lived OIDC tokens without storing long-lived client secrets.

```mermaid
flowchart LR
    ADO["Azure DevOps Pipeline<br/>(DEV / UAT / PROD)"] -->|"1. Request OIDC Token"| Entra["Microsoft Entra ID<br/>(Federated Credential)"]
    Entra -->|"2. Short-lived Access Token"| ADO
    ADO -->|"3. Terraform Deploy"| Azure["Target Azure Scope"]
```

For ShopEasy, we will use **separate Azure DevOps service connections and deployment identities** for `DEV`, `UAT`, and `PROD` to prevent a compromised `DEV` pipeline from affecting `PROD`.

### 12.7 Multi-Factor Authentication (MFA) & Privileged Identity Management (PIM)
- **MFA & Conditional Access:** Enforce MFA for all human administrative access; explore Conditional Access (device compliance, location, sign-in risk) subject to licensing.
- **Privileged Identity Management (PIM):** Provides **Just-in-Time (JIT)** elevated access instead of permanent `PROD` privileges:
  1. Engineer normally holds `Reader` access to `PROD`.
  2. During an incident, engineer requests activation of an eligible role.
  3. MFA, justification, and approval are performed where configured.
  4. Elevated access is granted for a limited duration and expires automatically.

*(Practical PIM implementation depends on Microsoft Entra licensing and project budget.)*

### 12.8 Management Plane vs. Data Plane Access

| Management Plane | Data Plane |
|---|---|
| Manage Azure resource configuration | Access information stored inside a service |
| Create a storage account | Read files from Blob Storage |
| Create a Key Vault | Retrieve secrets from Key Vault |
| Configure an Azure SQL server | Query database records |
| Create a container registry | Pull container images |

> **Important:** Granting `Contributor` on a Storage Account or Key Vault does **not** automatically grant Entra-authorized data-plane access. Data-plane roles (e.g., `Key Vault Secrets User`, `Storage Blob Data Contributor`, and Azure SQL database permissions) must be configured separately.

*(Note: Azure infrastructure identities and ShopEasy customer identities are separate concerns; customer login/authorization will be designed during application architecture.)*

### 12.9 Proposed Architectural Decisions — Design Area 2 (IAM)

| Decision ID | Design Area | Proposed Decision |
|---|---|---|
| `IAM-01` | Identity provider | Existing Microsoft Entra tenant |
| `IAM-02` | Human access | Individual organizational accounts |
| `IAM-03` | Access management | Group-based Azure RBAC |
| `IAM-04` | Authorization | Least privilege and appropriate scopes |
| `IAM-05` | Application identity | Managed identities wherever supported |
| `IAM-06` | Pipeline authentication | Workload identity federation |
| `IAM-07` | Environment isolation | Separate deployment identities for `DEV`, `UAT`, and `PROD` |
| `IAM-08` | Secrets management | Azure Key Vault |
| `IAM-09` | Human authentication | MFA and Conditional Access where supported |
| `IAM-10` | Privileged access | PIM, subject to licensing |
| `IAM-11` | Access monitoring | Audit logs and periodic access reviews |
| `IAM-12` | Production deployment | Controlled pipeline access and approval |
| `IAM-13` | Data access | Service-specific least-privilege permissions |

---

## 13. Design Area 3 — Management Group and Subscription Organization

### 13.1 Understanding Azure Resource Organization
As an organization grows to operate multiple applications (e.g., ShopEasy, HR, Finance, Inventory, Customer Support), deploying thousands of resources without structure makes security, permissions, policies, and cost tracking unmanageable.

| Organizational Structure | Azure Equivalent |
|---|---|
| Entire organization | Microsoft Entra tenant |
| Corporate headquarters | Tenant root management group |
| Business divisions | Management groups |
| Departmental projects & budgets | Subscriptions |
| Individual project teams | Resource groups |
| Computers, equipment & tools | Azure resources |

### 13.2 What is an Azure Management Group?
An **Azure management group** is a governance container used to organize subscriptions and apply common policies and access controls across them.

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

### 13.3 Enterprise Azure Landing Zone Management Group Architecture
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
- **Landing Zones Management Group:** Houses application workload subscriptions, typically split into `Corp` (internal corporate connectivity) and `Online` (internet-facing websites/APIs). These are governance archetypes, not simple subnet labels.
- **Sandbox Management Group:** Controlled experimentation and PoCs (with security and cost controls).
- **Decommissioned Management Group:** Subscriptions being retired or decommissioned.

### 13.4 What is an Azure Subscription?
An **Azure subscription** is a logical container for Azure resources that provides boundaries for resource management, access control, service quotas, and cost tracking. Separating subscriptions reduces the **blast radius** of accidental deployments or deletions.

#### Single Subscription vs. Multiple Subscriptions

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

#### Three Subscription Strategies for ShopEasy

| Architecture | Subscription Count | Primary Advantage |
|---|---|---|
| **Enterprise reference** | 5–6 (platform + per-environment) | Dedicated platform and environment boundaries |
| **Balanced (Recommended)** | 3 (Platform, Nonprod, Prod) | Production isolation with simpler administration |
| **Cost-conscious learning** | 1 (logical RG/network/state separation) | Simplified setup and administration |

> **Recommendation:** Use the enterprise architecture as our learning reference and adopt the **Balanced (3-subscription) model** for practical deployment if existing subscriptions and permissions support it.

### 13.5 Resource Group Organization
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

> **Naming & Location Note:** A resource group's location stores its metadata; it does not automatically restrict resources inside it to that region (use Azure Policy for regional enforcement).

### 13.6 Azure Policy Inheritance & Troubleshooting
Policies assigned at higher scopes inherit downward, and lower-level assignments do not override more restrictive inherited policies.
- **Example:** Organization MG (approved regions) → Landing Zones MG (mandatory tags) → `PROD` Subscription (no public storage access).
- **DevOps Scenario:** If Terraform fails with `RequestDisallowedByPolicy`, inspect the inherited policy and update the Terraform configuration to comply—do not simply disable the policy.

### 13.7 Subscription Vending
**Subscription vending** is a standardized, often automated onboarding workflow (request → review → create/allocate → place in MG → apply Policy/RBAC → configure networking/budgets/monitoring → handover). Building a full vending solution is out of scope for ShopEasy since subscriptions already exist, but we will study the workflow.

### 13.8 Proposed ShopEasy Resource Organization (Balanced 3-Subscription Model)

```mermaid
flowchart LR
    subgraph Balanced["ShopEasy Balanced Three-Subscription Model"]
        Plat["Platform Subscription<br/><i>Regional hubs (CIN & SIN),<br/>shared connectivity, DNS & monitoring</i>"]
        NonProd["Nonproduction Subscription<br/><i>DEV & UAT with separate networks,<br/>RGs & deployment identities</i>"]
        Prod["Production Subscription<br/><i>Central India PROD workload &<br/>South India DR workload</i>"]
    end
```

*(Both Central India and South India resources can reside in the same Production subscription; a separate DR subscription is not required. Existing management group names and subscription availability still require assessment via Portal/CLI/PowerShell before LLD.)*

### 13.9 Proposed Architectural Decisions — Design Area 3 (Resource Organization)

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

## 14. Official Microsoft References

- [Microsoft Cloud Adoption Framework for Azure](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/)
- [What is an Azure Landing Zone?](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/)
- [Azure Landing Zone design areas](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-areas)
- [Azure Landing Zone — Billing and Microsoft Entra tenant design area](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/azure-billing-and-microsoft-entra-id-tenants)
- [Azure Cost Management and Billing](https://learn.microsoft.com/en-us/azure/cost-management-billing/)
- [Azure Landing Zone resource organization](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-organization)
- [Azure Management Groups](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
- [Azure subscription vending](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/subscription-vending)
- [Azure Resource Manager overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
