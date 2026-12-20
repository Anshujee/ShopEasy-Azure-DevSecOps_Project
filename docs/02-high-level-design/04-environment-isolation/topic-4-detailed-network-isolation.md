# ShopEasy — HLD-04 (Topic 4): Detailed Network Isolation

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Date:** 20 December 2026  
**Phase:** High-Level Design — Environment Isolation and Architecture  
**Version:** 1.0 (Draft for Review)  
**Status:** Proposed design; **20 new decisions (`HLD04-16`–`HLD04-35`)** proposed (35 total in HLD-04). No Azure resources deployed or validated yet.  
**Parent Doc:** [HLD-04: Environment Isolation and Architecture](./README.md)  
**Related Design Area:** [ALZ Design Area 4 — Hub-and-Spoke Networking (`NET-01`–`NET-18`)](../04-hub-spoke-networking/README.md)

> **Main Architectural Question:**  
> *How can `DEV`, `UAT`, and `PROD` use a common hub network without allowing unauthorized communication between them?*  
>  
> *(This document focuses on **environment network isolation**. Final IP addressing, subnet sizing, routing configs, and Terraform implementation will be finalized in HLD-05, HLD-06, and LLD.)*

---

## 1. Today's Discussion Agenda

| # | Concept |
|---|---|
| 1 | Understanding network isolation |
| 2 | Shared VNet vs. separate VNets |
| 3 | ShopEasy hub-and-spoke architecture |
| 4 | VNet peering and non-transitive connectivity |
| 5 | Subnet-level isolation |
| 6 | Network Security Groups (NSGs) |
| 7 | Azure Firewall and routing |
| 8 | Private Endpoints and DNS isolation |
| 9 | Environment traffic flow matrix |
| 10 | Administrative and pipeline connectivity |
| 11 | Network security testing |
| 12 | Enterprise vs. cost-optimized approach & architectural decisions (`HLD04-16`–`HLD04-35`) |

---

## 2. What Is Network Isolation?

**Network isolation** means controlling *which* resources can communicate with each other over a network.

### Real-World Analogy — Corporate Office
Imagine ShopEasy operating from a large corporate office with three departments: **Development**, **Testing**, and **Production Operations**. All three use the same main entrance, but employees carry different access cards. A developer cannot walk into the production server room just because they work in the same building.

| Corporate Office | Azure Equivalent |
|---|---|
| Office campus | Azure network architecture |
| Main entrance | Hub network |
| Separate departments | Spoke VNets |
| Individual rooms | Subnets |
| Access restrictions | NSGs (Network Security Groups) |
| Security checkpoint | Azure Firewall |
| Internal roads | Network routes (Route Tables / UDRs) |
| Private server room entrance | Private Endpoint |

**Goal:** Allow legitimate communication while blocking unnecessary or unauthorized traffic.

---

## 3. Different Network Isolation Strategies

| Criteria | Option A: Single VNet (env subnets) | Option B: Independent VNets (no hub) | Option C: Hub-and-Spoke *(Approved)* |
|---|---|---|---|
| **Administrative simplicity** | High | Medium | Medium |
| **Environment isolation** | Limited (depends heavily on NSG rules) | Strong | Strong with controls |
| **Shared services** | Easy | Difficult | Centralized |
| **Scalability** | Moderate | Good | Excellent |
| **Central traffic inspection** | Possible | More complex | Supported |
| **Enterprise suitability** | Limited | Good | Excellent |

- **Option A** is simple and cheap, but a single NSG mistake can expose `PROD`.
- **Option B** isolates strongly, but makes shared DNS, monitoring, and admin access harder to manage.
- **Option C (Hub-and-Spoke)** gives centralized platform services *with* independent workload network boundaries. **This is ShopEasy's approved direction.**

---

## 4. ShopEasy Proposed Multi-Region Network Architecture

Our proposed topology has **6 virtual networks** across **2 Azure regions**:
- **2** Regional Hubs (`Central India`, `South India`)
- **4** Workload Spokes (`DEV`, `UAT`, `PROD`, `PROD DR`)

