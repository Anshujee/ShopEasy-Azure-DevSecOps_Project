# ShopEasy — HLD-10: Application Hosting

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Pending detailed design  
**Baseline:** `REQ-02`, `REQ-03`, `REQ-04`, `REQ-26`

---

## 1. Objective

Evaluate and select the optimal Azure compute platform for ShopEasy's **React frontend**, **.NET 10 LTS microservices** (Catalog API, Order API, Background Worker), and **Admin Portal**.

---

## 2. Sequential Compute Evaluation (`REQ-03`)

| Criteria | Azure App Service | Azure Container Apps (ACA) | Azure Kubernetes Service (AKS) |
|---|---|---|---|
| **Operational Complexity** | Low (PaaS) | Low–Medium (Serverless Containers) | High (Managed K8s Control Plane) |
| **Microservices & Worker Fit** | Good | Excellent (KEDA scaling) | Excellent (Full K8s ecosystem) |
| **VNet / Private Endpoint Integration** | Supported (Basic/Standard+) | Supported (Workload Profiles) | Native (Private Cluster + CNI) |
| **Cost for Learning Budget (\$30–\$50)** | Low–Medium | Very Low (Scale to zero) | Higher (Node VMs + LB costs) |
| **DevOps Learning Value** | Foundational | Modern cloud-native | Industry-standard Kubernetes |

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
