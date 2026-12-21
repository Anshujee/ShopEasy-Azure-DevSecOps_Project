# 2026-12-15 — Day 3: Security, Monitoring, Governance & Platform Automation

**Commits:** `147f41e`, `412ca40`, `75631bd`, `335606a`, `f702dfe`, `e3c24b9`, `fc6650c`  
**Phase:** High-Level Design (`HLD-02` Design Areas 5–8 + `HLD-09`–`HLD-14` Baselines)

## Goal
Complete the remaining 4 Azure Landing Zone design areas, clean up empty HLD folders (renumbering `01`–`08`), and initialize `HLD-09`–`HLD-14`.

## Concepts Covered
- **Design Area 5 — Security (`SEC-01`–`SEC-20`):**
  - **Shared Responsibility Model** (On-prem, IaaS, PaaS, SaaS).
  - **Zero Trust** (Verify explicitly, Least privilege, Assume breach — international airport analogy).
  - **Defense in Depth** (7 layers: Physical → Identity → Perimeter → Network → Compute → Application → Data).
  - **Microsoft Defender for Cloud:** CSPM (posture) vs. CWPP (workload threats), Secure Score, selective paid plans.
  - `NSG` vs. `Azure Firewall` vs. `WAF` comparison; DDoS protection.
  - Data encryption (at rest, in transit, in use), MMK vs. CMK, Key Vault controls, container/AKS security, **DevSecOps** (`SAST`, `DAST`, `SCA`, `IaC scan`, `Secret scan`, `Image scan`, `SBOM`, `Trivy`, `Gitleaks`, `Checkov`), Terraform security, Defender vs. Sentinel (`SIEM`/`SOAR`).
- **Design Area 6 — Management & Observability (`MGT-01`–`MGT-22`):**
  - Hospital management analogy; **Monitoring** (*what*) vs. **Observability** (*why*).
  - **Three Pillars:** Metrics, Logs, Distributed Traces (`REQ-1001` bottleneck example).
  - **Azure Monitor:** Metrics, Log Analytics Workspace (`law-shopeasy-nonprod-cin`, `law-shopeasy-prod-cin`, `law-platform-cin`), **KQL**, Diagnostic Settings, Application Insights + OpenTelemetry, `AMA` & `DCR`, Alerts (`Sev 0`–`Sev 4`) & Action Groups, Service Health vs. Resource Health.
  - **Prometheus, Grafana & PromQL** (metric cardinality warning; self-hosted Helm vs. Azure-managed).
  - `SLI` / `SLO` / `SLA`, Four Golden Signals, incident timeline (`MTTD`/`MTTA`/`MTTR`/`RCA`), Update Manager, telemetry cost optimization.
- **Design Area 7 — Governance (`GOV-01`–`GOV-26`, `POL-01`–`POL-20`):**
  - Residential society analogy; Governance vs. Security vs. Management; 5 CAF governance disciplines.
  - **Azure Policy vs. RBAC** (traffic rules vs. driving license); Policy JSON, definitions, effects (`Audit`, `Deny`, `Append`, `Modify`, `AuditIfNotExists`, `DeployIfNotExists`, `DenyAction`), initiatives, inheritance, exclusions vs. exemptions (`Waiver`/`Mitigated`), remediation tasks, phased 7-step rollout.
  - Resource locks (`CanNotDelete`, `ReadOnly`) vs. Terraform `prevent_destroy`; naming conventions & mandatory tags; Azure budgets (not spending caps); Resource Graph; **Policy as Code**.
- **Design Area 8 — Platform Automation & DevOps (`AUT-01`–`AUT-32`):**
  - Car manufacturing factory analogy; IaC (Terraform), declarative vs. imperative, idempotency.
  - Terraform core, providers, resource vs. data source, lifecycle (`init → fmt → validate → plan → apply → destroy`), modules & AVM.
  - **Terraform state**, Azure Storage remote backend (`use_azuread_auth = true`), Blob lease **state locking**, environment separation, bootstrapping.
  - Git Flow, Azure DevOps Pipelines (CD with manual `PROD` approval), Microsoft-hosted vs. self-hosted agents (private endpoint access), WIF service connections, `terraform plan -out=tfplan`, immutable Docker image promotion (*build once, deploy multiple times*), drift detection (`-detailed-exitcode`), rollback vs. recovery.
- **Repository Cleanup & Baselines:** Removed 8 empty folders, renumbered `01`–`08`, created and enriched `HLD-09`–`HLD-14` (`DNS/Routing`, `App Hosting`, `DB/Storage`, `HA/DR`, `Cost Estimation`, `Final Architecture`).

## Key Takeaways & Next Step
- All **8 Azure Landing Zone Design Areas** are documented and pushed.
- **Next:** Repository alignment, ADRs, and HLD-04 Environment Isolation (`2026-12-17` & `2026-12-20`).
