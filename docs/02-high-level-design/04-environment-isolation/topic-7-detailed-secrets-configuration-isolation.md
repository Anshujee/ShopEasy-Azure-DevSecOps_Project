# ShopEasy — HLD-04 (Topic 7): Detailed Secrets and Configuration Isolation

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Date:** 21 December 2026  
**Meeting Type:** Detailed Security Architecture and Knowledge Transfer (KT)  
**Phase:** High-Level Design — Environment Isolation and Architecture  
**Version:** 1.0 (Draft for Review)  
**Status:** Proposed design; **40 new decisions (`HLD04-86`–`HLD04-125`)** proposed (**125 total in HLD-04**). No Azure resources deployed or validated yet.  
**Parent Doc:** [HLD-04: Environment Isolation and Architecture](./README.md)  
**Previous Discussion:** [Topic 6 — Detailed Database and Storage Isolation (`HLD04-61`–`HLD04-85`)](./topic-6-detailed-database-storage-isolation.md)

> **Context:** Consider that you have joined a large e-commerce organization similar to Amazon or Flipkart, and this is a senior DevOps engineer security KT. We use realistic enterprise e-commerce scenarios rather than assuming internal architectures.

---

## 1. Today's Detailed Meeting Agenda

| # | Concept |
|---|---|
| 1 | Understanding application security risks |
| 2 | Secrets, configuration, keys, and certificates |
| 3 | How credentials get exposed |
| 4 | Azure Key Vault fundamentals |
| 5 | Encryption and cryptography |
| 6 | Authentication and authorization in Key Vault |
| 7 | Key Vault networking and private endpoints |
| 8 | Environment-specific Key Vault architecture |
| 9 | Managed identity integration |
| 10 | Secret versioning, expiration, and rotation |
| 11 | Soft delete and purge protection |
| 12 | Azure App Configuration |
| 13 | Secure Docker configuration |
| 14 | AKS, App Service, and Container Apps integration |
| 15 | Azure DevOps pipeline security |
| 16 | Terraform secrets and state protection |
| 17 | GitHub secret protection |
| 18 | Monitoring and security incident response |
| 19 | Disaster recovery and cost optimization |
| 20 | ShopEasy architecture and decision register (`HLD04-86`–`HLD04-125`) |

---

## Part 1 — Security Fundamentals

### 2. Why Secrets Management Is So Important
Imagine ShopEasy as a large e-commerce platform with microservices (Customer, Order, Payment, Notification, Inventory, Product) communicating with databases and external APIs. Storing credentials directly in source code (fictional placeholders below) is a severe risk:

```json
{
  "DatabasePassword": "EXAMPLE_PASSWORD",
  "PaymentGatewayKey": "EXAMPLE_PAYMENT_KEY",
  "StorageAccountKey": "EXAMPLE_STORAGE_KEY",
  "EmailApiKey": "EXAMPLE_EMAIL_KEY"
}
```

| Exposed Credential | Potential Business Impact |
|---|---|
| Database password | Customer data exposure or modification |
| Payment gateway key | Unauthorized payment-related operations |
| Storage Account key | Unauthorized file access or deletion |
| Email API key | Fraudulent emails sent to customers |
| Azure deployment credential | Unauthorized infrastructure changes |
| Certificate private key | Potential service impersonation |
| Terraform backend credential | Exposure or modification of infrastructure state |

### 3. Fundamental Principles of Security (CIA Triad & More)
- **Confidentiality:** Only authorized people/apps access data *(e.g., `DEV` engineer cannot read `PROD` customer credentials)*.
- **Integrity:** Data cannot be modified without authorization *(e.g., unauthorized user cannot change product price from ₹50,000 to ₹1)*.
- **Availability:** Authorized users/apps access data when needed *(e.g., payment service retrieves its credential during a major sale)*.

| Principle | Meaning |
|---|---|
| **Least privilege** | Grant only the permissions required |
| **Zero Trust** | Verify every access request |
| **Defense in depth** | Implement multiple security layers |
| **Separation of duties** | Separate development, approval, and deployment responsibilities |
| **Secure by default** | Start with restrictive configurations |
| **Assume breach** | Design to limit damage if one component is compromised |
| **Auditability** | Maintain evidence of important security operations |
| **Fail securely** | Do not bypass authentication when a security dependency fails |

