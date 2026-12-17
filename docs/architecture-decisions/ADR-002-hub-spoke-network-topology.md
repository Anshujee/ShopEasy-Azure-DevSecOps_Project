# ADR-002: Hub-and-Spoke Multi-Region Network Topology

- **Status:** Accepted Architectural Direction (CIDRs & routing pending LLD)
- **Date:** 2026-12-17
- **Baseline References:** [HLD-02 Section 7](../02-high-level-design/02-azure-landing-zone/README.md), `NET-01`–`NET-18`

## Context
ShopEasy requires strict separation between `DEV`, `UAT`, and `PROD`, private access for `DEV`/`UAT` and `PROD` backend/database tiers, public HTTPS ingress only for `PROD` frontend, and Active-Passive DR in `South India`.

## Decision
Adopt a new regional hub-and-spoke topology (`Central India` hub + `DEV`/`UAT`/`PROD` spokes; `South India` DR hub + `PROD DR` spoke) with non-overlapping CIDRs, centralized Private DNS Zones, Private Endpoints for Azure SQL (and evaluated for Key Vault/Storage/ACR), and NSGs/UDRs.

## Alternatives Considered
1. **Single shared VNet:** Weakens cross-environment blast-radius separation and complicates hub firewall/egress learning.
2. **Azure Virtual WAN:** Overkill and higher cost for a single-workload learning project.

## Consequences & Trade-offs
- **Positive:** Enforces non-transitive spoke isolation, centralizes Private DNS, and mirrors enterprise Landing Zones.
- **Trade-off:** Microsoft-hosted CI/CD agents cannot reach Private Endpoints natively; requires network-connected/self-hosted agents for private Terraform/app operations. Expensive hub appliances (Firewall, VPN Gateway) must run as temporary labs to stay within budget.
