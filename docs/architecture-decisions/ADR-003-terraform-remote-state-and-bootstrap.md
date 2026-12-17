# ADR-003: Terraform Remote State, Boundaries & Bootstrap

- **Status:** Accepted Architectural Direction (State split pending LLD)
- **Date:** 2026-12-17
- **Baseline References:** [HLD-02 Section 11](../02-high-level-design/02-azure-landing-zone/README.md), `AUT-01`–`AUT-13`, `AUT-31`

## Context
Infrastructure must be repeatable, version-controlled, protected against concurrent writes, and isolated so a `DEV` change cannot corrupt `PROD` or shared hub state.

## Decision
Use Terraform with reusable modules, separate root configurations (`platform/governance`, `platform/networking`, `environments/{dev,uat,prod,prod-dr}`), and an Azure Storage remote backend provisioned by a dedicated `terraform/bootstrap/` process using Entra ID auth (`use_azuread_auth`), state locking, blob versioning, and soft delete.

## Alternatives Considered
1. **Local state or single monolithic state file:** High risk of state loss, credential exposure, and unacceptable blast radius across environments.
2. **Azure Portal / imperative scripts only:** Non-declarative, prone to configuration drift, and hard to audit.

## Consequences & Trade-offs
- **Positive:** Strong blast-radius isolation, safe concurrency via blob leases, and repeatable module reuse.
- **Trade-off:** Bootstrap state must be protected separately, ordinary workload pipelines must not be able to destroy the backend, and saved `tfplan` files must never be committed to Git.
