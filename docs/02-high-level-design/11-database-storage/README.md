# ShopEasy — HLD-11: Database and Storage

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Baseline direction aligned with HLD-02 (17 Dec 2026); SKU/tier & DR validation pending LLD  
**Baseline:** `REQ-08`, `REQ-11`, `REQ-12`, `REQ-14`, [HLD-02 Section 12](../02-azure-landing-zone/README.md)

---

## 1. Objective

Design secure, resilient, and private data persistence for ShopEasy's relational and unstructured data.

---

## 2. Data Services Architecture

| Service | Purpose | Security & Connectivity Controls |
|---|---|---|
| **Azure SQL Database** | Relational store (Catalog, Orders, Users) | Private Endpoint, public access disabled, Entra ID auth, TDE, automated backups |
| **Azure Blob Storage** | Product images, static assets, backups | Private Endpoint, public blob access disabled, TLS 1.2+, soft delete, versioning |
| **Azure Key Vault** | Secrets, keys, certificates | Separate `DEV`/`UAT`/`PROD` vaults, Azure RBAC, Managed Identity, soft delete, purge protection (`PROD`) |

### 2.1 Environment Data & Backup Retention (`REQ-15`)

| Environment | Allowed Data | Backup Retention | Storage Redundancy |
|---|---|---|---|
| **DEV** | Synthetic fake data only | Short (7 days) | `LRS` (lowest cost) |
| **UAT** | Representative sanitized data | Short (7 days) | `LRS` (lowest cost) |
| **PROD** | Real customer data (PII) | Longer (14–30 days) | `GRS` / Geo-replication to `South India` |

### 2.2 Plain-English Key Terms

| Term | Simple Meaning |
|---|---|
| **TDE (Transparent Data Encryption)** | Automatically encrypts Azure SQL data on disk ("at rest") so stolen storage files can't be read |
| **PITR (Point-in-Time Restore)** | Lets you rewind a database back to a specific minute (e.g., 5 minutes before an accidental delete) |
| **Soft Delete** | Acts like a Recycle Bin for deleted blobs or Key Vault secrets so you can recover them for a limited time |
| **Purge Protection** | Stops even an admin from permanently wiping a Key Vault secret before its retention period expires |
| **LRS vs. GRS** | `LRS` keeps 3 copies in **one** region (not DR); `GRS` replicates copies to a **paired region** (`South India`) |

---

## 3. Sizing, Redundancy & DR Guardrails (HLD-02 Section 12)

- **Azure SQL Capacity:** ~1 GB initial data size with an initial growth ceiling of ~5 GB; service tier, backup redundancy, and geo-replication/failover will be selected in LLD to meet **RPO 30 minutes** and **RTO 2 hours**.
- **LRS Warning:** A low-cost **LRS** redundancy option applies only to local storage redundancy and **must not be treated as a finalized Azure SQL DR design**—it does not provide regional database disaster recovery. The lowest-cost option is not acceptable if it cannot meet recovery objectives.
- **Authentication:** System/User-assigned **Managed Identities** (no hardcoded connection strings or storage keys).
- **Network:** All data-plane traffic stays on the private VNet via **Private Endpoints** (`public_network_access_enabled = false`) and **Private DNS Zones**.

---

## 4. Official Microsoft References

- [Azure SQL Database overview](https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview)
- [Azure Blob Storage overview](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-overview)
- [Azure Key Vault security](https://learn.microsoft.com/en-us/azure/key-vault/general/security-features)