### 4. What Exactly Is a Secret?

| Sensitive Configuration (Protected storage + access control) | Non-Secret Configuration (Config management + integrity) |
|---|---|
| Database passwords | Application name |
| API credentials | Environment name |
| Client secrets | Feature flags |
| Access tokens | Retry count |
| Storage Account keys | Request timeout |
| Certificate private keys | Logging level |

*(Non-secret does **not** necessarily mean public—internal hostnames and identifiers still require proper handling.)*

### 5. How Secrets Accidentally Get Exposed
Credentials can leak across their entire lifecycle:
1. **Source code:** Hardcoded passwords inside app files.
2. **Git history:** Credentials remain in earlier commits after file edits.
3. **Docker images:** Secrets embedded in image layers or build metadata.
4. **CI/CD pipelines:** Credentials printed in build/deployment logs.
5. **Terraform state:** Sensitive attributes stored in state or plan files.
6. **Application logs:** Connection strings, headers, or tokens accidentally logged.
7. **Developer machines:** Unprotected local config files.
8. **Application runtime:** Compromised processes or diagnostic dumps.

---

## Part 2 — Azure Key Vault

### 6. What Is Azure Key Vault?
**Azure Key Vault** is a managed Azure service that acts like a **protected digital locker room** for secrets, cryptographic keys, and certificates—providing Microsoft Entra authentication, Azure RBAC authorization, private networking, encryption at rest, version management, audit logging, soft delete, and purge protection.

### 7. Difference Between Secrets, Keys, and Certificates

| Feature | Secret | Key | Certificate |
|---|---|---|---|
| **Primary purpose** | Credential storage | Cryptography (encrypt/decrypt/sign/verify) | Identity and trust (HTTPS/TLS) |
| **Example** | `payment-gateway-api-key`, `email-provider-api-key`, `sms-provider-api-key`, `external-shipping-api-key` | RSA signing key | HTTPS certificate (`https://www.shopeasy.example`) |
| **Sensitive value retrieval** | Yes | Normally not private key material | Depends on configuration |
| **Supports versions & expiration** | Yes | Yes | Yes |
| **ShopEasy use** | External API credentials | Optional encryption/signing | TLS |

---

## Part 3 — Understanding Encryption

### 8. Encryption Fundamentals
- **Encryption** transforms plaintext (e.g., `Order amount: ₹5,000`) into ciphertext using an algorithm + key; reversible with the authorized key.
- **States of Data:**
  - **At rest:** Stored data (Azure SQL, Blob Storage).
  - **In transit:** Data moving across networks (HTTPS/TLS, encrypted SQL).
  - **In use:** Data being processed (confidential computing where justified).
- **Symmetric vs. Asymmetric:** Symmetric (e.g., `AES`) for bulk encryption; Asymmetric (e.g., `RSA`) for key exchange & digital signatures.

#### Encryption vs. Hashing vs. Encoding

| Concept | Reversible? | Purpose |
|---|---|---|
| **Encryption** | Yes, with appropriate key | Protect confidentiality |
| **Hashing** | Not designed to be reversed | Integrity verification & password storage (use `Argon2id`, `bcrypt`, or `PBKDF2`) |
| **Encoding** | Yes, without secret key | Change data representation |

> **Warning:** **Base64 encoding is NOT encryption!** Anyone can decode `U2hvcEVhc3kxMjM=` back to `ShopEasy123`. This is critical when working with Kubernetes Secrets.

### 9. Microsoft-Managed Keys vs. Customer-Managed Keys (CMK)

| Feature | Microsoft-Managed Keys | Customer-Managed Keys |
|---|---|---|
| **Key management & rotation** | Microsoft | Customer controls lifecycle |
| **Complexity** | Lower | Higher |
| **Operational risk** | Lower management burden | Inaccessible/deleted key can disrupt service |

**ShopEasy Decision:** Use **Microsoft-managed keys** as the cost-conscious baseline, plus a separate CMK lab to learn rotation, permissions, and recovery.

### 10. Hardware Security Modules (HSM) & Key Vault Tiers

