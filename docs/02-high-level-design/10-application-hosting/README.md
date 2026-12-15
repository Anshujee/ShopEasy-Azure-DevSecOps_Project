# ShopEasy — HLD-10: Application Hosting

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Pending detailed design  
**Baseline:** `REQ-02`, `REQ-03`, `REQ-04`, `REQ-26`

## Objective
Evaluate and select the optimal Azure compute platform for ShopEasy's React frontend, .NET 10 LTS microservices (Catalog API, Order API, Background Worker), and Admin Portal.

## Scope
- Sequential evaluation: **Azure App Service** vs. **Azure Container Apps** vs. **Azure Kubernetes Service (AKS)**
- Containerization with Docker on Linux and **Azure Container Registry (ACR)**
- Autoscaling, health probes (`/health/live`, `/health/ready`), and cost-to-learning trade-offs
