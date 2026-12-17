# ShopEasy — Low-Level Design (LLD)

**Baseline:** [HLD-02 — Azure Landing Zone Architecture](../02-high-level-design/02-azure-landing-zone/README.md) (Approved 17 Dec 2026)

This directory holds detailed Low-Level Design (LLD) specifications prior to Terraform and pipeline implementation.

## Phase 0 Pre-LLD Inspection & Open Items (`HLD-02` Section 18)

- [ ] **Tenant & Governance:** Inspect existing Microsoft Entra tenant, management group hierarchy, subscriptions, policy assignments/exemptions, region/SKU restrictions, quotas, provider registrations, billing scope, and budget recipients.
- [ ] **Identity & Security:** Complete RBAC role/identity matrix, federated credential scopes, emergency/privileged access, security tool selection & severity gates, and secret/certificate rotation.
- [ ] **Networking:** Approve non-overlapping CIDR ranges, hub/spoke subnets, UDRs/egress inspection, Private DNS Zones, self-hosted/network-connected pipeline agents, and DR failover routing.
- [ ] **Application Platform:** Confirm `.NET 10 LTS` service boundaries, evaluate `App Service` vs. `ACA` vs. `AKS` against the 8 criteria, and define ingress/TLS/ACR lifecycle.
- [ ] **Data & Recovery:** Select Azure SQL tier, capacity, backup redundancy/retention, regional replication/failover, and prove RPO 30 minutes / RTO 2 hours.
- [ ] **Terraform & CI/CD:** Confirm state boundaries, bootstrap procedure, hosted vs. self-hosted agents, YAML templates, saved-plan protection, destructive-change policy, and drift/state recovery tests.
- [ ] **Cost & Operations:** Prepare service-by-service estimate (USD 30–50/month preferred), budgets, DEV/UAT schedules, log retention, alert ownership, and runbooks.