| Capability | Key Vault Standard | Key Vault Premium | Managed HSM |
|---|---|---|---|
| **Secrets & Certificates** | Yes | Yes | No |
| **Software-protected keys** | Yes | Yes | No |
| **HSM-protected keys** | No | Yes | Yes |
| **Dedicated single-tenant HSM pool** | No | No | Yes |
| **Typical use** | General app secrets (**ShopEasy baseline**) | Hardware-backed keys | Specialized enterprise crypto |

---

## Part 4 — Azure Key Vault Security Architecture

### 11. Authentication & Access Tokens
Applications authenticate with **Microsoft Entra ID** via **Managed Identity** and receive a short-lived **access token** (never print tokens into logs). Key Vault validates the token (AuthN) and checks permissions (AuthZ).

### 12. Permission Models: Vault Access Policies vs. Azure RBAC

| Feature | Vault Access Policies | Azure RBAC *(ShopEasy Preferred)* |
|---|---|---|
| **Permission mechanism** | Key Vault-specific policies | Azure role assignments |
| **Centralized governance** | More limited | Better integrated |
| **Scope flexibility** | Primarily vault-level | Vault and supported object scopes |
| **Enterprise consistency** | Separate model | Consistent with Azure RBAC |

#### Important Key Vault Roles

| Azure Role | Responsibility |
|---|---|
| `Key Vault Contributor` | Manage vault resource, **not** directly read secret values |
| `Key Vault Reader` | Read object metadata, **not** secret contents |
| `Key Vault Secrets User` | Read secret contents |
| `Key Vault Secrets Officer` | Manage secrets |
| `Key Vault Crypto User` / `Officer` | Use / manage cryptographic keys |
| `Key Vault Certificates Officer` | Manage certificates |
| `Key Vault Administrator` | Broad Key Vault data-plane administration |
| `Key Vault Data Access Administrator` | Manage specified Key Vault data-access role assignments |

### 13. Key Vault Network Security & Private DNS
- **Private Endpoint:** Gives Key Vault a private IP inside our VNet (Key Vault itself is not physically deployed inside the subnet).
- **Private DNS Zone:** `privatelink.vaultcore.azure.net` resolves `kv-se-prod-cin-001.vault.azure.net` to the private IP—keep using the normal hostname in app code, never hardcode the IP.

#### Common Key Vault Troubleshooting

| Error / Symptom | Possible Cause |
|---|---|
| Connection timeout | Network routing or connectivity issue |
| DNS resolves public IP | Private DNS integration problem |
| `HTTP 401` | Authentication or token issue |
| `HTTP 403` | Missing permission or network restriction |
| `HTTP 404` | Incorrect secret name or version |
| `HTTP 429` | Service throttling |
| Secret disabled | Secret lifecycle or configuration issue |

---

## Part 5 — ShopEasy Environment-Specific Key Vault Architecture

### 14. Why Separate Vaults for `DEV`, `UAT`, and `PROD`?
Sharing one vault creates a huge blast radius if a `DEV` identity accidentally gains broad read access.

| Environment | Proposed Vault Name | Region |
|---|---|---|
| `DEV` | `kv-se-dev-cin-001` | Central India |
| `UAT` | `kv-se-uat-cin-001` | Central India |
| `PROD` | `kv-se-prod-cin-001` | Central India |
| `PROD DR` *(conditional)* | `kv-se-prod-sin-001` | South India |
| `Platform` *(conditional)* | `kv-se-plt-cin-001` | Central India |

**Same logical secret name, different values per environment:** `payment-api-key`, `email-api-key`, `shipping-api-key`, `webhook-secret` — keeps application code identical across `DEV`, `UAT`, and `PROD`.

---

## Part 6 — Passwordless Application Authentication

### 15. The Best Secret Is the Secret You Do Not Need
Prefer **Managed Identity / Workload Identity Federation** for Azure SQL, Blob Storage, Key Vault, ACR, and Azure DevOps → Azure. Reserve Key Vault secrets for unavoidable external API credentials.

#### Illustrative `.NET` Key Vault SDK Example
```bash
dotnet add package Azure.Identity
dotnet add package Azure.Security.KeyVault.Secrets
```