```mermaid
flowchart TB
    subgraph CIN["Central India (Primary Region)"]
        Hub1["Primary Hub VNet<br/>Platform Sub | 10.0.0.0/16*"]
        Dev["DEV Spoke VNet<br/>Non-PROD Sub | 10.10.0.0/16*"]
        Uat["UAT Spoke VNet<br/>Non-PROD Sub | 10.20.0.0/16*"]
        Prod["PROD Spoke VNet<br/>PROD Sub | 10.30.0.0/16*"]

        Dev <-->|"VNet Peering"| Hub1
        Uat <-->|"VNet Peering"| Hub1
        Prod <-->|"VNet Peering"| Hub1
    end

    subgraph SIN["South India (DR Region)"]
        Hub2["Secondary Hub VNet<br/>Platform Sub | 10.1.0.0/16*"]
        ProdDR["PROD DR Spoke VNet<br/>PROD Sub | 10.40.0.0/16*"]

        ProdDR <-->|"VNet Peering"| Hub2
    end

    Hub1 <-.->|"Inter-region connectivity (TBD in LLD)"| Hub2
```

*\*All CIDR ranges above are **provisional proposals** and will be finalized in HLD-05 after checking existing networks, VPN connectivity, container networking, and future growth.*

### 4.1 Proposed VNet Inventory

| Virtual Network | Subscription | Region | Proposed CIDR *(Provisional)* |
|---|---|---|---|
| **Primary Hub** | Platform | Central India | `10.0.0.0/16` |
| **Secondary Hub** | Platform | South India | `10.1.0.0/16` |
| **DEV Spoke** | Non-PROD | Central India | `10.10.0.0/16` |
| **UAT Spoke** | Non-PROD | Central India | `10.20.0.0/16` |
| **PROD Spoke** | PROD | Central India | `10.30.0.0/16` |
| **PROD DR Spoke** | PROD | South India | `10.40.0.0/16` |

---

## 5. VNet Peering and Non-Transitive Connectivity

*(One of the most important Azure networking concepts and a classic interview question!)*

### 5.1 What Is VNet Peering?
**VNet peering** connects two Azure VNets so they can communicate using **private IP addresses** over the Microsoft backbone network (subject to routing and security rules). Peering works **across different subscriptions**, which lets our `Platform` subscription connect to `Non-PROD` and `PROD` subscriptions.

### 5.2 What Does Non-Transitive Peering Mean?
Suppose:
- `DEV` is peered with `Hub`.
- `UAT` is peered with `Hub`.
- `PROD` is peered with `Hub`.

**Does this automatically allow `DEV` to talk to `PROD`?**  
**NO.** Azure VNet peering is **non-transitive by default**.

> **Warning:** If you add a **firewall or network virtual appliance (NVA)** in the hub *and* configure transit routes + IP forwarding, **spoke-to-spoke traffic becomes technically possible**. That is why we **cannot rely on non-transitive peering alone**—we must also configure explicit traffic restrictions (NSGs, routes, and firewall rules).

```mermaid
flowchart LR
    DEV["DEV Spoke"] <-->|"Peered"| HUB["Primary Hub<br/><i>(Non-transitive by default)</i>"]
    HUB <-->|"Peered"| PROD["PROD Spoke"]
    DEV -. "X No direct peering<br/>X Blocked by default" .- PROD
```

### 5.3 Peering Decision Matrix (Educational Simulation)

| Direct DEV↔PROD Peering | Hub Firewall + Transit Routes + Forwarding | Firewall Allows DEV→PROD | Can DEV Reach PROD? |
|---|---|---|---|
| Off | Off | N/A | **No** (no path — non-transitive default) |
| Off | On | **No** (Deny) | **No** (firewall blocks it) |
| Off | On | **Yes** (Allow) | **Yes** (routed through hub firewall) |
| **On** | Off | N/A | **Yes** (direct path — **avoided in ShopEasy!**) |

**ShopEasy Decision:** We will **not** configure unnecessary direct peering between `DEV`, `UAT`, and `PROD` spokes.

---

## 6. Subnet-Level Isolation

Separating VNets protects environments from each other. **Subnet isolation** protects components *inside* the same environment (for example, frontend, backend, and private endpoints inside `PROD`).

```mermaid
flowchart LR
    subgraph VNet["PROD Spoke VNet (Conceptual)"]
        Ing["Ingress Subnet<br/><i>Public HTTPS entry</i>"]
        FE["Frontend Subnet<br/><i>React UI tier</i>"]
        BE["Backend Subnet<br/><i>Private APIs</i>"]
        PE["Private Endpoint Subnet<br/><i>NICs for PaaS</i>"]

        Ing --> FE --> BE --> PE
    end

    SQL[("Azure SQL<br/><i>(Managed PaaS outside VNet)</i>")]
    Blob[("Blob Storage<br/><i>(Managed PaaS outside VNet)</i>")]
    KV[("Key Vault<br/><i>(Managed PaaS outside VNet)</i>")]

    PE -.-> SQL
    PE -.-> Blob
    PE -.-> KV
```

