# ShopEasy — HLD-02 (Design Area 4): Network Topology and Connectivity

**Date:** 14 December 2026 (Aligned with HLD-02 Baseline, 17 December 2026)  
**Version:** 1.1  
**Status:** Approved architectural baseline (part of HLD-02); LLD and CIDR validation pending  
**Baseline:** Approved ShopEasy Requirements v1.0 (`REQ-01`–`REQ-30`), HLD-01 (WAF), and [HLD-02 (Azure Landing Zone Architecture)](../02-azure-landing-zone/README.md)

---

## 1. Objective

Design a **secure, scalable, isolated, and cost-conscious** Azure network infrastructure for **ShopEasy**.

This document covers high-level architectural decisions. HLD-05 and HLD-06 will expand the network and DNS design, while Low-Level Design (LLD) and implementation will cover exact configurations, commands, Terraform code, and troubleshooting.

---

## 2. Learning Roadmap

| Step | Networking Concept |
|---|---|
| 1 | Azure Virtual Network (VNet) |
| 2 | IP addressing, CIDR, and subnets |
| 3 | Azure network topology options |
| 4 | Hub-and-spoke architecture |
| 5 | Virtual Network Peering |
| 6 | Network Security Groups (NSGs) |
| 7 | Application Security Groups (ASGs) |
| 8 | Route tables and User-Defined Routes (UDRs) |
| 9 | Azure Firewall and NAT Gateway |
| 10 | VPN Gateway and ExpressRoute |
| 11 | Private Endpoints and Service Endpoints |
| 12 | Azure DNS and Private DNS Zones |
| 13 | Azure Load Balancer and Application Gateway |
| 14 | Azure Front Door and Traffic Manager |
| 15 | Ingress, egress, and east-west traffic |
| 16 | Multi-region network architecture |
| 17 | ShopEasy network design and decisions |

---

## 3. Why Do We Need a Network Architecture?

ShopEasy consists of:
- React frontend
- .NET backend microservices
- Azure SQL Database
- Azure Blob Storage
- Azure Container Registry (ACR)
- Azure Key Vault
- Monitoring infrastructure

Not every component should be accessible from the internet. Our network architecture determines **which** components can communicate, **how** they communicate, **which** connections are permitted, and **how** we prevent unauthorized access.

---

## 4. What is an Azure Virtual Network (VNet)?

An **Azure Virtual Network (VNet)** is a logically isolated private network in Azure where supported resources can communicate securely.

**Real-Life Example (Office Building Analogy):**

| Real-Life Example | Azure Networking Concept |
|---|---|
| Office building | Virtual Network (VNet) |
| Individual departments | Subnets |
| Employee desk address | Private IP address |
| Security guards | Network Security Groups (NSGs) |
| Central security checkpoint | Azure Firewall |
| Roads between buildings | VNet Peering |
| Directions to destinations | Route tables (UDRs) |
| Telephone directory | DNS |
| Private entrance to a service | Private Endpoint |

---

## 5. Subnets, CIDR, and IP Addressing

A **subnet** is a smaller network segment within a VNet. Dividing a VNet into subnets separates workloads by technical requirements and security boundaries.

> **Important:** Creating separate subnets does **not** automatically block communication between them. You must use NSGs and routing controls to enforce isolation.

### CIDR & Azure IP Reservation
- **CIDR (Classless Inter-Domain Routing)** defines the size and address range of a network (e.g., `/24` = 256 total IPs).
- **Azure reserves 5 IP addresses** in every IPv4 subnet (network address, default gateway, 2 for Azure DNS, and broadcast address). Thus, a `/24` subnet has **251 usable IPs**.
- For ShopEasy, exact IP calculations will account for Kubernetes/container scaling, private endpoints, future expansion, and disaster recovery.

---

## 6. Azure Network Topology Options

| Architecture | Complexity | Typical Use Case |
|---|---|---|
| **Single VNet** | Low | Small applications and labs |
| **Mesh** | Increases with network count | Small interconnected networks |
| **Hub-and-spoke** | Medium | Enterprise Landing Zones (**Approved for ShopEasy**) |
| **Azure Virtual WAN** | Managed, requires planning | Large global enterprise connectivity |

