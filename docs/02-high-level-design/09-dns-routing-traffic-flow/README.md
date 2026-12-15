# ShopEasy — HLD-09: DNS, Routing, and Traffic Flow

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Pending detailed design  
**Baseline:** `REQ-06`, `REQ-08`, `REQ-11`, `REQ-12`

## Objective
Design end-to-end ingress, egress, east-west routing, and DNS resolution for ShopEasy across `Central India` (Primary) and `South India` (DR).

## Scope
- Global routing & regional failover (Azure Front Door / Traffic Manager evaluation)
- Regional Layer 7 HTTP/HTTPS ingress & WAF (Application Gateway)
- Centralized Private DNS Zones (`privatelink.database.windows.net`, `privatelink.blob.core.windows.net`, `privatelink.vaultcore.azure.net`, `privatelink.azurecr.io`)
- Hub-to-spoke VNet links and User-Defined Routes (UDRs)
