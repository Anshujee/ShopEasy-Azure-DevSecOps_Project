# ShopEasy — HLD-12: High Availability and Disaster Recovery

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Objectives aligned with HLD-02 (17 Dec 2026); DR design & recovery drills pending LLD  
**Baseline:** `REQ-06`, `REQ-13`, `REQ-14`, [HLD-02 Section 12](../02-azure-landing-zone/README.md)

---

## 1. Objective

Meet ShopEasy's **99% monthly availability** target (max 7h 12m downtime/30 days) and **Active-Passive DR** objectives:
- **RPO (Recovery Point Objective):** 30 minutes
- **RTO (Recovery Time Objective):** 2 hours

---

## 2. Active-Passive Regional Architecture

```mermaid
flowchart LR
    CIN["Central India (Primary - Active)<br/>PROD Spoke (illustrative CIDR TBD in LLD)<br/>App + Azure SQL + Storage"] -.->|"Geo-Replication / Backups<br/>(RPO <= 30m)"| SIN["South India (DR - Passive)<br/>PROD DR Spoke (illustrative CIDR TBD in LLD)<br/>Standby App + Replica"]
```

*Note: Exact VNet CIDR ranges are **not** finalized yet and will be approved in LLD.*

---

## 3. Component-Level Resilience

| Component | High Availability (In-Region) | Disaster Recovery (Cross-Region) |
|---|---|---|
| **Compute** | Multiple instances + health probes | Standby deployment in `South India` via Terraform/CI-CD |
| **Azure SQL** | Built-in PaaS HA + automated backups | Active geo-replication / failover group to `South India` |
| **Blob Storage** | LRS / ZRS | GRS / RA-GRS to `South India` |
| **Monitoring** | Central India LAW | Secondary-region monitoring/alerting resilience |

> **Important (HLD-02 Sections 2.2 & 12):** 99% availability, RPO 30 minutes, and RTO 2 hours are **business objectives, not proven guarantees** until tested. LRS storage redundancy alone does not provide regional database DR.

## 3.1 LLD DR Specification Requirements (HLD-02 Section 12)
Before production deployment, LLD and runbooks must specify and test:
- Primary (`Central India`) and secondary (`South India`) service placement, supported availability zones, and degraded-mode behavior.
- Azure SQL replication/failover tier, backup redundancy, and retention (evaluated against RPO/RTO—not lowest cost alone).
- Application container image (ACR) and configuration availability in DR.
- Network, Private DNS, and traffic failover behavior.
- Key Vault, secrets, TLS certificates, and Managed Identity dependencies in South India.
- Recovery ownership, step-by-step runbooks (`runbooks/disaster-recovery/`), drill schedule, and how RPO and RTO are measured.

---

## 4. Official Microsoft References

- [Azure SQL business continuity](https://learn.microsoft.com/en-us/azure/azure-sql/database/business-continuity-high-availability-disaster-recovery-hadr-overview)
- [Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
