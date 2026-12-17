# Operational Runbooks (`runbooks/`)

Actionable procedures required by `HLD-02` Sections 11.12, 12, 16, and `AUT-29`:

- `deployment/` — Pre-flight checklists, release steps, and post-deployment smoke validation
- `rollback/` — Immutable container image rollback and DB compatibility verification
- `terraform-state-recovery/` — Remote backend restoration, blob versioning rollback, and lock troubleshooting
- `incident-management/` — Alert triage, KQL/App Insights investigation, containment, and RCA template
- `disaster-recovery/` — `Central India` → `South India` failover procedures and RPO (30m) / RTO (2h) drill logs
