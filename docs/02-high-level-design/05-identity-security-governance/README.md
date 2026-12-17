# ShopEasy — HLD-02 (Design Area 5): Security

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design (Design Area 5: Security; see [Design Areas 1–2 IAM](../02-azure-landing-zone/design-areas-1-2-iam-reference.md) and [Design Area 7 Governance](../07-governance/README.md))  
**Status:** Approved architectural baseline (HLD-02, 17 December 2026); tool selection & thresholds pending LLD  
**Objective:** Design a secure Azure environment following enterprise security best practices.

| Design Area | Status |
|---|---|
| 1. Azure billing and Microsoft Entra tenant | Approved baseline |
| 2. Identity and access management | Approved baseline |
| 3. Management group and subscription organization | Approved baseline |
| 4. Network topology and connectivity | Approved baseline |
| 5. Security | Approved baseline |
| 6. Management | Approved baseline |
| 7. Governance | Approved baseline |
| 8. Platform automation and DevOps | Approved baseline |

---

## 1. Learning Roadmap

| Step | Security Concept |
|---|---|
| 1 | Shared Responsibility Model |
| 2 | Zero Trust security model |
| 3 | Defense in Depth |
| 4 | Cloud security threats |
| 5 | Microsoft Defender for Cloud |
| 6 | CSPM and CWPP |
| 7 | Network security |
| 8 | Data security and encryption |
| 9 | Azure Key Vault |
| 10 | Container and Kubernetes security |
| 11 | DevSecOps and pipeline security |
| 12 | Terraform security |
| 13 | Security monitoring and incident response |
| 14 | ShopEasy security architecture |
| 15 | Architectural decisions |

We will focus on understanding the concepts and making architectural decisions. We will not repeat our previous IAM and networking discussions unnecessarily.

---

## 2. What is Cloud Security?

Cloud security is a combination of technologies, policies, processes, and practices used to protect cloud infrastructure, applications, identities, and data.

Imagine ShopEasy is successfully deployed on Azure. Thousands of customers are visiting the website, creating accounts, placing orders, and providing personal information.

Now imagine any of the following situations:
- Someone steals a production administrator's credentials.
- A developer accidentally commits a database password to GitHub.
- An attacker attempts SQL injection against the application.
- A storage account is accidentally exposed to the internet.
- A Docker image contains a critical vulnerability.
- A Terraform pipeline accidentally deletes production infrastructure.

All these situations represent different types of security risks. Our responsibility is to design controls that prevent, detect, contain, and help recover from such incidents.

---

## 3. Shared Responsibility Model

One of the biggest misconceptions among beginners is that Microsoft is responsible for securing everything deployed on Azure. That is not correct.

Microsoft secures the underlying cloud platform, while customers remain responsible for securing their workloads, identities, data, and configurations. The exact division depends on the service model.

### Cloud Shared Responsibility Model
*How security responsibilities change across service models (`C` = Customer, `M` = Microsoft, `S` = Shared):*

| Responsibility | On-prem | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Data and information | C | C | C | C |
| Identities and users | C | C | C | C |
| Client devices | C | C | C | S |
| Applications | C | C | S | S |
| Network controls | C | C | S | M |
| Operating system | C | C | M | M |
| Physical hosts | C | M | M | M |
| Physical network | C | M | M | M |
| Physical datacenter | C | M | M | M |

*(Simplified responsibility model. Individual Azure services have specific responsibility boundaries.)*

### Real-World ShopEasy Example
Suppose we deploy our backend application on an Azure Linux virtual machine. Microsoft is responsible for the physical server, datacenter, and underlying virtualization infrastructure. We are responsible for operating system updates, installed software, application vulnerabilities, firewall configuration, and access permissions.

Now suppose we use Azure SQL Database instead of installing SQL Server on a VM. Microsoft manages more of the underlying infrastructure, operating system, and database platform maintenance. However, we still need to configure database permissions, private connectivity, and protect our data.

