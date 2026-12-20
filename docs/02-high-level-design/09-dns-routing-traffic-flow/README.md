# ShopEasy — HLD-09: DNS, Routing, and Traffic Flow

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Baseline direction aligned with HLD-02 (17 Dec 2026); LLD routing & CIDR design pending  
**Baseline:** `REQ-06`, `REQ-08`, `REQ-11`, `REQ-12`, [HLD-02](../02-azure-landing-zone/README.md)

---

## 1. Objective

Design end-to-end **ingress, egress, east-west routing, and DNS resolution** for ShopEasy across `Central India` (Primary) and `South India` (DR).

---

## 2. Global & Regional Traffic Flow (Enterprise Reference)

> **Budget Note:** Running **Azure Front Door + 2× Application Gateway + WAF** simultaneously is our **enterprise reference topology**. Because that would exceed our USD 30–50/month preferred learning budget, always-on components vs. temporary labs and lower-cost ingress options will be evaluated in LLD.

```mermaid
flowchart TB
    User["Customer Browser (HTTPS)"] -->|"1. Approved Public Ingress"| AFD["Azure Front Door / Traffic Manager"]
    AFD -->|"2. Primary (Active)"| AppGW["Application Gateway + WAF<br/>(Central India)"]
    AFD -.->|"Failover (Passive)"| AppGW_DR["Application Gateway + WAF<br/>(South India)"]
    AppGW -->|"3. PROD Frontend Tier"| FE["ShopEasy Frontend (React)"]
    FE -->|"4. Private App Routing"| BE["Private Backend APIs"]
    BE -->|"5. Private DNS + Private Endpoint"| Data["Azure SQL / Blob / Key Vault / ACR"]
```

### 2.1 Access & Connectivity Guardrails (HLD-02 Sections 2.1, 7 & 11.9)
- **`DEV` and `UAT`:** Private access only—no public customer entry point.
- **`PROD` tier separation:** Only the `PROD` frontend tier is reachable from the internet via approved public ingress; backend APIs and Azure SQL remain private, permitting only required tier-to-tier traffic.
- **DNS & Agent Reachability:** A Private Endpoint alone does not guarantee DNS or network connectivity, and Microsoft-hosted CI/CD agents cannot reach Private Endpoints without network-connected/self-hosted agent routing.

---

## 3. Core Concepts & Responsibilities

| Service | Layer / Scope | ShopEasy Role |
|---|---|---|
| **Azure Front Door** | Global Layer 7 HTTP/HTTPS | Global routing, TLS termination, and regional failover |
| **Traffic Manager** | Global DNS-based | DNS-level failover evaluation |
| **Application Gateway + WAF** | Regional Layer 7 HTTP/HTTPS | Regional routing, SSL offloading, OWASP WAF protection |
| **Azure Load Balancer** | Regional Layer 4 TCP/UDP | Internal/external L4 distribution |
| **Route Tables (UDRs)** | Subnet-level routing | Force traffic through Hub Firewall/NVA when required |
| **Azure Private DNS Zones** | VNet-linked private resolution | Resolve Private Endpoint hostnames to private IPs |

---

## 4. Centralized Private DNS Zones

| Service | Private DNS Zone |
|---|---|
| **Azure SQL Database** | `privatelink.database.windows.net` |
| **Azure Blob Storage** | `privatelink.blob.core.windows.net` |
| **Azure Key Vault** | `privatelink.vaultcore.azure.net` |
| **Azure Container Registry** | `privatelink.azurecr.io` |

---

## 5. Official Microsoft References

- [Azure Front Door overview](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-overview)
- [Azure Application Gateway overview](https://learn.microsoft.com/en-us/azure/application-gateway/overview)
- [Private Endpoint DNS configuration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)
