# ShopEasy — HLD-11: Database and Storage

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Pending detailed design  
**Baseline:** `REQ-08`, `REQ-11`, `REQ-12`, `REQ-14`

---

## 1. Objective

Design secure, resilient, and private data persistence for ShopEasy's relational and unstructured data.

---

## 2. Data Services Architecture

| Service | Purpose | Security & Connectivity Controls |
|---|---|---|
| **Azure SQL Database** | Relational store (Catalog, Orders, Users) | Private Endpoint, public access disabled, Entra ID auth, TDE, automated backups |
| **Azure Blob Storage** | Product images, static assets, backups | Private Endpoint, public blob access disabled, TLS 1.2+, soft delete, versioning |
| **Azure Key Vault** | Secrets, keys, certificates | Separate `DEV`/`UAT`/`PROD` vaults, Azure RBAC, Managed Identity, purge protection (`PROD`) |

---

## 3. Passwordless & Private Access Pattern

- **Authentication:** System/User-assigned **Managed Identities** (no hardcoded connection strings or storage keys).
- **Network:** All data-plane traffic stays on the private VNet via **Private Endpoints** and **Private DNS Zones**.

---

## 4. Official Microsoft References

- [Azure SQL Database overview](https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview)
- [Azure Blob Storage overview](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-overview)
- [Azure Key Vault security](https://learn.microsoft.com/en-us/azure/key-vault/general/security-features)