> **Important Beginner Note:** Managed Azure services (**Azure SQL**, **Blob Storage**, **Key Vault**) live **outside** your VNet. You are *not* deploying Azure SQL itself inside a subnet—you are only placing its **Private Endpoint** (a private network card) inside the subnet.

### 6.1 Proposed Logical Subnet Responsibilities

| Subnet Purpose | Responsibility |
|---|---|
| **Ingress** | Approved application entry point |
| **Frontend** | Customer-facing application tier (where applicable) |
| **Backend** | Private application and API services |
| **Private endpoints** | Private access to Azure PaaS services |
| **Management** | Approved administrative services (if required) |

*Exact subnet requirements and delegations depend on whether we select **App Service**, **Container Apps**, or **AKS** in HLD-07/LLD.*

---

## 7. Network Security Groups (NSGs)

An **NSG** is a traffic filter that allows or denies packets based on rules—like a **security guard** checking who you are, where you're going, and whether you have permission to enter.

### 7.1 NSG Rule Components

| Component | Example |
|---|---|
| **Rule name** | `Allow-Frontend-Backend` |
| **Priority** | `100` *(custom range: **100–4096**; lower number = higher priority; first match wins)* |
| **Source** | Frontend subnet |
| **Destination** | Backend subnet |
| **Protocol** | `TCP` |
| **Destination port** | `443` |
| **Direction** | `Inbound` |
| **Action** | `Allow` |

*NSGs are **stateful**: if inbound traffic is allowed, its return response is automatically allowed.*

### 7.2 Default NSG Rules Trap (Interview Favorite!)

| Default Inbound Rule | Priority | Action |
|---|---|---|
| `AllowVNetInBound` | `65000` | **Allow** |
| `AllowAzureLoadBalancerInBound` | `65001` | **Allow** |
| `DenyAllInBound` | `65500` | **Deny** |

> **Watch Out!** The `VirtualNetwork` service tag can include **peered networks** and other connected ranges. Simply attaching an NSG does **not** automatically isolate `DEV` from `PROD`—you must add **explicit custom rules** (priorities `100–4096`) that override the broad default allowances.

### 7.3 Backend Subnet NSG Behavior Examples

| Traffic Source | Port | Action (with restrictive custom rules) | Why |
|---|---|---|---|
| **PROD frontend** | `443` HTTPS | **Allow** | Matches approved frontend-to-backend rule |
| **PROD frontend** | `22` SSH | **Deny** | SSH not required from frontend |
| **DEV / UAT network** | Any | **Deny** | Cross-environment traffic blocked |
| **Public internet** | Any | **Deny** | Backend must never be internet-facing |

---

## 8. Azure Firewall and Centralized Traffic Inspection

| Feature | NSG | Azure Firewall |
|---|---|---|
| **Primary purpose** | Network traffic filtering | Centralized network security |
| **Placement** | Subnet or NIC | Typically Hub VNet |
| **IP & port filtering** | Yes | Yes |
| **FQDN-based app rules** | No | Yes (supported protocols) |
| **Threat intelligence** | No | Supported |
| **Centralized inspection** | No | Yes (for routed traffic) |
| **Direct service charge** | **No (Free)** | **Yes (Paid)** |

### Three Components — Three Different Questions

| Component | Question It Answers |
|---|---|
| **Route Table (UDR)** | ***Where*** should traffic go? *(Not a firewall!)* |
| **NSG** | ***Is*** this network connection allowed? |
| **Azure Firewall** | ***Should*** this routed traffic be permitted or inspected? |

*We will learn Azure Firewall and UDRs hands-on, then review costs before deciding whether to keep a firewall permanently deployed.*

---

## 9. Private Endpoint and Private DNS Isolation

Our preferred design keeps **separate SQL logical servers, databases, and private access paths** per environment (subject to cost review), with the same principle for **Storage Accounts** and **Key Vaults**.

### 9.1 Why a Private Endpoint Alone Is NOT Complete Security

| Security Layer | Responsibility |
|---|---|
| **Private Endpoint** | Provides the private network path |
| **Public network access setting** | Disables unnecessary public internet access |
| **NSG & routing** | Restricts which subnets/hosts can reach the endpoint |
| **Managed Identity** | Authenticates *who* the app is |
| **SQL database permissions** | Authorizes *what* the app can read/write |
| **Private DNS** | Resolves service hostnames to private IPs |

