# ADR-005: Zero Trust, Defense in Depth & DevSecOps Security Baseline

- **Status:** Accepted Architectural Direction (Tool thresholds pending LLD)
- **Date:** 2026-12-17
- **Baseline References:** [HLD-02 Section 8](../02-high-level-design/02-azure-landing-zone/README.md), [Design Area 5](../02-high-level-design/05-identity-security-governance/README.md), `SEC-01`–`SEC-20`

## Context
ShopEasy handles customer and order data and exposes a public `PROD` frontend while operating within a tight learning budget. Security must protect identities, code, containers, IaC, networks, and data without duplicating costly tools unnecessarily.

## Decision
Adopt **Zero Trust** and **Defense in Depth** across all layers, integrating shift-left DevSecOps checks (`Gitleaks`, `TFLint`, `Checkov`, `Trivy`, code/dependency scanning) into Azure DevOps Pipelines, enforcing `Azure Policy` guardrails, isolating data via `Private Endpoints` and `Key Vault`, and relying on Microsoft Defender for Cloud foundational CSPM while evaluating paid plans selectively.

## Alternatives Considered
1. **Post-deployment manual security checks only:** Detects issues too late and risks exposing secrets or misconfigured resources.
2. **Deploying every paid Defender/Sentinel/commercial tool permanently:** Exceeds the USD 30–50/month learning budget.

## Consequences & Trade-offs
- **Positive:** Prevents common misconfigurations and secret leaks before apply/deploy while keeping recurring costs low.
- **Trade-off:** LLD must define exact severity gates, time-bound exception workflows (owner + expiry), and document any residual gaps between the enterprise reference and cost-optimized learning setup.