| ShopEasy Service | Our Security Responsibilities Include |
|---|---|
| Azure VM | OS patching, application security, access |
| Azure App Service | Application code, configuration, identity |
| Azure Container Apps | Container images, application configuration |
| AKS | Workloads, Kubernetes access, node maintenance configuration, network policies |
| Azure SQL | Database permissions, connectivity, data protection |
| Azure Storage | Access permissions, data protection, network configuration |

> **Key learning:** Moving to a managed service reduces some operational responsibilities, but it does not eliminate our security responsibilities.

---

## 4. Zero Trust Security Model

Traditional security architectures often assumed that users and applications inside the corporate network could be trusted. Zero Trust removes that assumption. Even if a request originates from an internal network, it must still satisfy appropriate authentication, authorization, and security requirements.

- **Verify explicitly:** Verify identity and relevant security conditions.
- **Least privilege:** Grant only the permissions required.
- **Assume breach:** Limit damage if a component is compromised.

### Real-Life Example
Imagine an international airport. Even after entering the airport building, you cannot directly enter the aircraft. Your ticket, identity, security clearance, and boarding authorization must be verified at different checkpoints. Similarly, accessing the ShopEasy private network does not automatically give someone access to our database or Key Vault.

### How We Will Implement Zero Trust

| Principle | ShopEasy Implementation |
|---|---|
| Verify explicitly | Entra ID, MFA, workload authentication |
| Least privilege | Scoped RBAC and database permissions |
| Assume breach | Network segmentation and environment isolation |
| Protect credentials | Managed identities and workload identity federation |
| Verify continuously | Security monitoring and access reviews |

Our previously discussed IAM architecture already supports several Zero Trust principles.

---

## 5. Defense in Depth

Defense in Depth means protecting an application using multiple independent layers of security rather than depending on a single security control.

```mermaid
flowchart TB
    P["Physical (Microsoft datacenter security)"] --> I["Identity (Entra ID, MFA, RBAC)"]
    I --> Per["Perimeter (WAF, DDoS protection, controlled ingress)"]
    Per --> N["Network (NSGs, firewalls, private endpoints)"]
    N --> C["Compute (Secure containers, patching, hardened configurations)"]
    C --> A["Application (Secure coding, authentication, vulnerability scanning)"]
    A --> D["Data (Encryption, database permissions, backups)"]
```

| Security Layer | ShopEasy Security Control |
|---|---|
| Physical | Microsoft datacenter security |
| Identity | Entra ID, MFA, RBAC |
| Perimeter | WAF, DDoS protection, controlled ingress |
| Network | NSGs, firewalls, private endpoints |
| Compute | Secure containers, patching, hardened configurations |
| Application | Secure coding, authentication, vulnerability scanning |
| Data | Encryption, database permissions, backups |

### Real-World Scenario
Suppose an attacker discovers a vulnerability in the ShopEasy frontend. Even if the frontend is compromised, the attacker should not automatically gain access to the backend, database, storage account, or production administrator credentials. Each layer provides additional protection and helps reduce the potential impact of a breach.

---

## 6. Understanding Common Cloud Security Threats

Before selecting security services, a senior DevOps engineer identifies what needs protection and which threats are relevant. This activity is part of threat modeling.

### Initial ShopEasy Threat Register

| Threat | Potential Impact | Proposed Security Control |
|---|---|---|
| Stolen administrator credentials | Unauthorized infrastructure changes | MFA, least privilege, PIM |
| Exposed secrets | Unauthorized service access | Key Vault, secret scanning |
| Public database exposure | Customer data theft | Private Endpoint, disable public access |
| SQL injection | Database compromise | Parameterized queries, input validation, WAF |
| DDoS attack | Application unavailability | DDoS protection and resilient ingress |
| Vulnerable Docker image | Container compromise | Image scanning and patching |
| Compromised CI/CD pipeline | Malicious production deployment | WIF, branch protection, approvals |
| Accidental resource deletion | Service disruption | Scoped permissions, locks, backups |
| Unauthorized internal traffic | Lateral movement | Network segmentation and filtering |
| Malicious dependency | Software supply chain compromise | Dependency scanning and trusted sources |
| Sensitive data in logs | Information disclosure | Log sanitization and access controls |
| Ransomware or data corruption | Data loss | Protected backups and restore testing |

