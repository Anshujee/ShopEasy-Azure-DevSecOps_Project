# ShopEasy — HLD-09: DNS, Routing, and Traffic Flow

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Pending detailed design  
**Baseline:** `REQ-06`, `REQ-08`, `REQ-11`, `REQ-12`

---

## 1. Objective

Design end-to-end **ingress, egress, east-west routing, and DNS resolution** for ShopEasy across `Central India` (Primary) and `South India` (DR).

---

## 2. Global & Regional Traffic Flow

```mermaid
flowchart TB
    User["Customer Browser (HTTPS)"] -->|"1. Global Routing / Failover"| AFD["Azure Front Door / Traffic Manager"]
    AFD -->|"2. Primary (Active)"| AppGW["Application Gateway + WAF<br/>(Central India)"]
    AFD -.->|"Failover (Passive)"| AppGW_DR["Application Gateway + WAF<br/>(South India)"]
    AppGW -->|"3. Private Ingress"| App["ShopEasy Compute<br/>(Frontend / Backend APIs)"]
    App -->|"4. Private DNS + Private Endpoint"| Data["Azure SQL / Blob / Key Vault / ACR"]
```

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
