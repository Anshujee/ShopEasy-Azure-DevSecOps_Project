# ShopEasy — HLD-11: Database and Storage

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Pending detailed design  
**Baseline:** `REQ-08`, `REQ-11`, `REQ-12`, `REQ-14`

## Objective
Design secure, resilient, and private data persistence for ShopEasy's relational and unstructured data.

## Scope
- **Azure SQL Database:** Tier selection, Private Endpoint, Entra ID authentication, TDE, and backups
- **Azure Blob Storage:** Product media/assets, Private Endpoint, TLS 1.2+, and lifecycle management
- **Azure Key Vault:** Environment-isolated vaults (`DEV`, `UAT`, `PROD`) with RBAC and Managed Identities