We will maintain this threat register and update it as our architecture becomes more detailed.

---

## 7. Microsoft Defender for Cloud

**Microsoft Defender for Cloud** is a cloud-native security platform that helps organizations assess security posture, identify vulnerabilities, and protect supported cloud workloads. Think of it as a centralized security inspection and protection system for cloud infrastructure.

- **CSPM:** Identify insecure configurations and improve security posture.
- **CWPP:** Detect threats and protect supported running workloads.

### 7.1 Cloud Security Posture Management (CSPM)
CSPM stands for Cloud Security Posture Management. Its primary purpose is to identify insecure cloud configurations and help organizations improve their security posture. For example, Defender for Cloud may identify that a resource has an insecure configuration, unnecessary public exposure, or missing recommended security controls. It provides recommendations that engineers can investigate and remediate.

**ShopEasy example:** Suppose a developer deploys a storage account without following our approved security configuration. Defender for Cloud may identify the configuration as a security concern, depending on the enabled assessments. We would review the recommendation, modify our Terraform code, and redeploy the corrected configuration.

### 7.2 Cloud Workload Protection Platform (CWPP)
CWPP focuses on protecting supported workloads against security threats (e.g., virtual machines, containers, databases, and storage services).

| CSPM | CWPP |
|---|---|
| Focuses on security posture | Focuses on workload protection |
| Identifies misconfigurations | Detects suspicious activities and threats |
| Provides security recommendations | Generates security alerts |
| Example: Insecure storage configuration | Example: Suspicious database activity |

> **An easy way to remember:** CSPM asks whether our environment is configured securely. CWPP looks for threats against our workloads.

### 7.3 What is Secure Score?
Secure Score is an indicator that helps organizations assess their security posture based on applicable security recommendations.

*(Illustrative Defender for Cloud Secure Score example improvement opportunities: Restrict public access, Remediate vulnerabilities, Improve access controls. Hypothetical example, not the actual ShopEasy security score.)*

A high Secure Score does not guarantee that an environment is completely secure. It is one measurement used alongside security testing, threat modeling, and operational monitoring.

### 7.4 Defender for Cloud Plans

| Capability or Plan | ShopEasy Relevance |
|---|---|
| Foundational CSPM | Baseline security posture assessment |
| Defender CSPM | Advanced posture management and risk analysis |
| Defender for Servers | Virtual machine protection |
| Defender for Containers | Container and Kubernetes protection |
| Defender for Databases | Database security protection |
| Defender for Storage | Storage threat protection |
| Defender for Key Vault | Key Vault threat protection |
| Defender for Resource Manager | Azure management-plane threat detection |

Considering our budget, I recommend using available foundational CSPM capabilities and selectively evaluating paid Defender plans. We will not enable every paid plan across the entire subscription without reviewing its scope and estimated cost.

---

## 8. Network Security Architecture

We have already discussed the individual networking services. Here, we will focus on their security responsibilities.

### Azure Firewall vs. NSG vs. WAF

| Feature | NSG | Azure Firewall | WAF |
|---|---|---|---|
| **Primary purpose** | Network traffic filtering | Centralized traffic inspection | Web application protection |
| **Traffic** | IP, port, protocol | Network and application traffic | HTTP/HTTPS |
| **Typical placement** | Subnet or network interface | Hub network | Web ingress |
| **SQL injection protection** | No | Not its primary purpose | Yes, for supported web requests |
| **Outbound filtering** | Basic network rules | Advanced centralized rules | Not its primary purpose |
| **ShopEasy usage** | Baseline network security | Enterprise reference design | Production web protection candidate |

These services complement each other. They are not direct replacements for one another.