```csharp
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;

var vaultUri = new Uri("https://kv-se-dev-cin-001.vault.azure.net/");
var credential = new DefaultAzureCredential();
var client = new SecretClient(vaultUri, credential);

KeyVaultSecret secret = await client.GetSecretAsync("payment-api-key");
// Pass the secret securely to the payment client.
// Never print secret.Value into application logs.
```
*(In production, explicitly control the credential mechanism and intended identity to avoid unintended fallback.)*

---

## Part 7 — Secret Lifecycle Management

### 16. Secret Versioning
- **Version-specific URI:** `https://kv-se-prod-cin-001.vault.azure.net/secrets/payment-api-key/<version-id>`
- **Versionless URI:** `https://kv-se-prod-cin-001.vault.azure.net/secrets/payment-api-key` (normally targets latest, subject to app caching/refresh behavior).

### 17. Expiration vs. Rotation vs. Revocation
- **Expiration:** Metadata indicating intended invalidity *(does **not** auto-rotate or revoke at the external provider)*.
- **Rotation:** Replaces an existing credential with a new one.
- **Revocation:** Invalidates the old credential at its issuing system.

### 18. Zero-Downtime Rotation Workflow & Automation

```mermaid
flowchart LR
    R1["1. Generate new cred<br/><i>(old still valid)</i>"] --> R2["2. Save new version<br/><i>in Key Vault</i>"]
    R2 --> R3["3. Refresh app<br/><i>retrieve new version</i>"]
    R3 --> R4["4. Validate<br/><i>integration tests</i>"]
    R4 --> R5["5. Revoke old cred<br/><i>at provider</i>"]
    R5 --> R6["6. Audit<br/><i>update metadata</i>"]
```

- **Automated Rotation:** `Key Vault` (near-expiry event) → `Event Grid` → `Azure Function / Automation` → External Provider → new `Key Vault` version → `Azure Monitor`.
- **Illustrative ShopEasy lab interval:** 90-day rotation for suitable external credentials (immediate revocation if compromised).

---

## Part 8 — Soft Delete and Purge Protection

- **Soft delete:** Retains deleted vaults/objects for **7–90 days** (configurable at creation) so admins can recover them.
- **Purge protection:** Prevents permanent deletion before retention expires (**cannot be disabled once enabled**).

| Setting | DEV | UAT | PROD |
|---|---|---|---|
| **Soft delete** | Enabled | Enabled | Enabled |
| **Retention** | 7 days proposed | 7 days proposed | 90 days proposed |
| **Purge protection** | Evaluate | Evaluate | **Enabled** |
| **Azure resource lock** | Optional | Evaluate | `CanNotDelete` preferred |
| **Terraform `prevent_destroy`** | Evaluate | Evaluate | Preferred |

---

## Part 9 — Azure App Configuration & Feature Flags

- **Azure App Configuration:** Centralized non-secret settings (timeouts, retry policies, service URLs, **feature flags**) and **Key Vault references**.
- **Externalized Configuration:** Same Docker image deploys to `DEV`, `UAT`, and `PROD`; only config values change.
- **Feature Flags:** Enable/disable features (e.g., new checkout experience, promotional discount) safely—but **never** as a substitute for backend authorization.
- **ShopEasy Initial Decision:** Use environment variables for ordinary config and Key Vault for secrets; evaluate App Configuration stores later.

---

## Part 10 — Docker and Frontend Security

