# ShopEasy — HLD-13: Cost Estimation

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Cost guardrails aligned with HLD-02 (17 Dec 2026); SKU-level estimate pending LLD  
**Baseline:** `REQ-26`, `REQ-27`, [HLD-02 Section 14](../02-azure-landing-zone/README.md)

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

## 2. Cost Control Strategies (HLD-02 Section 14)

- **Smallest Practical SKUs & No Always-On Waste:** Start with minimal viable SKUs and avoid unnecessary always-on compute.
- **On-Demand Non-Prod & Scheduling:** Schedule `DEV` and `UAT` compute where suitable, create temporary learning environments only when needed, and clean them up only through an approved cleanup process. **Never destroy production resources for cost savings.**
- **Temporary Labs for Expensive Services:** Deploy Azure Firewall, Application Gateway, VPN Gateway, and AKS only for targeted lab exercises, then tear down.
- **Estimate Before Scaling:** Prepare service-by-service cost estimates before increasing capacity or adding services; include **storage, networking, logs, databases, registries, public IPs, and compute** in all reviews.
- **Telemetry Controls:** 30-day Log Analytics retention, selective diagnostic categories, and Application Insights sampling.
- **Budgets & Alerts:** Azure Cost Management alerts at **USD 50** (~38% of ceiling), **USD 75** (~58% of ceiling — review threshold), and **USD 130** (100% — planned ceiling). *(Alerts notify only; they do **not** automatically stop spending.)*

---

## 3. Official Microsoft References

- [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/)
- [Create and manage Azure budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
