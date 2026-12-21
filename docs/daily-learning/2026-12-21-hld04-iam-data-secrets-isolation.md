# 2026-12-21 — Day 5: HLD-04 Identity, Database/Storage & Secrets Isolation (Topics 5–7)

**Commits:** `25d6c25`, `d433bee`, `fe521a5`  
**Phase:** High-Level Design (`HLD-04` Topics 5–7)

## Goal
Complete deep-dive architecture and KT sessions for **Identity & Access Isolation** (`HLD04-36`–`HLD04-60`), **Database & Storage Isolation** (`HLD04-61`–`HLD04-85`), and **Secrets & Configuration Isolation** (`HLD04-86`–`HLD04-125`), bringing HLD-04 to **125 proposed decisions** across **7 of 12 topics**.

## Concepts Covered
- **Topic 5 — Detailed Identity & Access Isolation (`HLD04-36`–`HLD04-60`):**
  - **3-Checkpoint Server Room Analogy:** Network connectivity ≠ Authentication ≠ Authorization.
  - Single Entra tenant with 3 identity categories (Human, Workload, Automation) & **9 proposed Entra security groups** (group-based access: 3 assignments vs. 12 individual assignments).
  - RBAC scope lesson (`Owner` at `DEV` RG denied from deleting `PROD`).
  - Environment-specific managed identities (`id-shopeasy-*-backend-*`), Management Plane vs. Data Plane, WIF/OIDC, **5 isolated Azure DevOps service connections** (`sc-shopeasy-*`).
  - Azure SQL granular permissions (`CREATE USER ... FROM EXTERNAL PROVIDER`, `GRANT SELECT/INSERT/UPDATE` — no `db_owner`), runtime vs. migration identity separation.
  - **PIM (JIT)** temporary production elevation & Terraform dual permission requirements (resource RBAC + backend state container RBAC).
  - **20 planned IAM labs**, 14-item validation checklist, 5-question KT check.
- **Topic 6 — Detailed Database & Storage Isolation (`HLD04-61`–`HLD04-85`):**
  - Structured (Azure SQL) vs. unstructured (Blob Storage) vs. operational (Azure Monitor) data — mobile phone (`P001`–`P003`) example.
  - Library analogy (SQL logical server/DB/table/record); separate logical servers & DBs (`sql-shopeasy-*-cin` / `sqldb-shopeasy-*`); shared company vehicles analogy (**Elastic Pools**).
  - Synthetic vs. sanitized vs. masked data (`TEST-001` sanitization example); Dynamic Data Masking ≠ security boundary for test copies.
  - Warehouse analogy (Storage Account/container/blob); separate app storage accounts (`stshopeasy*cin001`) + separate Terraform backend (`stshopeasytfstate001`); app-mediated private image delivery; SAS tokens don't bypass network restrictions.
  - **Storage Redundancy:** `LRS` (3 copies), `ZRS` (3 across AZs), `GRS` (6, async DR — `PROD` baseline), `GZRS` (6, AZ + async DR), `RA-GRS`/`RA-GZRS`.
  - **Replication ≠ Backup**; Azure SQL **PITR** creates a *new* database (`2:25 PM` vs. `2:30 PM` example); Blob soft delete, versioning, locks vs. data-plane deletes.
  - 6-layer production DB protection (`prevent_destroy`, `CanNotDelete`, approvals, backups, scoped identity, separate lifecycle) & Terraform vs. EF Core schema migrations.
  - **20 planned Data labs**, illustrative \$30/\$50 monthly data budget planner, 7-question KT check.
- **Topic 7 — Detailed Secrets & Configuration Isolation (`HLD04-86`–`HLD04-125`):**
  - CIA Triad (Confidentiality, Integrity, Availability) + 8 core security principles; sensitive vs. non-secret config; 8 credential exposure vectors.
  - **Azure Key Vault** (digital locker analogy): Secrets vs. Keys vs. Certificates; **Encryption vs. Hashing vs. Encoding** (`Base64` is NOT encryption!); `MMK` vs. `CMK`; `HSM` tiers (Standard baseline).
  - RBAC vs. Vault Access Policies (`Key Vault Contributor` cannot read secret values); Private Endpoint + `privatelink.vaultcore.azure.net`; HTTP `401`/`403`/`404`/`429` troubleshooting.
  - Environment-specific vaults (`kv-se-*-cin-001`), same logical secret names, passwordless `.NET` SDK example (`DefaultAzureCredential` + `SecretClient`).
  - Secret versioning (versioned vs. versionless URI), expiration vs. rotation vs. revocation, **6-step zero-downtime rotation** + Event Grid automation, soft delete (7–90 days) & **purge protection** (permanent once enabled).
  - **Azure App Configuration** & feature flags; Docker layers, `.dockerignore`, **BuildKit secret mounts**; React frontend security (never put private secrets in `VITE_*`/`REACT_APP_*`).
  - App Service KV refs, Container Apps secret refs, **AKS Workload Identity + Secrets Store CSI Driver** (`SecretProviderClass`).
  - Azure DevOps `AzureKeyVault@2`, secret masking limits, private-network agent requirement.
  - **Terraform `sensitive = true` does NOT encrypt state**; separate Key Vault infra from secret values; Git leak incident response (revoke/rotate first!); `Gitleaks`, `.gitignore`, commit `.terraform.lock.hcl`.
  - `AzureDiagnostics` KQL query, **STRIDE** threat modeling, in-memory caching for resilience, DR non-auto-sync, Private Endpoint cost insight (~\$21.90 vs. ~\$0.45 ops).
  - **30 planned Security labs**, 12-question security interview assessment.

## Key Takeaways & Next Step
- We have completed **7 of 12 HLD-04 topics** (**125 proposed decisions**) and logged **70 planned hands-on labs** across IAM (20), Data (20), and Secrets (30).
- **Next:** **HLD-04 Topic 8 — Terraform State Isolation**.