### 25. Docker Image Layers & `.dockerignore`
- **Never** embed secrets via `ENV API_KEY="..."` or broad `COPY . .` — deleting a file in a later layer does **not** remove it from earlier layers.
- Use `.dockerignore` (`.git`, `.env`, `*.pem`, `*.pfx`, `*.key`, `*.tfstate*`, `*.tfvars`, `*.tfplan`, `node_modules`).
- **Build-time secrets:** Use **Docker BuildKit secret mounts**:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22 AS build
WORKDIR /app
COPY package*.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
COPY . .
RUN npm run build
```

```bash
docker build --secret id=npmrc,src="$HOME/.npmrc" -t shopeasy-frontend:1.0 .
```

### 26. React Frontend Security
React runs in the customer's browser—**never** embed private secrets in `VITE_*` or `REACT_APP_*`. Call an authorized backend API that securely retrieves credentials from Key Vault. *(Only publishable client keys belong in frontend code.)*

---

## Part 11 — Azure Application Hosting Integration

- **Azure App Service:** Managed identity + Key Vault reference (`@Microsoft.KeyVault(SecretUri=...)`) + VNet integration (note: references cache values).
- **Azure Container Apps:** Managed identity + secret references (no credentials in image).
- **Kubernetes Secrets (AKS):** Base64 is **not** encryption—never commit real Secret manifests to Git.
- **AKS Workload Identity + Secrets Store CSI Driver:** Service account + OIDC issuer + federated credential + `SecretProviderClass` mounts secrets as files without necessarily creating persistent K8s Secret objects.

---

## Part 12 — Azure DevOps Pipeline Security

- Pipelines are high-value security boundaries: use **WIF**, separate environment service connections, protected approvals, and let the app retrieve runtime secrets via its own managed identity.
- **Retrieving specific test secrets (avoid wildcards):**
```yaml
steps:
  - task: AzureKeyVault@2
    displayName: Retrieve required test credential
    inputs:
      azureSubscription: 'sc-shopeasy-uat'
      KeyVaultName: 'kv-se-uat-cin-001'
      SecretsFilter: 'integration-test-api-key'
      RunAsPreJob: false
```
- **Secret masking limits:** Never run `echo "$PAYMENT_API_KEY"` or pass secrets in CLI args.
- **Private Key Vault & Agents:** Microsoft-hosted agents cannot reach private endpoints even with valid RBAC—use **network-connected / self-hosted agents** rather than enabling public access.

---

## Part 13 — Terraform Secrets and State Security

> **Critical Truth:** `sensitive = true` does **NOT** encrypt values in Terraform state—it only hides them from certain CLI output. Values may still persist in `.tfstate` and saved `.tfplan` files.

- **Preferred Pattern:** Terraform creates the **Key Vault infrastructure** (vault, RBAC, Private Endpoint, DNS, diagnostics, recovery protection); a **separate controlled process** populates and rotates secret values.

```hcl
resource "azurerm_key_vault" "prod" {
  name                          = "kv-se-prod-cin-001"
  location                      = azurerm_resource_group.prod.location
  resource_group_name           = azurerm_resource_group.prod.name
  tenant_id                     = data.azurerm_client_config.current.tenant_id
  sku_name                      = "standard"
  rbac_authorization_enabled    = true
  public_network_access_enabled = false
  soft_delete_retention_days    = 90
  purge_protection_enabled      = true

  lifecycle {
    prevent_destroy = true
  }

  tags = {
    Application = "ShopEasy"
    Environment = "PROD"
    Owner       = "DevOps-Team"
    CostCenter  = "ShopEasy-IT"
    ManagedBy   = "Terraform"
  }
}