### DDoS Protection
A Distributed Denial of Service attack attempts to overwhelm a service with traffic, making it unavailable to legitimate users. Azure provides baseline infrastructure-level DDoS protection. Additional paid Azure DDoS protection capabilities are available for supported public IP resources. For ShopEasy, we will evaluate additional protection based on the final ingress architecture, risk, and budget.

---

## 9. Data Security and Encryption

Our application data is one of the most valuable assets in ShopEasy. It may include customer information, order history, product details, and business records.

There are three important states of data:
1. **Encryption at rest:** Protects data stored in databases, disks, backups, and storage accounts.
2. **Encryption in transit:** Protects data while it travels between applications, users, and services.
3. **Protection of data in use:** Protects sensitive data during processing using specialized technologies where required.

### 9.1 Encryption at Rest
Azure SQL Database supports Transparent Data Encryption (TDE), which protects database files and associated backups at rest. Azure Storage provides server-side encryption for stored data. However, encryption at rest does not prevent an authorized but compromised application from reading data. Access control remains essential.

### 9.2 Encryption in Transit
We will use HTTPS and appropriate TLS configurations for communication between customers, application components, and supported Azure services. Our baseline will be TLS 1.2 or later, preferring TLS 1.3 where supported.

### 9.3 Microsoft-Managed Keys vs. Customer-Managed Keys

| Microsoft-Managed Keys | Customer-Managed Keys |
|---|---|
| Microsoft manages encryption keys | Customer controls key lifecycle |
| Lower administrative complexity | Greater administrative responsibility |
| Suitable for many workloads | Useful for specific compliance requirements |
| Simpler operational model | Requires rotation, access, and recovery planning |

For ShopEasy v1.0, Microsoft-managed encryption keys will be our default unless an identified requirement justifies customer-managed keys. We will learn customer-managed key configuration through a controlled practical exercise.

---

## 10. Azure Key Vault

Azure Key Vault provides centralized management of secrets, cryptographic keys, and certificates.

| Key Vault Object | Example |
|---|---|
| Secret | Third-party API credential |
| Key | Cryptographic encryption key |
| Certificate | TLS certificate |

### Real-World DevOps Mistake
Suppose a developer writes the following configuration and commits it to Git:
```json
{ "Database": { "Username": "admin", "Password": "ExamplePassword123" } }
```
*(This is an insecure example using a fictional password.)*

Anyone with access to the repository could potentially obtain the credentials. Even deleting the file later might leave the credentials in Git history. Our preferred approach is passwordless authentication wherever supported. Where a secret is unavoidable, we store it securely in Key Vault.

### Proposed Key Vault Security Controls

| Control | ShopEasy Decision |
|---|---|
| Environment isolation | Separate `DEV`, `UAT`, and `PROD` vaults |
| Authorization | Azure RBAC |
| Authentication | Managed identity where supported |
| Network access | Private connectivity |
| Public access | Disabled for private vaults |
| Soft delete | Enabled |
| Purge protection | Enabled for production |
| Secret rotation | Defined for unavoidable credentials |
| Audit logging | Enabled with appropriate retention |
| Hardcoded secrets | Prohibited |

---

## 11. Container and Kubernetes Security

Because ShopEasy is a Docker-based microservices application, container security will be an important part of our project. Security must begin before the container reaches Azure.

### Container Security Lifecycle
1. **Source code:** Scan application code, dependencies, and exposed secrets.
2. **Docker image build:** Use trusted, minimal base images and avoid running as root where possible.
3. **Image scanning:** Identify known operating system and application dependency vulnerabilities.
4. **Azure Container Registry:** Store approved, versioned images with controlled access.
5. **Deployment:** Apply secure workload configurations and restrict unnecessary privileges.
6. **Runtime protection:** Monitor suspicious behavior, patch vulnerabilities, and redeploy updated images.

### Security Tools We Will Learn

