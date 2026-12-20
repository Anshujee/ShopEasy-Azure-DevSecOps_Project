# ShopEasy — HLD-10: Application Hosting

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Platform selection intentionally open in HLD-02 (17 Dec 2026); evaluation pending LLD  
**Baseline:** `REQ-02`, `REQ-03`, `REQ-04`, `REQ-26`, [HLD-02 Section 13](../02-azure-landing-zone/README.md)

---

## 1. Objective

Evaluate and select the optimal Azure compute platform for ShopEasy's **React frontend**, **.NET 10 LTS microservices** (Catalog API, Order API, Background Worker), and **Admin Portal**.

---

## 2. Sequential Compute Evaluation (`REQ-03` & HLD-02 Section 13)

> **HLD-02 Decision:** AKS, Azure Container Apps (ACA), and Azure App Service remain candidates for comparison and learning. The final ShopEasy hosting platform has **not** been selected in HLD-02. **Any proof of concept (PoC) must have a cost estimate, defined scope, and cleanup plan before deployment.**

### Beginner Analogy (How They Feel Day-to-Day)

| Service | Real-Life Analogy | Best When |
|---|---|---|
| **Azure App Service** | **Renting a furnished apartment** — Azure manages almost everything; you just move your app in | You want the simplest, fastest setup for web apps and APIs |
| **Azure Container Apps (ACA)** | **A modern modular home** — great for microservices and background workers, scales down to zero when idle | You want container/microservices flexibility without managing Kubernetes servers |
| **Azure Kubernetes Service (AKS)** | **Building & running your own apartment complex** — maximum control and enterprise power, more maintenance & cost | You need full Kubernetes features or large multi-team orchestration |

| Criteria | Azure App Service | Azure Container Apps (ACA) | Azure Kubernetes Service (AKS) |
|---|---|---|---|
| **Low-Utilization Monthly Cost** | Low–Medium | Very Low (Scale to zero) | Higher (Node VMs + LB costs) |
| **Operational Complexity** | Low (PaaS) | Low–Medium (Serverless Containers) | High (Managed K8s Control Plane) |
| **Scaling Model** | App Service Plan / autoscale | KEDA event/HTTP scaling | HPA / VPA / Cluster Autoscaler |
| **Private Networking** | Supported (VNet integration + PE) | Supported (Workload Profiles) | Native (Private Cluster + Azure CNI) |
| **Ingress & TLS** | Built-in / Front Door / AppGW | Built-in Envoy / Front Door | Ingress Controller / AppGW / AGIC |
| **Deployment & Rollback** | Slots / container deploy | Revisions & traffic splitting | Helm / manifests / rolling updates |
| **Monitoring & Learning Value** | Foundational | Modern cloud-native | Industry-standard Kubernetes |
| **Production Suitability** | High for web/API tiers | High for microservices & workers | High for full-scale K8s workloads |

---

## 3. Containerization & Registry Strategy

- **Docker on Linux:** All ShopEasy services packaged as minimal, non-root Linux container images.
- **Azure Container Registry (ACR):** Centralized, versioned image storage with **immutable image digests** promoted across `DEV` → `UAT` → `PROD`.
- **Health Probes:** `/health/live` and `/health/ready` endpoints on all APIs.

---

## 4. Official Microsoft References

- [Choose an Azure compute service](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree)
- [Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/container-apps/overview)
- [Azure Kubernetes Service (AKS) overview](https://learn.microsoft.com/en-us/azure/aks/intro-kubernetes)