resource "azurerm_role_assignment" "prod_secret_reader" {
  scope                = azurerm_key_vault.prod.id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = azurerm_user_assigned_identity.prod_backend.principal_id
}
```
*(Illustrative snippets; verify exact argument names against pinned AzureRM provider version.)*

---

## Part 14 — GitHub & Source Code Security

- **If a secret is committed to Git:** Deleting it in a new commit does **not** remove it from history/clones/logs. **Priority #1–2:** notify owners and **revoke/rotate the credential immediately**, then investigate usage, clean history, check forks/logs, validate recovery, and document root cause.
- **Tools:** `Gitleaks` (`gitleaks git --redact .`), `TruffleHog`, GitHub secret scanning & push protection, `Checkov`, `Trivy`.
- **`.gitignore`:** Ignore `.env`, `*.tfstate*`, `*.tfplan`, `.terraform/`, `*.tfvars` (except `.example`), `*.pem`, `*.pfx`, `*.key`, `appsettings.Local.json`. **Commit `.terraform.lock.hcl`.**

---

## Part 15 — Monitoring & Security Incident Response

Monitor `AuditEvent` in Log Analytics (via Diagnostic Settings) + Azure Activity Log for repeated failed reads, unexpected identities, secret/vault deletions, RBAC changes, public access drift, expiring secrets/certs, and throttling.

```kql
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT"
| where Category == "AuditEvent"
| where TimeGenerated > ago(24h)
| summarize Requests = count() by OperationName, ResultType
| order by Requests desc
```

---

## Part 16 — Threat Modeling (STRIDE)

| Threat | Meaning | ShopEasy Example | Security Control |
|---|---|---|---|
| **S** — Spoofing | Impersonating an identity | Fake service claims to be payment API | Managed identity, TLS |
| **T** — Tampering | Unauthorized modification | Secret changed without approval | RBAC, auditing |
| **R** — Repudiation | Denying an action | Admin denies deleting credential | Audit logs |
| **I** — Information Disclosure | Unauthorized exposure | API key committed to Git | Key Vault, secret scanning |
| **D** — Denial of Service | Unavailability | App cannot retrieve required secrets | Recovery, caching, monitoring |
| **E** — Elevation of Privilege | Excessive permissions | `DEV` identity gains `PROD` admin | Least privilege, access reviews |

---

## Part 17 — Availability, DR & Cost Optimization

- **Resilience:** Never call Key Vault on every incoming customer request—use **in-memory caching**, bounded retries, exponential backoff, and controlled refresh (balanced against revocation needs).
- **DR:** Creating a secondary Key Vault does **not** auto-sync secrets; define provisioning/recovery and validate object backup/restore subscription & geography constraints.
- **Illustrative Monthly Security Cost:** Surrounding **Private Endpoints (~\$21.90 for 3 vaults)** cost far more than **vault operations (~\$0.45)** — total illustrative subtotal **~\$24.35/month** (hypothetical USD; verify in Azure Pricing Calculator).

---

## Part 18 — Final Environment Security Matrix

| Security Component | DEV | UAT | PROD |
|---|---|---|---|
| **Key Vault** | Separate | Separate | Separate |
| **Managed identity** | `DEV`-specific | `UAT`-specific | `PROD`-specific |
| **Vault authorization** | RBAC | RBAC | RBAC |
| **Public network access** | Disabled | Disabled | Disabled |
| **Private endpoint** | Required | Required | Required |
| **External credentials** | Sandbox | Test | Live |
| **Soft delete** | Enabled | Enabled | Enabled |
| **Purge protection** | Evaluate | Evaluate | Enabled |
| **Secret scanning & Federation** | Required | Required | Required |
| **Regional recovery** | Not required | Not required | Required |

---

## Part 19 — Hands-On Security Labs Tracker (0/30 Completed)

- **Phase A — Key Vault Fundamentals (6):** Create vault, fictional secret, secrets/keys/certs, `Reader` vs `Secrets User`, mgmt vs data plane, managed identity.
- **Phase B — Network & Lifecycle (7):** Private endpoint, Private DNS, disable public access, secret versions, rotation, soft delete/recovery, purge protection & locks.
- **Phase C — App & Container Security (7):** `.NET` SDK, App Configuration, feature flag, Docker BuildKit secret mount, App Service KV ref, Container Apps secret ref, AKS WIF + CSI driver.
- **Phase D — DevSecOps & Ops (10):** ADO WIF, pipeline secret retrieval, private-network agent, Gitleaks, inspect TF sensitive state, Terraform KV module, audit logging, KQL/alerts, credential leak incident simulation, DR recovery dependencies.

---

## Part 20 — Proposed Architectural Decisions (`HLD04-86`–`HLD04-125`)

| Decision ID | Architectural Decision |
|---|---|
| `HLD04-86` | Apply confidentiality, integrity, and availability principles |
| `HLD04-87` | Classify sensitive and non-sensitive configuration |
| `HLD04-88` | Prohibit hardcoded production credentials |
| `HLD04-89` | Use Azure Key Vault for required application secrets |
| `HLD04-90` | Maintain environment-specific Key Vaults |
| `HLD04-91` | Evaluate service-specific vaults for sensitive workloads |
| `HLD04-92` | Prefer Key Vault Standard initially |
| `HLD04-93` | Evaluate Premium and HSM capabilities where justified |
| `HLD04-94` | Use Microsoft-managed encryption keys as the initial baseline |
| `HLD04-95` | Perform a customer-managed key learning exercise |
| `HLD04-96` | Prefer Azure RBAC authorization for Key Vault |
| `HLD04-97` | Separate vault management and secret-access permissions |
| `HLD04-98` | Apply least-privilege Key Vault roles |
| `HLD04-99` | Disable public Key Vault network access |
| `HLD04-100` | Use private endpoints and private DNS |
| `HLD04-101` | Prefer passwordless managed identity authentication |
| `HLD04-102` | Avoid unnecessary Azure service credentials |
| `HLD04-103` | Maintain separate environment-specific external credentials |
| `HLD04-104` | Implement controlled secret version management |
| `HLD04-105` | Define credential rotation and revocation procedures |
| `HLD04-106` | Monitor secret and certificate expiration |
| `HLD04-107` | Evaluate automated secret rotation |
| `HLD04-108` | Enable soft delete and appropriate retention |
| `HLD04-109` | Enable production purge protection |
| `HLD04-110` | Protect critical vaults against unintended destruction |
| `HLD04-111` | Separate ordinary configuration from secrets |
| `HLD04-112` | Evaluate Azure App Configuration and feature flags |
| `HLD04-113` | Externalize environment-specific configuration |
| `HLD04-114` | Prohibit private secrets in React frontend bundles |
| `HLD04-115` | Prohibit runtime secrets in Docker image layers |
| `HLD04-116` | Use protected build-time secret mechanisms |
| `HLD04-117` | Evaluate hosting-specific Key Vault integrations |
| `HLD04-118` | Use federated and scoped Azure DevOps identities |
| `HLD04-119` | Minimize pipeline access to runtime credentials |
| `HLD04-120` | Protect Terraform state and sensitive plan files |
| `HLD04-121` | Separate secret-value provisioning from IaC where practical |
| `HLD04-122` | Implement repository secret scanning |
| `HLD04-123` | Monitor and audit security-relevant operations |
| `HLD04-124` | Document credential leakage response and recovery |
| `HLD04-125` | Validate secrets architecture, DR, and cost before production |

---

## Interactive Security Knowledge Assessment (12 Questions & Answers)

1. **Does Terraform `sensitive = true` encrypt the value inside Terraform state?** → **No.**
2. **Can `Key Vault Contributor` directly retrieve secret values solely because of that role?** → **No.**
3. **What should an Azure-hosted application preferably use to authenticate to Azure SQL?** → **Managed identity and Entra authentication.**
4. **Does Base64 encoding protect Kubernetes Secrets through encryption?** → **No.**
5. **A production API key was committed to Git. What is the priority?** → **Revoke or rotate the exposed credential.**
6. **What does purge protection prevent?** → **Premature permanent deletion of protected soft-deleted objects.**
7. **Can a private payment API credential be safely embedded in a React JavaScript bundle?** → **No.**
8. **Does creating a new Key Vault secret version automatically revoke the old external credential?** → **No.**
9. **Can an agent without private network connectivity access a private-only Key Vault simply because it has RBAC permission?** → **No.**
10. **Where should non-sensitive feature flags normally be managed?** → **Application configuration service or controlled configuration.**
11. **Does creating an independent secondary Key Vault automatically synchronize all secrets?** → **No.**
12. **Should an application deployment pipeline automatically receive access to every production secret?** → **No.**

---

## HLD-04 Progress Review & Official References

- **HLD-04 topic discussions completed:** **7 of 12** (~58%) — **125 decisions (`HLD04-01`–`HLD04-125`)** proposed pending final approval.
- **Next topic:** **Topic 8 — Terraform State Isolation**.

| Concept | Documentation |
|---|---|
| Key Vault fundamentals | [Azure Key Vault overview](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) |
| Key Vault security | [Security recommendations](https://learn.microsoft.com/en-us/azure/key-vault/general/security-features) |
| RBAC | [Key Vault RBAC guide](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide) |
| Private connectivity | [Key Vault Private Link](https://learn.microsoft.com/en-us/azure/key-vault/general/private-link-service) |
| Recovery protection | [Soft delete overview](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview) |
| Application configuration | [Azure App Configuration](https://learn.microsoft.com/en-us/azure/azure-app-configuration/overview) |
| App Service | [Key Vault references](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references) |
| AKS | [Secrets Store CSI Driver](https://learn.microsoft.com/en-us/azure/aks/csi-secrets-store-driver) |
| Terraform | [Managing sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) |
| Docker | [Docker build secrets](https://docs.docker.com/build/building/secrets/) |