### 9.2 Private DNS Isolation
Azure SQL commonly uses `privatelink.database.windows.net`. We may centrally manage Private DNS zones in the `Platform` subscription.

> **Key Rule:** **DNS resolution is NOT network authorization.**  
> Knowing the private IP of the `PROD` database does **not** grant a `DEV` app permission to connect to it.  
> *(Private DNS zones, VNet links, forwarding, and Azure DNS Private Resolver will be covered in HLD-06.)*

---

## 10. ShopEasy Network Traffic Flow Matrix

### 10.1 Proposed Permitted Traffic

| Source | Destination | Protocol / Port | Action |
|---|---|---|---|
| Internet customers | `PROD` approved ingress | HTTPS `443` | Allow |
| Approved internal users | `DEV` frontend | HTTPS `443` | Allow |
| Approved internal users | `UAT` frontend | HTTPS `443` | Allow |
| `DEV` frontend tier | `DEV` backend | HTTPS / app port | Allow |
| `UAT` frontend tier | `UAT` backend | HTTPS / app port | Allow |
| `PROD` ingress / frontend tier | `PROD` backend | HTTPS / app port | Allow |
| Environment backend | Own Azure SQL | TCP `1433`* | Allow |
| Environment application | Own Storage Account | HTTPS `443` | Allow |
| Environment application | Own Key Vault | HTTPS `443` | Allow |
| Authorized workloads | Approved Container Registry (ACR) | HTTPS `443` | Allow |
| Approved agents | Required private services | Service-specific | Allow |
| Authorized DNS clients | Approved DNS service | TCP/UDP `53` | Allow |

*\*Azure SQL connection policies may require additional ports (redirect mode). Validate exact requirements in LLD.*

### 10.2 Proposed Restricted Traffic

| Source | Destination | Action |
|---|---|---|
| Internet | `DEV` frontend | **Deny** |
| Internet | `UAT` frontend | **Deny** |
| Internet | `PROD` backend directly | **Deny** |
| Internet | Private databases | **Deny** |
| `DEV` workloads | `PROD` workloads | **Deny** |
| `UAT` workloads | `PROD` workloads | **Deny** |
| `DEV` workloads | `UAT` workloads | **Deny by default** |
| Frontend tier | Database directly | **Deny** (unless explicitly required) |
| Unauthorized identities / hosts | Management services | **Deny** |
| Workloads | Unapproved internet destinations | **Restrict** |

> **Important React Application Detail:** Customer browsers **cannot** directly call a private backend IP. API requests from React must go through an **approved public application entry point** that safely forwards them to the private backend.

---

## 11. Administrative Access and Azure DevOps Connectivity

### 11.1 Administrative Access
- Combine **private connectivity** with authentication, authorization, and `PROD` access restrictions.
- Evaluate **Point-to-Site (P2S) VPN** and other suitable admin access options.
- Note: **Azure Bastion** helps manage private **VMs**, but it is *not* a general-purpose VPN for browsing private application websites.

### 11.2 Azure DevOps Pipeline Access (2 Independent Requirements)

| Capability | What It Checks | How We Provide It |
|---|---|---|
| **Identity & Permissions** | *Can the pipeline authenticate and act?* | Workload Identity Federation (OIDC) + Azure RBAC |
| **Network Connectivity** | *Can the pipeline reach the private endpoint?* | Self-hosted / network-connected agent + routes + DNS + firewall |

*Example:* A Microsoft-hosted agent can have `Contributor` access and **still fail** to reach a private Storage Account or Azure SQL endpoint. `PROD` agents and deployment identities must have appropriately restricted access.

---

## 12. Network Isolation Validation Plan (Future Testing)

Deploying resources does not prove isolation works. During implementation, we will test both **allowed** and **blocked** traffic:

- [ ] `DEV` frontend → `DEV` backend (**Allow**)
- [ ] `UAT` frontend → `UAT` backend (**Allow**)
- [ ] `PROD` ingress → `PROD` backend (**Allow**)
- [ ] `PROD` backend → `PROD` SQL (**Allow**)
- [ ] `DEV` backend → `PROD` SQL (**Deny**)
- [ ] `UAT` workload → `PROD` backend (**Deny**)
- [ ] Internet → `DEV` frontend (**Deny**)
- [ ] Internet → `UAT` frontend (**Deny**)
- [ ] Internet → `PROD` SQL (**Deny**)
- [ ] Internet → `PROD` ingress (**Allow**)
- [ ] Approved agent → required private endpoint (**Allow**)
- [ ] Unauthorized host → management endpoint (**Deny**)
- [ ] Private SQL hostname resolution (**Returns private IP**)
- [ ] Production public database access (**Disabled**)

