# ShopEasy — HLD-13: Cost Estimation

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Pending detailed design  
**Baseline:** `REQ-26`

---

## 1. Objective

Validate that the proposed ShopEasy architecture operates within the approved personal learning budget.

| Budget Tier | Monthly Target (USD) |
|---|---|
| **Preferred Operating Range** | \$30 – \$50 |
| **Review Threshold** | \$75 |
| **Maximum Ceiling** | \$130 |

*(Planning targets, not automatic Azure spending caps.)*

---

## 2. Cost Control Strategies

- **On-Demand Non-Prod:** Deploy `DEV` and `UAT` on-demand via Terraform and destroy/deallocate when not actively learning.
- **Temporary Labs for Expensive Services:** Deploy Azure Firewall, Application Gateway, VPN Gateway, and AKS only for targeted lab exercises, then tear down.
- **Telemetry Controls:** 30-day Log Analytics retention, selective diagnostic categories, and Application Insights sampling.
- **Budgets & Alerts:** Azure Cost Management budgets at 50%, 80%, and 100% thresholds.

---

## 3. Official Microsoft References

- [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/)
- [Create and manage Azure budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
