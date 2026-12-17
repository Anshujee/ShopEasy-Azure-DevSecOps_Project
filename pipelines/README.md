# Azure DevOps Pipelines (`pipelines/`)

- `infrastructure/` — Terraform CI/CD pipelines (9-step plan/review/apply flow + scheduled drift detection)
- `application/` — Container build, security scan, ACR push, and immutable digest promotion (`DEV` → `UAT` → `PROD`)
- `templates/` — Reusable YAML stage, job, and security-scan templates (`AUT-18`)

> Authenticate using Microsoft Entra Workload Identity Federation (`AUT-19`) and enforce approvals on protected Azure DevOps Environments.