---

## 7. Deep Dive: Hub-and-Spoke Architecture

### 7.1 What is a Hub?
A **hub** is a central VNet that provides shared networking, security, and connectivity services for all connected workloads. Candidate hub services include:
- **Azure Firewall** (centralized traffic inspection & egress filtering)
- **VPN Gateway / ExpressRoute Gateway** (hybrid/admin connectivity)
- **Azure Bastion** (secure RDP/SSH without public IPs)
- **Azure DNS Private Resolver** (centralized DNS resolution)

*(These are candidate services, not mandatory components of every hub—we select them based on requirements and budget.)*

### 7.2 What is a Spoke?
A **spoke** is a VNet dedicated to a specific workload, application, or environment. For ShopEasy, we have separate spoke VNets for `DEV`, `UAT`, and `PROD` in Central India, plus a `PROD DR` spoke in South India.

```mermaid
flowchart TB
    subgraph Hub["Hub VNet (Platform Subscription - Central India)"]
        FW["Azure Firewall / NVA"]
        VPN["VPN Gateway"]
        DNS["Centralized Private DNS"]
    end

    DEV["DEV Spoke VNet<br/>(Non-PROD)"] <-->|"VNet Peering"| Hub
    UAT["UAT Spoke VNet<br/>(Non-PROD)"] <-->|"VNet Peering"| Hub
    PROD["PROD Spoke VNet<br/>(PROD)"] <-->|"VNet Peering"| Hub
```

### 7.3 Why Enterprises Prefer Hub-and-Spoke
- **Cost & Operational Efficiency:** Instead of deploying 20 firewalls and 20 VPN gateways for 20 apps, shared services are centralized in the hub.
- **Blast Radius & Isolation:** Each environment (`DEV`, `UAT`, `PROD`) lives in its own spoke VNet.
- **Centralized Governance:** Security teams can inspect all egress and cross-spoke traffic at a single choke point.
- **Trade-off (SPOF & Bottleneck Risk):** Because spokes depend on the hub, the hub must be designed carefully so it does not become a single point of failure or bandwidth bottleneck.

### 7.4 VNet Peering & Non-Transitivity
**VNet Peering** connects two VNets over Microsoft's private backbone network.
- **Critical Rule — Peering is Non-Transitive:** If `DEV` is peered to `Hub`, and `PROD` is peered to `Hub`, **`DEV` cannot automatically talk to `PROD`**.
- To allow spoke-to-spoke traffic (if ever needed), you must explicitly route it through a **User-Defined Route (UDR)** pointing to an **Azure Firewall / NVA** in the hub, or create direct peering. For ShopEasy, our principle is to **restrict unnecessary cross-environment communication**.

---

## 8. Azure Networking Services & Responsibilities

| Azure Service | Primary Responsibility | ShopEasy Example |
|---|---|---|
| **NSG** | Network-level traffic filtering | Restrict unnecessary subnet traffic |
| **ASG** | Group supported VM NICs for NSG rules | Group frontend or backend VMs in a lab |
| **Azure Firewall** | Centralized traffic inspection & filtering | Control approved outbound destinations |
| **Route Table / UDR** | Control network traffic paths | Route selected traffic through a firewall |
| **NAT Gateway** | Scalable outbound internet connectivity | Provide predictable outbound public IPs |
| **VPN Gateway** | Encrypted connectivity over the internet | Connect an administrator or corporate network |
| **ExpressRoute** | Private connectivity through a provider | Enterprise datacenter connectivity |
| **Azure Bastion** | Secure RDP/SSH without public IPs | Administer lab VMs securely |
| **Azure Load Balancer** | Layer 4 TCP/UDP load balancing | Distribute network traffic |
| **Application Gateway** | Regional Layer 7 HTTP/HTTPS routing | Route web requests to application backends |
| **Web Application Firewall (WAF)** | Protect web apps from common attacks | Protect ShopEasy HTTP endpoints |
| **Azure Front Door** | Global HTTP/HTTPS routing & acceleration | Route customers between regions |
| **Traffic Manager** | DNS-based traffic distribution | Regional endpoint failover |
| **Private Endpoint** | Private IP connectivity to PaaS services | Access Azure SQL privately |
| **Private DNS Zone** | Private hostname resolution | Resolve SQL and Key Vault private addresses |

