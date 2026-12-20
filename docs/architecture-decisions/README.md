# ShopEasy — Architecture Decision Records (ADRs)

Records significant architectural choices, alternatives evaluated, rationale, and consequences across the ShopEasy Azure & DevSecOps platform (`HLD-02` Section 21 Step 3).

## ADR Index

| ID | Title | Status | Related Baseline |
|---|---|---|---|
| `ADR-001` | [Adopt Hub-and-Spoke Azure Landing Zone Baseline](./ADR-001-azure-landing-zone-baseline.md) | Accepted Direction (LLD pending) | `HLD-02` |
| `ADR-002` | [Hub-and-Spoke Multi-Region Network Topology](./ADR-002-hub-spoke-network-topology.md) | Accepted Direction (LLD pending) | `NET-01`–`NET-18` |
| `ADR-003` | [Terraform Remote State, Boundaries & Bootstrap](./ADR-003-terraform-remote-state-and-bootstrap.md) | Accepted Direction (LLD pending) | `AUT-01`–`AUT-13` |
| `ADR-004` | [Workload Identity Federation & Least-Privilege IAM](./ADR-004-workload-identity-federation-and-iam.md) | Accepted Direction (LLD pending) | `IAM-01`–`IAM-13`, `AUT-19`–`AUT-20` |
| `ADR-005` | [Zero Trust, Defense in Depth & DevSecOps Security Baseline](./ADR-005-security-architecture.md) | Accepted Direction (LLD pending) | `SEC-01`–`SEC-20` |

## ADR Template

```markdown
# ADR-XXX: <Decision Title>

- **Status:** Proposed | Accepted | Superseded
- **Date:** YYYY-MM-DD
- **Baseline References:** REQ-XX / HLD-XX / Decision IDs

## Context
## Decision
## Alternatives Considered
## Consequences & Trade-offs
## Validation / LLD Actions
```
