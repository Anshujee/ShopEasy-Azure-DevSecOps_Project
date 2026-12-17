# ADR-001: Adopt Hub-and-Spoke Azure Landing Zone Baseline

- **Status:** Accepted Architectural Direction (LLD validation pending)
- **Date:** 2026-12-17
- **Baseline References:** [HLD-02](../02-high-level-design/02-azure-landing-zone/README.md), `RO-01`–`RO-13`

## Context
ShopEasy is a greenfield React + `.NET 10 LTS` e-commerce workload deploying into an existing Microsoft Entra tenant with existing management groups and subscriptions, within a personally funded USD 30–50/month preferred budget.

## Decision
Reuse the existing Microsoft Entra tenant, management group hierarchy, and subscriptions (subject to Phase 0 inspection) while extending them with a governed Application Landing Zone and shared Platform networking/monitoring foundations across `Central India` (Primary) and `South India` (DR).

## Alternatives Considered
1. **Create a new Entra tenant / enterprise MG tree from scratch:** Unnecessary administrative duplication and violates reuse guidance.
2. **Deploy all resources into a single flat Resource Group / VM:** Creates a single point of failure, violates environment isolation (`REQ-09`, `REQ-10`), and misses enterprise Landing Zone patterns.

## Consequences & Trade-offs
- **Positive:** Clear blast-radius boundaries (`DEV`, `UAT`, `PROD`, `PROD DR`), inherited Azure Policy compliance, and enterprise-realistic structure.
- **Trade-off:** Requires Phase 0 inspection of inherited policies, quotas, and permissions before writing environment Terraform roots.
