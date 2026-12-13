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

## 12. Official Microsoft References

- [Microsoft Cloud Adoption Framework for Azure](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/)
- [What is an Azure Landing Zone?](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/)
- [Azure Landing Zone design areas](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-areas)
- [Azure Landing Zone — Billing and Microsoft Entra tenant design area](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/azure-billing-and-microsoft-entra-id-tenants)
- [Azure Cost Management and Billing](https://learn.microsoft.com/en-us/azure/cost-management-billing/)