*Expected outcomes only — no tests have been executed yet.*

**Troubleshooting Tools We Will Learn:**
- **Azure Network Watcher:** IP flow verify, Connection Troubleshoot, effective security rules, effective routes, flow logs.
- **CLI / Linux:** `nslookup`, `curl`, `nc`
- **PowerShell:** `Resolve-DnsName`, `Test-NetConnection`

---

## 13. Enterprise Reference vs. Cost-Optimized ShopEasy Approach

| Component | Enterprise Reference | ShopEasy Approach |
|---|---|---|
| **Separate VNets** | Required | Implement |
| **Separate subnets** | Required | Implement as applicable |
| **NSGs** | Required | Implement |
| **VNet peering** | Required | Implement |
| **Route tables (UDRs)** | As required | Implement and learn |
| **Private Endpoints** | As required | Implement with cost review |
| **Private DNS** | Centralized | Implement |
| **Azure Firewall** | Centralized inspection | Evaluate & temporary lab |
| **VPN Gateway** | Private connectivity | Evaluate & temporary lab |
| **Azure Bastion** | Private VM admin | Evaluate if needed |
| **Network Watcher** | Network troubleshooting | Practical learning |

*We will never compromise production data isolation just to save money. Any omitted enterprise control in the affordable lab must have its risk documented.*

---

## 14. Proposed Architectural Decisions (`HLD04-16`–`HLD04-35`)

*(Builds on `HLD04-01`–`HLD04-15` in [HLD-04 README](./README.md), bringing the HLD-04 total to **35 proposed decisions**.)*

| Decision ID | Proposed Architectural Decision |
|---|---|
| `HLD04-16` | Maintain independent `DEV`, `UAT`, and `PROD` spoke VNets |
| `HLD04-17` | Maintain regional hub networks |
| `HLD04-18` | Maintain non-overlapping network address spaces |
| `HLD04-19` | Use approved hub-to-spoke VNet peering |
| `HLD04-20` | Avoid unnecessary direct cross-environment peering |
| `HLD04-21` | Deny unauthorized spoke-to-spoke communication |
| `HLD04-22` | Separate application tiers through appropriate network boundaries |
| `HLD04-23` | Apply least-privilege NSG rules |
| `HLD04-24` | Review default NSG rule behavior |
| `HLD04-25` | Use controlled routing where required |
| `HLD04-26` | Evaluate centralized firewall inspection |
| `HLD04-27` | Maintain environment-specific Private Endpoint access |
| `HLD04-28` | Disable unnecessary public access to data services |
| `HLD04-29` | Centrally manage Private DNS where appropriate |
| `HLD04-30` | Allow only approved production public ingress |
| `HLD04-31` | Maintain private `DEV` and `UAT` access |
| `HLD04-32` | Provide controlled administrative connectivity |
| `HLD04-33` | Provide secure pipeline network connectivity |
| `HLD04-34` | Validate permitted and prohibited traffic flows |
| `HLD04-35` | Automate network isolation controls using Terraform |

---

## 15. Interactive KT — Architecture Review Question

**Scenario:**  
All three spoke VNets (`DEV`, `UAT`, `PROD`) are peered with the hub. A developer from `DEV` wants to connect directly to the `PROD` database to investigate an application issue.

### Senior DevOps Review Guide

1. **Does hub-to-spoke peering automatically allow `DEV` to communicate with `PROD`?**  
   **No.** Azure VNet peering is **non-transitive** by default—traffic cannot hop `DEV → Hub → PROD` unless a firewall/NVA, transit routes (UDRs), and forwarding are explicitly configured.

2. **If the hub firewall and routes allow communication, does that automatically give the developer database access?**  
   **No.** Network connectivity is only layer 1. The developer still needs **authentication** (Entra ID / database identity) and **authorization** (least-privilege SQL permissions).

3. **Would you approve permanent `DEV`-to-`PROD` database connectivity, or recommend a better approach?**  
   **Never approve permanent `DEV`-to-`PROD` connectivity.** Instead, recommend:
   - First check **centralized logs, Application Insights traces, and metrics** (no DB access needed for most bugs).
   - Reproduce the issue in **`DEV` or `UAT`** using synthetic/sanitized data.
   - If live `PROD` investigation is genuinely required, use **time-bound, read-only, approval-gated access** (e.g., PIM/JIT) from an approved management path—and log/audit every query.
