# 2026-12-14 — Day 2: Management Groups, Subscriptions & Hub-and-Spoke Networking

**Commits:** `8a25c90`, `aa8e5c7`, `5a96c7f`  
**Phase:** High-Level Design (`HLD-02` Design Areas 3–4)

## Goal
Design ShopEasy's Azure resource organization (`RO-01`–`RO-13`) and multi-region network topology (`NET-01`–`NET-18`).

## Concepts Covered
- **Design Area 3 — Resource Organization (`RO-01`–`RO-13`):**
  - Enterprise hierarchy: `Tenant Root MG → Platform (Connectivity, Management, Identity), Landing Zones (Corp vs. Online), Sandbox, Decommissioned`.
  - Management groups are **governance boundaries**, not network boundaries; 100-subscription Policy inheritance example.
  - Subscriptions reduce **blast radius** (accidental `DEV`/`UAT`/`PROD` deletion example).
  - Three subscription strategies: Enterprise (5–6), **Balanced (3 — Platform, Non-PROD, PROD)** *(recommended)*, Cost-conscious learning (1).
  - Resource group naming convention (`rg-shopeasy-prod-app-cin`) and lifecycle grouping; RG location stores metadata only.
  - Azure Policy inheritance & troubleshooting `RequestDisallowedByPolicy`.
  - 7-step **Subscription Vending** workflow (conceptual for ShopEasy).
- **Design Area 4 — Network Topology & Connectivity (`NET-01`–`NET-18`):**
  - Office building analogy for VNet, subnets, Private IP, NSG, Firewall, VNet Peering, Route Tables, DNS, and Private Endpoint.
  - CIDR & Azure's **5 reserved IPv4 addresses** per subnet (`/24` = 251 usable IPs).
  - Topologies: Single VNet, Mesh, **Hub-and-Spoke** *(approved)*, Virtual WAN.
  - **Hub-and-Spoke Deep Dive:** 20-application centralization benefit, SPOF/bottleneck trade-off, **non-transitive VNet Peering**, UDR/Firewall routing for spoke-to-spoke traffic.
  - Networking services matrix: `NSG`, `ASG`, `Azure Firewall`, `UDR`, `NAT Gateway`, `VPN Gateway`, `ExpressRoute`, `Bastion`, `Load Balancer`, `Application Gateway`, `WAF`, `Front Door`, `Traffic Manager`, `Private Endpoint`, `Private DNS Zone`.
  - Traffic flows: Ingress, Egress, East-West, Administrative.
  - **Service Endpoints vs. Private Endpoints** + Private DNS resolution (`sql-shopeasy-prod.database.windows.net` → `privatelink.database.windows.net` → `10.10.3.4`).
  - Planned 6 VNets: Central India Hub (`10.0.0.0/16`), South India Hub (`10.1.0.0/16`), `DEV` (`10.10.0.0/16`), `UAT` (`10.20.0.0/16`), `PROD` (`10.30.0.0/16`), `PROD DR` (`10.40.0.0/16`).

## Key Takeaways & Next Step
- Creating separate subnets does **not** automatically block traffic; VNet peering is **non-transitive**; creating a Private Endpoint does **not** auto-disable public access.
- **Next:** Security, Management/Observability, Governance & Platform Automation (`2026-12-15`).
