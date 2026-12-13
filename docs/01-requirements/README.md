# ShopEasy — Requirements Baseline (v1.0)

**Date:** 12 December 2026  
**Prepared for:** Amar Yadav  
**Status:** Consolidated stakeholder review (Learning project baseline)

## Key Targets Summary

| Category | Agreed Baseline |
|---|---|
| **Cloud & Regions** | Azure Global — **Central India** (Primary) / **South India** (DR) |
| **Environments** | `DEV`, `UAT`, `PROD` (new hub-and-spoke networks; existing management groups & subscriptions) |
| **Application Stack** | React frontend, .NET 10 LTS backend (Catalog API, Order API, Worker, Admin Portal), Docker on Linux, ACR |
| **Traffic Targets** | 10 average / 50 peak concurrent users; 20 peak requests/sec |
| **Availability & DR** | 99% monthly production availability; RPO 30 minutes; RTO 2 hours; Active-passive DR |
| **Database** | Azure SQL Database (1 GB initial, 5 GB max target), Private Endpoint, public access disabled |
| **Storage** | General-purpose v2 Azure Blob Storage (Hot tier, 1 GB initial, 5 GB planning ceiling), LRS (DEV/UAT), GRS (PROD) |
| **Security** | Microsoft Entra ID, RBAC, Least Privilege, Managed Identities, Key Vault, Workload Identity Federation |
| **Delivery & IaC** | Terraform, Azure DevOps Pipelines, Git Flow (`main`, `develop`, `feature`, `release`, `hotfix`) |
| **Budget** | USD 30–50/month preferred; review at USD 75; USD 130 planned ceiling |

## Requirement Index (REQ-01 to REQ-30)

- **02 Business & Application (`REQ-01`–`REQ-05`):** Greenfield e-commerce app, React + .NET 10 LTS microservices, sequential evaluation of App Service / Container Apps / AKS, 10 avg / 50 peak users (20 RPS), Service Bus / caching / sandbox integrations.
- **03 Azure Foundation & Networking (`REQ-06`–`REQ-10`):** Central India + South India, existing MG/subscription review, hub-and-spoke from scratch, private DEV/UAT, public HTTPS ingress for PROD only, strict environment isolation.
- **04 Data, Availability & Recovery (`REQ-11`–`REQ-15`):** Azure SQL with Private Endpoint, Blob Storage (LRS/GRS), 99% availability (7h 12m/month allowance), RPO 30m / RTO 2h, PITR backups (7d DEV/UAT, 14–30d PROD).
- **05 Identity, Security & Observability (`REQ-16`–`REQ-20`):** Entra ID + Managed Identities, Azure Policy/Defender/NSG/Firewall/WAF evaluation, Key Vault for secrets, Azure Monitor first then Prometheus/Grafana (30-day retention), lightweight alert routing.
- **06 Terraform, Delivery & Validation (`REQ-21`–`REQ-25`):** Terraform with remote Blob state & locking, Git Flow, Azure DevOps Pipelines, rolling/blue-green/canary/recreate strategies, automated unit/integration/E2E/JMeter/DR tests.
- **07 Cost, Governance & Documentation (`REQ-26`–`REQ-30`):** Budget alerts, temporary DEV/UAT/DR labs, enterprise naming (`rg-shopeasy-dev-cin-001`) & mandatory tags (`Application`, `Environment`, `Owner`, `CostCenter`, `ManagedBy`), daily Markdown notes, Azure Boards tracking.
