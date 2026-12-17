# ADR-004: Workload Identity Federation & Least-Privilege IAM

- **Status:** Accepted Architectural Direction (Role matrix pending LLD)
- **Date:** 2026-12-17
- **Baseline References:** [HLD-02 Section 5](../02-high-level-design/02-azure-landing-zone/README.md), `IAM-01`–`IAM-13`, `AUT-19`–`AUT-20`

## Context
CI/CD pipelines and Azure-hosted workloads need secure authentication to Azure without storing long-lived client secrets, passwords, or shared admin credentials in Git or pipeline YAML.

## Decision
Authenticate Azure DevOps Pipelines using Microsoft Entra **Workload Identity Federation (OIDC)** with separate scoped service connections per environment/purpose (`platform`, `dev`, `uat`, `prod`, `prod-dr`), and authenticate Azure workloads using **Managed Identities** with explicit management-plane and data-plane RBAC roles.

## Alternatives Considered
1. **Service Principals with client secrets:** Introduces secret expiration, rotation overhead, and credential leakage risk.
2. **Single shared Owner service connection:** Violates least privilege and allows a non-production pipeline compromise to impact production.

## Consequences & Trade-offs
- **Positive:** Eliminates static pipeline secrets and enforces strict environment isolation.
- **Trade-off:** Requires configuring federated credentials per service connection and managing data-plane RBAC explicitly (e.g., `Key Vault Secrets User`, `Storage Blob Data Contributor`).