| Tool | Purpose |
|---|---|
| Trivy | Container image and configuration vulnerability scanning |
| Gitleaks | Secret detection |
| Checkov | Terraform and infrastructure configuration scanning |
| SonarQube | Static code analysis and code quality |
| OWASP ZAP | Dynamic web application security testing |
| Dependabot | Dependency vulnerability updates when using supported GitHub repositories |
| Microsoft Defender for Containers | Supported cloud container and Kubernetes security capabilities |

We will select a practical combination after evaluating overlapping capabilities, licensing, cost, maintenance, and pipeline compatibility rather than unnecessarily implementing every candidate tool. In LLD, we will define explicit **severity thresholds, exception workflows (with owners and expiry dates), and remediation SLAs**, recognizing that **pipeline checks do not replace Azure Policy or runtime security controls** (defense in depth).

### Kubernetes Security Controls
When we reach our AKS implementation, we will learn the following concepts *(AKS-specific design candidates; final hosting platform remains undecided)*:

| Control | Purpose |
|---|---|
| Private AKS cluster | Restrict Kubernetes API server exposure |
| Kubernetes RBAC | Control Kubernetes resource access |
| Network policies | Restrict pod-to-pod communication |
| Pod Security Standards | Restrict insecure workload configurations |
| Microsoft Entra Workload ID | Passwordless workload authentication |
| Key Vault CSI Driver | Integrate secrets with Kubernetes workloads |
| Resource requests and limits | Reduce resource exhaustion risks |
| Admission controls | Prevent unacceptable workload configurations |
| Image digest pinning | Deploy an identified, immutable image version |
| Node and cluster upgrades | Address platform vulnerabilities |

---

## 12. DevSecOps — Security in CI/CD Pipelines

Traditional software development sometimes treated security testing as a final activity before production deployment. DevSecOps integrates security throughout the software development and delivery lifecycle. This introduces the concept of **Shift Left Security**, which means identifying and resolving security issues earlier.

```mermaid
flowchart LR
    PR["Developer Commit / PR<br/>(Branch protection & peer review)"] --> SAST["Source Code Security<br/>(SAST, dependency & secret scan)"]
    SAST --> TF["Terraform Validation<br/>(Validate, Checkov, policy & plan)"]
    TF --> Build["Build Docker Image<br/>(Trusted base image)"]
    Build --> Scan["Container Scan<br/>(Trivy & vulnerability policy)"]
    Scan --> ACR["Push to ACR<br/>(Versioned artifact)"]
    ACR --> NonProd["Deploy DEV & UAT<br/>(Integration & DAST)"]
    NonProd --> Appr["PROD Approval<br/>(Review findings & plan)"]
    Appr --> Prod["PROD Deployment<br/>(Same artifact, smoke tests & monitoring)"]
```

### Important Security Testing Terminology

| Testing Type | Full Form | Purpose |
|---|---|---|
| SAST | Static Application Security Testing | Analyze source code without running the application |
| DAST | Dynamic Application Security Testing | Test a running application for vulnerabilities |
| SCA | Software Composition Analysis | Identify risks in third-party dependencies |
| IaC scanning | Infrastructure as Code scanning | Detect insecure Terraform configurations |
| Secret scanning | Credential detection | Identify exposed passwords, tokens, and keys |
| Image scanning | Container vulnerability scanning | Identify known vulnerabilities in container images |
| SBOM | Software Bill of Materials | Inventory software components and dependencies |

