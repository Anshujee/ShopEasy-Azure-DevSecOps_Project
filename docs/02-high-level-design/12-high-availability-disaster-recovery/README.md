# ShopEasy — HLD-12: High Availability and Disaster Recovery

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Pending detailed design  
**Baseline:** `REQ-06`, `REQ-13`, `REQ-14`

## Objective
Meet ShopEasy's **99% monthly availability** target and **Active-Passive DR** objectives (**RPO: 30 minutes**, **RTO: 2 hours**) across `Central India` (Primary) and `South India` (DR).

## Scope
- Regional failover architecture (Active-Passive)
- Database replication and backup/restore strategy
- Storage geo-redundancy and DR spoke readiness (`10.40.0.0/16`)
- Failover runbooks and DR testing cadence