*(We will not deploy every service permanently to stay within our \$30–\$50/month budget.)*

---

## 9. Network Traffic Flows

| Traffic Type | Meaning | Real-World ShopEasy Example |
|---|---|---|
| **Ingress** | Incoming traffic | Customer opens ShopEasy |
| **Egress** | Outgoing traffic | Backend connects to an external payment API |
| **East-west** | Internal workload traffic | Backend connects to another microservice |
| **Administrative** | Management connectivity | DevOps engineer accesses private resources |

---

## 10. Private Endpoints vs. Service Endpoints & Private DNS

| Feature | Service Endpoint | Private Endpoint |
|---|---|---|
| **Destination address** | Service's public endpoint | Private IP in a VNet |
| **Access restriction** | Authorized subnet & service config | Private Link connection & service controls |
| **Private DNS configuration** | Generally not required | Usually required |
| **Additional endpoint cost** | Generally none | Applicable endpoint and data charges |
| **ShopEasy preference** | Learning and comparison | **Required for Azure SQL** (and evaluated for Blob, Key Vault, ACR) |

> **Important:** Creating a Private Endpoint does **not** automatically disable public access to the service; public network access must be disabled separately. Furthermore, **a Private Endpoint alone does not guarantee DNS or network connectivity**, and **a Microsoft-hosted CI/CD agent does not automatically reach a Private Endpoint—RBAC alone does not solve DNS or network reachability.**

### Environment Access Model (HLD-02 Section 2.1)

| Tier / Environment | Approved Access Direction |
|---|---|
| `DEV` | Private only |
| `UAT` | Private only |
| `PROD` frontend | Approved public HTTPS entry point |
| `PROD` backend | Private (behind approved frontend/routing; never directly exposed without review) |
| `PROD` database | Private only (Private Endpoint + public network access disabled) |

### Why Private DNS is Critical
Applications connect using hostnames (e.g., `sql-shopeasy-prod.database.windows.net`), not hardcoded IPs:

```mermaid
flowchart LR
    App["Backend App"] -->|"1. Resolve hostname"| DNS["Azure Private DNS Zone<br/>(privatelink.database.windows.net)"]
    DNS -->|"2. Returns Private IP (10.10.3.4)"| App
    App -->|"3. Private traffic"| PE["Private Endpoint<br/>(Azure SQL)"]
```

Incorrect DNS configuration is the #1 reason Private Endpoint connectivity fails.

---

## 11. Proposed ShopEasy Multi-Region Network Architecture (HLD v0.1)

```mermaid
flowchart TB
    subgraph CIN["Central India (Primary - Active)"]
        HubCIN["Primary Hub VNet<br/>10.0.0.0/16 (Platform)"]
        DEV["DEV Spoke<br/>10.10.0.0/16 (Non-PROD)"]
        UAT["UAT Spoke<br/>10.20.0.0/16 (Non-PROD)"]
        PROD["PROD Spoke<br/>10.30.0.0/16 (PROD)"]
        DEV <--> HubCIN
        UAT <--> HubCIN
        PROD <--> HubCIN
    end

    subgraph SIN["South India (DR - Passive)"]
        HubSIN["Secondary Hub VNet<br/>10.1.0.0/16 (Platform)"]
        PRODDR["PROD DR Spoke<br/>10.40.0.0/16 (PROD)"]
        PRODDR <--> HubSIN
    end

    HubCIN <-.->|"Candidate Inter-Region Connectivity"| HubSIN
    PROD -.->|"Active-Passive Replication / Failover"| PRODDR
```

