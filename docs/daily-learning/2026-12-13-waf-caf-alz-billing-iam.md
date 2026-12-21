# 2026-12-13 — Day 1: Requirements, WAF, CAF, ALZ, Billing & IAM

**Commits:** `1792c3c`, `a780eed`, `eb73958`, `e3d95a4`  
**Phase:** Requirements & High-Level Design (`HLD-01`, `HLD-02` Design Areas 1–2)

## Goal
Establish the ShopEasy project baseline (`REQ-01`–`REQ-30`), the Azure Well-Architected Framework (`HLD-01`), Cloud Adoption Framework (`CAF`) and Azure Landing Zones (`ALZ`), plus Design Area 1 (**Azure Billing & Microsoft Entra Tenant**) and Design Area 2 (**Identity & Access Management**).

## Concepts Covered
- **Requirements Baseline (`REQ-01`–`REQ-30`):** Azure Global (`Central India` primary / `South India` DR), `DEV`/`UAT`/`PROD` isolation, React + .NET 10 LTS microservices on Linux Docker, 99% availability, RPO 30 min / RTO 2 hr, budget \$30–\$50/mo preferred (\$75 review, \$130 ceiling).
- **Well-Architected Framework (`HLD-01`):** 5 pillars — Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency.
- **CAF vs. ALZ vs. WAF:** *CAF guides the journey. Landing Zones provide the foundation. WAF guides workload quality.*
- **CAF Methodologies:** Strategy, Plan, Ready, Adopt + continuous Govern, Secure, Manage.
- **Azure Landing Zone:** Residential society analogy; **Platform Landing Zone** (shared hub, DNS, monitoring) vs. **Application Landing Zone** (workload spoke, app hosting, SQL, Blob, Key Vault).
- **Design Area 1 — Billing & Entra Tenant:** Single vs. multiple tenants (reuse single existing tenant), Azure resource hierarchy (`Tenant → MG → Subscription → RG → Resource`), billing account types (`MOSP`, `MCA`, `EA`, `MPA`), billing permissions vs. resource permissions, Azure Cost Management & budgets (alerts are not spending caps).
- **Design Area 2 — IAM (`IAM-01`–`IAM-13`):** AuthN vs. AuthZ, identity types (user, security group, service principal, system-assigned vs. user-assigned managed identity), RBAC (`Principal + Role + Scope`), scope inheritance, principle of least privilege, **Workload Identity Federation (OIDC)** instead of long-lived secrets, MFA & Conditional Access, **PIM (Just-in-Time access)**, management plane vs. data plane.

## Key Takeaways & Next Step
- Never use shared admin credentials or hardcoded secrets; prefer Managed Identities and WIF.
- **Next:** Management Groups, Subscriptions & Hub-and-Spoke Networking (`2026-12-14`).
