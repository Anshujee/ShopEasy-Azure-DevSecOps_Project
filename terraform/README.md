# Terraform Infrastructure (`terraform/`)

Structured per [HLD-02 Sections 11 & 16](../docs/02-high-level-design/02-azure-landing-zone/README.md).

## Layout

- `bootstrap/` — Dedicated initial remote-state backend provisioning (protected from workload pipelines)
- `platform/governance/` — Management group/subscription Azure Policy & baseline governance
- `platform/networking/` — Central India (`cin`) & South India (`sin`) regional hubs and centralized Private DNS
- `modules/` — Reusable modules (`networking/`, `private-endpoint/`, `key-vault/`, `azure-sql/`, `monitoring/`)
- `environments/` — Isolated environment root configurations (`dev/`, `uat/`, `prod/`, `prod-dr/`)

> **Rules:** Never commit `.tfstate`, `*.tfplan`, or secret `.tfvars` files. Always commit `.terraform.lock.hcl` for root configurations (`AUT-05`, `AUT-31`).