- **Total Planned VNets:** 6 (2 Regional Hubs + 4 Workload Spokes)
- **Proposed IP Address Plan (Illustrative, Pending Assessment):**
  - Central India Hub: `10.0.0.0/16`
  - South India Hub: `10.1.0.0/16`
  - `DEV` Spoke: `10.10.0.0/16`
  - `UAT` Spoke: `10.20.0.0/16`
  - `PROD` Spoke: `10.30.0.0/16`
  - `PROD DR` Spoke: `10.40.0.0/16`

*(Allocating a larger private VNet address space does not increase Azure consumption charges, but good IPAM prevents conflicts and exhaustion.)*

### 11.1 LLD Networking Validation Checklist (HLD-02 Section 7)
- Non-overlapping regional and spoke CIDR ranges and hub/spoke subnet sizing.
- NSGs, route tables (UDRs), and required hub firewall/egress inspection.
- Hub-to-spoke peering and cross-region connectivity (`Central India` ↔ `South India`).
- Centralized Private DNS resolution and VNet links.
- Public ingress protection (WAF) and TLS termination for `PROD` frontend.
- Private connectivity to Azure SQL, Key Vault, Storage, and ACR.
- Administrative (VPN/Bastion) and self-hosted/network-connected pipeline-agent connectivity.
- Network diagnostics, Network Watcher, and NSG flow logging.
- DR traffic routing and DNS failover testing.

---

## 12. Enterprise Reference vs. Practical Learning Approach

| Component | Enterprise Reference | Practical Learning Approach |
|---|---|---|
| **VNets and subnets** | Regional hubs and spokes | Implement |
| **VNet Peering** | Controlled regional connectivity | Implement as needed |
| **NSGs** | Network security controls | Implement |
| **Route tables** | Centralized traffic routing | Implement and test |
| **Private DNS** | Centralized private resolution | Implement |
| **Private Endpoints** | Private PaaS connectivity | Implement required endpoints |
| **Azure Firewall** | Centralized traffic inspection | Temporary practical lab |
| **VPN Gateway** | Secure administrative connectivity | Evaluate and perform controlled lab |
| **ExpressRoute** | Dedicated enterprise connectivity | Conceptual learning |
| **Azure Bastion** | Secure VM administration | Evaluate suitable lab option |
| **Application Gateway** | Regional HTTP routing and WAF | Temporary deployment for learning |
| **Azure Front Door** | Global application routing | Evaluate and test |
| **NAT Gateway** | Controlled outbound connectivity | Temporary lab or deploy if justified |
| **Virtual WAN** | Large-scale managed connectivity | Conceptual comparison |

---

## 13. Proposed ShopEasy Network Architectural Decisions

| Decision ID | Proposed Decision |
|---|---|
| `NET-01` | Adopt regional hub-and-spoke topology |
| `NET-02` | Maintain primary hub in Central India |
| `NET-03` | Maintain secondary hub design in South India |
| `NET-04` | Separate `DEV`, `UAT`, and `PROD` spoke VNets |
| `NET-05` | Maintain a separate `PROD` disaster recovery spoke |
| `NET-06` | Use non-overlapping private IP address ranges |
| `NET-07` | Use VNet Peering for approved connectivity |
| `NET-08` | Restrict unnecessary cross-environment communication |
| `NET-09` | Keep `DEV` and `UAT` application access private |
| `NET-10` | Expose only approved `PROD` HTTPS entry points |
| `NET-11` | Use Private Endpoints for required PaaS services |
| `NET-12` | Design centralized Private DNS architecture |
| `NET-13` | Apply appropriate NSGs and routing controls |
| `NET-14` | Evaluate centralized firewall and outbound security |
| `NET-15` | Evaluate VPN-based administrative connectivity |
| `NET-16` | Evaluate global traffic routing and regional failover |
| `NET-17` | Provision network infrastructure through Terraform |
| `NET-18` | Validate networking costs before provisioning |

---

## 14. Official Microsoft Learning References

- [Network topology and connectivity](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/network-topology-and-connectivity)
- [Azure hub-and-spoke reference architecture](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke)
- [Azure Virtual Network overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Virtual Network Peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Azure Private Endpoint](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)
- [Private Endpoint DNS configuration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)
