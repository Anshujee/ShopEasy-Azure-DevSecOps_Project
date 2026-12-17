# ShopEasy — HLD-02 Reference: CAF, Landing Zones & Design Areas 1–2 (Billing, Entra Tenant & IAM)

**Parent Document:** [HLD-02 — Azure Landing Zone Architecture](./README.md)  
**Baseline:** Approved ShopEasy Requirements v1.0 (`REQ-01`–`REQ-30`) and HLD-01 (WAF)

> This companion guide preserves the foundational Cloud Adoption Framework (CAF), Azure Landing Zone (ALZ) concepts, and detailed **Design Area 1 (Billing & Entra Tenant)** and **Design Area 2 (IAM, `IAM-01`–`IAM-13`)** study reference alongside the consolidated approved HLD-02 baseline.

---

## 1. CAF Methodologies & Relationship to ALZ and WAF

- **Strategy:** Deploy a production-grade e-commerce application.
- **Plan:** Requirement analysis (`REQ-01`–`REQ-30`), budget (`REQ-26`), and project roadmap.
- **Ready:** Landing Zone, hub-spoke networking, identity, and governance.
- **Adopt:** Deploy ShopEasy as a greenfield cloud-native application.
- **Govern / Secure / Manage:** Continuous Azure Policy, RBAC, Key Vault, Private Endpoints, monitoring, alerts, and runbooks.

```mermaid
flowchart LR
    CAF["Cloud Adoption Framework (CAF)<br/><i>Organization-level strategy & journey</i>"] --> ALZ["Azure Landing Zone (ALZ)<br/><i>Standardized Azure environment foundation</i>"]
    ALZ --> WAF["Well-Architected Framework (WAF)<br/><i>Workload-level quality & 5 pillars</i>"]
```

> **Key Formula:** **CAF** guides the journey. **Landing Zones** provide the foundation. **WAF** guides workload quality.

---

## 2. Platform Landing Zone vs. Application Landing Zone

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

---

## 3. Design Area 1 — Azure Billing & Entra Tenant Reference

- **Single Tenant:** Reuse the existing Microsoft Entra tenant across `DEV`, `UAT`, and `PROD`; isolate environments using subscription boundaries, RBAC, networking, and governance.
- **Billing Accounts:** `MOSP`, `MCA`, `EA`, `MPA` — inspect existing arrangement via *Cost Management + Billing* before provisioning.
- **Budget Controls:** USD 30–50/month preferred target, USD 75 review, USD 130 ceiling. *Budget alerts notify—they do not automatically stop resources.*
- **Pre-Flight Portal/CLI Checks:** Tenant details, existing subscriptions, management group hierarchy, billing account type, existing budgets, IAM permissions, and Azure Policy assignments.

---

## 4. Design Area 2 — Identity and Access Management (IAM) Reference

### 4.1 Authentication (AuthN) vs. Authorization (AuthZ)

```mermaid
flowchart LR
    U["ShopEasy DevOps Engineer"] -->|"1. Sign in + MFA"| AuthN["Authentication (AuthN)<br/><i>Verifies identity in Entra ID</i>"]
    AuthN -->|"2. Check RBAC Role & Scope"| AuthZ["Authorization (AuthZ)<br/><i>Determines permitted actions</i>"]
    AuthZ -->|"3. Allowed / Denied"| Res["Azure Resource"]
```

### 4.2 Azure Identity Types & Managed Identities

| Feature | System-Assigned Managed Identity | User-Assigned Managed Identity |
|---|---|---|
| **Lifecycle** | Tied to Azure resource | Independent |
| **Created separately** | No | Yes |
| **Reusable across resources** | No | Yes |
| **Deleted with resource** | Yes | No |
| **Typical use** | Single workload accessing Key Vault/SQL | Shared identity across selected workloads |

### 4.3 Proposed ShopEasy RBAC Access Matrix

| Team or Identity | DEV | UAT | PROD |
|---|---|---|---|
| **Developers** | Limited development access | Reader as needed | No access by default |
| **DevOps engineers** | Scoped Contributor | Scoped Contributor | Reader; temporary elevated access (PIM) if needed |
| **QA engineers** | Reader as needed | Reader and application testing access | No access by default |
| **Operations team** | Monitoring Reader | Monitoring Reader | Monitoring Reader |
| **Security team** | Security Reader | Security Reader | Security Reader |
| **Terraform pipeline** | Scoped deployment permissions | Scoped deployment permissions | Separate approved deployment identity |

### 4.4 Workload Identity Federation (WIF)

```mermaid
flowchart LR
    ADO["Azure DevOps Pipeline<br/>(DEV / UAT / PROD)"] -->|"1. Request OIDC Token"| Entra["Microsoft Entra ID<br/>(Federated Credential)"]
    Entra -->|"2. Short-lived Access Token"| ADO
    ADO -->|"3. Terraform Deploy"| Azure["Target Azure Scope"]
```

### 4.5 Management Plane vs. Data Plane Access

> **Important:** Granting `Contributor` on a Storage Account or Key Vault does **not** automatically grant Entra-authorized data-plane access. Assign data-plane roles explicitly (`Key Vault Secrets User`, `Storage Blob Data Contributor`, and Azure SQL database permissions).

### 4.6 IAM Decision Register (`IAM-01`–`IAM-13`)

| Decision ID | Design Area | Approved Direction |
|---|---|---|
| `IAM-01` | Identity provider | Existing Microsoft Entra tenant |
| `IAM-02` | Human access | Individual organizational accounts (no shared admin accounts) |
| `IAM-03` | Access management | Group-based Azure RBAC |
| `IAM-04` | Authorization | Least privilege and narrowest scopes |
| `IAM-05` | Application identity | Managed identities wherever supported |
| `IAM-06` | Pipeline authentication | Workload identity federation (OIDC) |
| `IAM-07` | Environment isolation | Separate deployment identities for `DEV`, `UAT`, and `PROD` |
| `IAM-08` | Secrets management | Azure Key Vault |
| `IAM-09` | Human authentication | MFA and Conditional Access where supported |
| `IAM-10` | Privileged access | PIM, subject to licensing |
| `IAM-11` | Access monitoring | Audit logs and periodic access reviews |
| `IAM-12` | Production deployment | Controlled pipeline access and approval |
| `IAM-13` | Data access | Service-specific least-privilege permissions |