### 12.1 Practical Pipeline Security Scenario
Suppose our pipeline builds a Docker image and Trivy detects vulnerabilities (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`):
- **CRITICAL detected → Deployment blocked:** Investigate and remediate the critical vulnerability before promotion.

*(Illustrative proposed policy. Real decisions also consider exploitability, exposure, available fixes, and approved exceptions. Passing a vulnerability scan alone does not mean the application is secure.)*

---

## 13. Terraform Security Best Practices

Since Terraform is our infrastructure provisioning tool, we must secure both our Terraform code and its execution environment.

**Example of an insecure Terraform configuration** *(conflicts with our approved private storage architecture)*:
```hcl
resource "azurerm_storage_account" "example" {
  # Other required arguments omitted.
  public_network_access_enabled   = true
  allow_nested_items_to_be_public = true
}
```

**A more appropriate configuration for ShopEasy** *(illustrative security settings; not a complete deployable configuration)*:
```hcl
resource "azurerm_storage_account" "example" {
  # Other required arguments omitted.
  public_network_access_enabled   = false
  allow_nested_items_to_be_public = false
  min_tls_version                 = "TLS1_2"
}
```
We would additionally configure private endpoints, DNS, and appropriate data access permissions.

### Terraform Security Controls

| Security Area | Proposed Approach |
|---|---|
| Terraform state | Secure Azure Storage remote backend |
| State access | Least-privilege permissions |
| State authentication | Microsoft Entra ID and WIF where supported |
| State isolation | Separate environment and platform states |
| Credentials | No hardcoded credentials |
| Code scanning | Checkov or equivalent |
| Provider dependencies | Version constraints and dependency lock file |
| Terraform plan | Review before applying |
| Production apply | Restricted pipeline and manual approval |
| State recovery | Blob versioning and recovery controls |
| Drift detection | Periodic Terraform plan and governance review |

> **Important:** Marking a Terraform variable as `sensitive` hides it from certain output, but does not necessarily prevent the value from being stored in Terraform state. We must treat Terraform state and saved plan files as potentially sensitive artifacts.

---

## 14. Security Monitoring and Incident Response

Preventive security controls are important, but no organization can guarantee that security incidents will never occur. We also need to detect and respond to incidents.

### Microsoft Defender for Cloud vs. Microsoft Sentinel

| Defender for Cloud | Microsoft Sentinel |
|---|---|
| Cloud security posture and workload protection | Centralized security analytics and incident management |
| Security recommendations | Correlation of security events |
| Workload threat alerts | Security incident investigation |
| Cloud resource protection | SIEM and SOAR capabilities |

*(SIEM: Security Information and Event Management. SOAR: Security Orchestration, Automation, and Response.)*

### ShopEasy Incident Response Example
Suppose Defender for Cloud generates an alert indicating suspicious activity against a production database:
1. **Detection:** Receive the security alert.
2. **Investigation:** Review database, identity, and application logs.
3. **Containment:** Restrict compromised access and affected components.
4. **Eradication:** Remove the underlying threat and fix the vulnerability.
5. **Recovery:** Restore normal operations and validate application security.
6. **Lessons learned:** Document the root cause and improve preventive controls.

For ShopEasy, Azure-native logging, Defender for Cloud, and security alerting will form our baseline. Microsoft Sentinel will be evaluated as an enterprise security capability, with practical deployment subject to cost approval.

---

## 15. Proposed ShopEasy Security Architecture — HLD v0.1

Our security architecture will protect six major areas: **identities, software delivery, networks, workloads, data, and operations**. Production DR will follow equivalent security principles.

---

## 16. Enterprise Security vs. Cost-Conscious Implementation

| Security Capability | Practical ShopEasy Approach |
|---|---|
| Azure RBAC | Implement |
| Managed identities | Implement |
| Workload identity federation | Implement |
| NSGs and network segmentation | Implement |
| Encryption | Implement |
| Private Endpoints | Implement required endpoints |
| Azure Key Vault | Implement |
| Foundational CSPM | Implement available capabilities |
| Gitleaks | Implement |
| Trivy | Implement |
| Checkov | Implement |
| Azure Policy | Implement applicable baseline controls |
| Azure Firewall | Controlled practical lab |
| WAF | Evaluate and perform practical deployment |
| Paid Defender plans | Selective evaluation |
| Microsoft Sentinel | Evaluate and perform a controlled lab if affordable |
| Paid DDoS protection | Evaluate |
| PIM | Subject to licensing |
| Customer-managed keys | Controlled practical exercise |

Free or open-source security tools can still incur compute, storage, or pipeline execution costs. We will verify all relevant costs before implementation and clearly document any security gaps in our affordable learning deployment.

---

## 17. Proposed Architectural Decisions

| Decision ID | Architectural Decision |
|---|---|
| `SEC-01` | Adopt Zero Trust security principles |
| `SEC-02` | Implement Defense in Depth |
| `SEC-03` | Maintain a threat register and security risk assessment |
| `SEC-04` | Apply least-privilege access across all environments |
| `SEC-05` | Use available Defender for Cloud foundational CSPM capabilities |
| `SEC-06` | Evaluate paid workload protection plans selectively |
| `SEC-07` | Restrict public access to backend and data services |
| `SEC-08` | Evaluate WAF and additional DDoS protection for production |
| `SEC-09` | Enforce encryption at rest and in transit |
| `SEC-10` | Use Microsoft-managed encryption keys by default |
| `SEC-11` | Maintain environment-specific Key Vaults |
| `SEC-12` | Prohibit hardcoded credentials |
| `SEC-13` | Implement container and dependency vulnerability scanning |
| `SEC-14` | Integrate security testing into Azure DevOps Pipelines |
| `SEC-15` | Implement vulnerability-based deployment gates |
| `SEC-16` | Secure Terraform state, plans, and execution |
| `SEC-17` | Maintain security audit logs and alerts |
| `SEC-18` | Document security incident response procedures |
| `SEC-19` | Apply equivalent security controls to production DR |
| `SEC-20` | Review security costs and residual risks before deployment |

---

## 18. Practical Learning Tracker

*(Future practical exercises; 0/17 completed — no security infrastructure has been deployed or tested yet.)*

- [ ] Defender for Cloud configuration
- [ ] Secure Score and recommendation remediation
- [ ] Azure Key Vault and secret rotation
- [ ] Encryption and customer-managed keys
- [ ] Azure Firewall security lab
- [ ] WAF configuration and testing
- [ ] Container image scanning using Trivy
- [ ] Secret scanning using Gitleaks
- [ ] Terraform scanning using Checkov
- [ ] SAST and dependency scanning
- [ ] DAST using OWASP ZAP
- [ ] AKS workload security
- [ ] Secure Terraform remote state
- [ ] CI/CD security gates
- [ ] Security alert investigation
- [ ] Microsoft Sentinel fundamentals
- [ ] Security incident response exercise

---

## 19. Official Microsoft Learning References

| Topic | Documentation |
|---|---|
| Landing Zone security | [Azure Landing Zone security design area](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/security) |
| Shared responsibility | [Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility) |
| Zero Trust | [Microsoft Zero Trust](https://learn.microsoft.com/en-us/security/zero-trust/) |
| Defender for Cloud | [Defender for Cloud overview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction) |
| Key Vault | [Azure Key Vault overview](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) |
| AKS security | [AKS security concepts](https://learn.microsoft.com/en-us/azure/aks/concepts-security) |
| Microsoft Sentinel | [Microsoft Sentinel overview](https://learn.microsoft.com/en-us/azure/sentinel/overview) |

---

## 20. Project Documentation

Proposed extensions to our existing repository structure:
```text
ShopEasy-Azure-DevOps/
├── docs/
│   ├── 02-high-level-design/
│   │   └── 02-azure-landing-zone/
│   │       └── README.md
│   └── architecture-decisions/
│       └── ADR-005-security-architecture.md
├── security/
│   ├── azure-policy/
│   ├── rbac/
│   ├── threat-model/
│   └── scanning/
└── runbooks/
    └── incident-management/
```

---

## 21. Architectural Decision for Approval

Amar, as your senior DevOps engineer, I recommend adopting **Zero Trust**, **Defense in Depth**, and **DevSecOps** as the three foundational security approaches for ShopEasy.

We will build security into our Terraform modules, application configurations, and Azure DevOps pipelines from the beginning, rather than adding security after deployment.

Our existing Azure security configuration, licenses, policies, actual vulnerabilities, and paid security service costs have not yet been assessed. Those remain implementation prerequisites.
