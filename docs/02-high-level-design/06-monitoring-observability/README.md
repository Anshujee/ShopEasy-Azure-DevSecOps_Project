# ShopEasy — HLD-02 (Design Area 6): Management

**Project:** ShopEasy — Production-Grade Azure Infrastructure  
**Phase:** High-Level Design  
**Status:** Approved architectural baseline (HLD-02, 17 December 2026); alert routing & retention pending LLD  
**Objective:** Design a centralized monitoring, observability, and operational management architecture.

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

| Step | Concept |
|---|---|
| 1 | Cloud operational management |
| 2 | Monitoring vs. observability |
| 3 | Metrics, logs, and traces |
| 4 | Azure Monitor |
| 5 | Log Analytics Workspace |
| 6 | Kusto Query Language (KQL) |
| 7 | Diagnostic settings |
| 8 | Application Insights |
| 9 | Azure Monitor Agent and Data Collection Rules |
| 10 | Azure alerts and action groups |
| 11 | Azure Service Health and Resource Health |
| 12 | Prometheus |
| 13 | Grafana |
| 14 | PromQL |
| 15 | SLI, SLO, and SLA |
| 16 | Incident and operational management |
| 17 | Patch management and automation |
| 18 | Centralized ShopEasy management architecture |
| 19 | Cost optimization |
| 20 | Architectural decisions |

---

## 2. What is Cloud Operational Management?

Cloud operational management is the continuous process of monitoring, maintaining, troubleshooting, and improving cloud infrastructure and applications.

### Real-Life Example (Hospital Management Analogy)
Constructing a hospital is only the first step; afterward, someone must continuously monitor electricity, water supply, equipment, emergency systems, and maintenance activities. Similarly, deploying Azure infrastructure using Terraform is only one part of a DevOps engineer's responsibility.

| Hospital Management | Azure Operational Management |
|---|---|
| CCTV cameras | Monitoring and logging |
| Emergency alarms | Azure Monitor Alerts |
| Equipment health checks | Resource Health |
| Maintenance team | Operations team |
| Emergency procedures | Incident response runbooks |
| Equipment servicing | Patch management |
| Central control room | Monitoring dashboards |
| Emergency backup generator | Disaster recovery |

For ShopEasy, our management architecture must monitor seven core categories (HLD-02 Section 9):
- **Infrastructure health & capacity:** Is compute/platform healthy and within capacity?
- **Network connectivity, DNS & endpoint failures:** Are Private Endpoints, Private DNS, and routes resolving properly (`Network Watcher` / diagnostics)?
- **Application request rate, latency & failures:** Why is an endpoint responding slowly or returning errors?
- **Database availability, performance, storage & connections:** Is Azure SQL healthy and within DTU/vCore/storage limits?
- **Security events & policy findings:** Are Defender for Cloud alerts or policy violations occurring?
- **Pipeline & deployment outcomes:** Did the latest Terraform or container deployment introduce an issue?
- **Budget consumption & unexpected resource growth:** Are ingestion, compute, or storage costs trending above our USD 30–50 target?

*(LLD will define alert severity and routing, support ownership, log retention, diagnostic settings, health checks, incident response, backup/restore monitoring, and access reviews.)*

---

## 3. Monitoring vs. Observability

- **Monitoring** tells us *that* something is wrong.
- **Observability** helps us understand *why* something is wrong by examining the signals produced by a system.

### ShopEasy Production Scenario
Suppose a customer complains that placing an order takes too much time (normal response time: `250 ms`; current response time: `4,500 ms`):
- **Monitoring result:** Application response time has increased.
- **Observability result:** Investigation identifies a slow database query as the likely cause.

| Monitoring | Observability |
|---|---|
| Detects known problems | Helps investigate known and unknown problems |
| Uses predefined measurements and alerts | Correlates metrics, logs, and traces |
| Answers *what* happened | Helps answer *why* it happened |
| Example: CPU utilization is high | Example: A specific API operation is causing high CPU |

Our ShopEasy architecture will support both monitoring and observability.

---

## 4. Three Pillars of Observability

1. **Metrics:** Numerical measurements over time (e.g., CPU, memory, request count, response time, error rate, database connections, container restart count). Useful for dashboards, alerting, capacity planning, and autoscaling.
2. **Logs:** Detailed records of events occurring within a system.
   ```text
   2026-12-15 10:30:01 INFO  Order request received
   2026-12-15 10:30:02 INFO  Inventory validation started
   2026-12-15 10:30:03 INFO  Inventory validation successful
   2026-12-15 10:30:04 ERROR Database connection timeout
   2026-12-15 10:30:04 ERROR Order creation failed
   ```
   *(Application logs should use structured logging and correlation identifiers while avoiding passwords, access tokens, and sensitive customer information.)*
3. **Traces (Distributed Tracing):** Follows a single customer request across microservices.

```mermaid
flowchart LR
    FE["Frontend (4,500 ms)"] -->|"REQ-1001"| API["Order API (4,300 ms)"]
    API --> Inv["Inventory Service (300 ms)"]
    API --> SQL["Azure SQL Query (3,700 ms) — Bottleneck"]
```

*(Illustrative nested request timings; parent and child durations overlap and should not be added together.)*

---

## 5. Azure Monitor

**Azure Monitor** is Microsoft's centralized monitoring platform for collecting, analyzing, and acting on telemetry from applications and infrastructure.

```mermaid
flowchart LR
    Src["Azure Resources, Apps & VMs"] -->|"Metrics, Logs & Traces"| AM["Azure Monitor<br/>(Metrics, LAW, App Insights)"]
    AM -->|"Analyze"| Vis["Workbooks & Grafana"]
    AM -->|"Evaluate"| Alerts["Azure Monitor Alerts"]
    Alerts -->|"Notify / Automate"| AG["Action Groups"]
```

| Component | Responsibility |
|---|---|
| **Azure Monitor Metrics** | Numerical time-series measurements |
| **Azure Monitor Logs** | Log collection and analysis |
| **Log Analytics Workspace** | Centralized log storage and query environment |
| **Application Insights** | Application performance monitoring |
| **Azure Monitor Alerts** | Detect conditions requiring attention |
| **Action Groups** | Notify teams or trigger actions |
| **Azure Monitor Workbooks** | Interactive monitoring reports |
| **Container Insights** | Container and Kubernetes monitoring |
| **Managed Prometheus** | Managed Prometheus metrics collection and querying |

---

## 6. Log Analytics Workspace (LAW)

A **Log Analytics Workspace** stores and analyzes log data collected from Azure resources, applications, and other supported sources. Instead of 50 resources storing logs separately, logs are collected centrally and queried together.

### Proposed ShopEasy Workspace Strategy

| Workspace | Purpose |
|---|---|
| `law-shopeasy-nonprod-cin` | `DEV` and `UAT` logs |
| `law-shopeasy-prod-cin` | Production logs |
| `law-platform-cin` | Shared platform and networking logs |
| Secondary-region workspace | Evaluate for production DR resilience |

*(Proposed names and counts; platform and nonproduction may be consolidated if justified by cost and governance.)*

---

## 7. Kusto Query Language (KQL)

**KQL** is used to query and analyze telemetry in Azure Monitor Logs.

**Example 1 — Identify failed Azure operations:**
```kql
AzureActivity
| where TimeGenerated > ago(24h)
| where ActivityStatusValue == "Failure"
| project TimeGenerated, OperationNameValue, Caller, ResourceGroup
| order by TimeGenerated desc
```

**Example 2 — Identify failed application requests:**
```kql
AppRequests
| where TimeGenerated > ago(1h)
| where Success == false
| summarize FailedRequests = count() by Name, ResultCode
| order by FailedRequests desc
```

**Example 3 — Calculate application response time:**
```kql
AppRequests
| where TimeGenerated > ago(1h)
| summarize AverageResponseTime = avg(DurationMs), P95ResponseTime = percentile(DurationMs, 95) by bin(TimeGenerated, 5m)
```

---

## 8. Azure Diagnostic Settings

Creating an Azure resource (e.g., Key Vault) does **not** automatically send its resource logs to Log Analytics—**Diagnostic Settings** must be configured to route supported log and metric categories to Log Analytics, Storage Account (archival), or Event Hubs (streaming).

| Azure Resource | Telemetry to Evaluate |
|---|---|
| Azure SQL | Auditing, errors, and performance |
| Key Vault | Audit events |
| Storage Account | Relevant Blob service operations |
| Azure Firewall | Network and application rules |
| Application Gateway | Access and WAF logs |
| AKS | Selected control-plane logs |
| Azure Container Registry | Login and repository events |
| Azure subscriptions | Azure Activity Log |

*(We will select useful log categories rather than blindly enabling every category, to avoid unnecessary ingestion costs.)*

---

## 9. Application Insights

**Application Insights** is an APM capability of Azure Monitor that monitors:
- Request monitoring (`GET /products`, `GET /cart`, `POST /orders`, `POST /login`)
- Response time, failed requests (HTTP 500s), and `.NET` exceptions
- Dependency monitoring (Azure SQL & external APIs)
- Application Map, availability testing, and distributed tracing

**ShopEasy Instrumentation Strategy:** React frontend uses browser telemetry instrumentation; `.NET` backend uses Application Insights or **Azure Monitor OpenTelemetry** instrumentation, with sampling configured to control volume and prevent sensitive data from entering logs.

---

## 10. Azure Monitor Agent (AMA) and Data Collection Rules (DCR)

| Technology | Primary Responsibility |
|---|---|
| **Diagnostic settings** | Route supported resource telemetry |
| **Azure Monitor Agent (AMA)** | Collect supported guest operating system telemetry |
| **Data Collection Rules (DCR)** | Define collection and processing configuration |
| **Application Insights** | Collect application performance telemetry |
| **Prometheus** | Collect time-series metrics |

---

## 11. Azure Alerts and Action Groups

- **Alert Rule:** Defines the condition that triggers an alert (e.g., CPU > 80% for 5 minutes).
- **Action Group:** Defines what happens when triggered (notifications or automation).

### Proposed ShopEasy Alert Rules

| Monitoring Condition | Initial Threshold | Severity |
|---|---|---|
| Production availability | Repeated failed health checks | Critical (`Sev 0`) |
| API error rate | Above 5% with sufficient requests | High (`Sev 1`) |
| API response time | P95 above 2 seconds | High (`Sev 1`) |
| Compute CPU | Above 80% for 5 minutes | Warning (`Sev 2`) |
| Compute memory | Above 85% | Warning (`Sev 2`) |
| SQL utilization | Above 80% | Warning (`Sev 2`) |
| Container restarts | Repeated unexpected restarts | High (`Sev 1`) |
| Database connectivity | Repeated connection failures | High (`Sev 1`) |
| Certificate expiration | Less than 30 days | Warning (`Sev 2`) |
| Azure Service Health | Relevant production outage | High (`Sev 1`) |
| Azure budget | Approved cost thresholds | Warning (`Sev 2`) |

*(Azure Monitor supports `Sev 0` Critical through `Sev 4` Verbose. Thresholds will be tuned after load testing.)*

---

## 12. Azure Service Health vs. Resource Health

| Service | Purpose | Example |
|---|---|---|
| **Azure Status** | Public overview of broad Azure service incidents | Regional Azure outage |
| **Azure Service Health** | Personalized information about relevant Azure service issues | Central India incident affecting our subscription |
| **Azure Resource Health** | Health information for supported individual resources | A specific VM becomes unavailable |

---

## 13. Prometheus, Grafana, and PromQL

### 13.1 Prometheus
An open-source time-series monitoring and alerting system widely used in Kubernetes/cloud-native environments. It scrapes HTTP `/metrics` endpoints (e.g., `http://order-service:8080/metrics`) using **Prometheus server**, **Exporters**, **Scrape targets**, **PromQL**, **Alertmanager**, and **Service discovery**.

> **Metric Cardinality Warning:** Avoid using unbounded values like unique customer IDs or order IDs as Prometheus metric labels, as high cardinality consumes excessive memory and storage.

### 13.2 Grafana
A visualization platform connecting to Prometheus, Azure Monitor, and other data sources for centralized dashboards.

### 13.3 PromQL Examples

**Requests per second:**
```promql
sum(rate(http_requests_total[5m]))
```

**HTTP 5xx error percentage:**
```promql
100 * sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))
```

**P95 request latency:**
```promql
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

---

## 14. Azure-Native Monitoring vs. Prometheus and Grafana

| Monitoring Requirement | Preferred Technology |
|---|---|
| Azure resource health | Azure Monitor |
| Subscription activity | Azure Activity Log |
| Centralized log analysis | Log Analytics and KQL |
| Application traces | Application Insights |
| Kubernetes metrics | Prometheus |
| Application custom metrics | Prometheus where appropriate |
| Cloud-native dashboards | Grafana |
| Azure operational reports | Azure Monitor Workbooks |
| Platform alerting | Azure Monitor |
| Prometheus-specific alerts | Prometheus-compatible alerting |

---

## 15. SLI, SLO, and SLA

- **SLI (Service Level Indicator):** Actual measured service performance.
- **SLO (Service Level Objective):** Internal reliability target (ShopEasy `PROD` target: **99% monthly** = max 7h 12m downtime/month).
- **SLA (Service Level Agreement):** Formal service commitment.

**Proposed ShopEasy Service Indicators (including the Four Golden Signals: Latency, Traffic, Errors, Saturation):**
- Availability, Latency, Error rate, Throughput, Saturation, and Recovery time.

---

## 16. Incident Management & Operational Automation

```mermaid
flowchart LR
    D["10:00 AM<br/>Deploy v2"] --> E["10:05 AM<br/>Error rate spikes"]
    E --> A["10:06 AM<br/>Alert fires"]
    A --> I["10:10 AM<br/>Investigate logs/traces"]
    I --> R["10:15 AM<br/>Root cause found"]
    R --> RB["10:20 AM<br/>Rollback"]
    RB --> Rec["10:25 AM<br/>Service recovered"]
    Rec --> PM["Postmortem & Runbook update"]
```

- **Key Terms:** `MTTD` (Mean Time to Detect), `MTTA` (Mean Time to Acknowledge), `MTTR` (Mean Time to Restore/Repair), `RCA` (Root Cause Analysis), `Runbook`, `Postmortem`.
- **Operational Tools:** Azure Update Manager, Azure Automation, Azure Resource Graph, Azure Advisor, Azure Backup, Azure DevOps.

---

## 17. Proposed ShopEasy Centralized Management Architecture (HLD v0.1)

| Resource | Proposed Location |
|---|---|
| Shared monitoring infrastructure | Platform subscription |
| Nonproduction Log Analytics | Central India |
| Production Log Analytics | Central India |
| Production DR monitoring | South India or resilient alternative |
| Application Insights | Environment-specific resources |
| Azure Monitor Workspace (Managed Prometheus) | Evaluate based on hosting architecture |
| Grafana | Shared platform or dedicated monitoring environment |
| Alert rules & Action groups | Appropriate resource/environment scopes |

> **DR Consideration:** Ensure monitoring and alerting remain functional during a primary-region (Central India) outage.

### Self-Hosted vs. Azure-Managed Prometheus & Grafana
We will learn both: deploy **self-hosted Prometheus and Grafana via Helm** during our AKS learning phase, and evaluate **Azure Monitor managed service for Prometheus** and **Azure Managed Grafana** for production.

---

## 18. Monitoring Cost Optimization

| Cost Driver | Optimization Approach |
|---|---|
| Log ingestion | Collect only useful log categories |
| Log retention | Start with 30 days where appropriate |
| Application telemetry | Configure suitable sampling |
| Prometheus metrics | Control scrape intervals and cardinality |
| Duplicate telemetry | Avoid unnecessary parallel collection |
| Temporary labs | Remove unnecessary monitoring resources |

---

## 19. Proposed Architectural Decisions

| Decision ID | Architectural Decision |
|---|---|
| `MGT-01` | Adopt centralized operational management |
| `MGT-02` | Use Azure Monitor as the primary Azure monitoring platform |
| `MGT-03` | Implement separate production and nonproduction log boundaries |
| `MGT-04` | Configure relevant Azure diagnostic settings through Terraform |
| `MGT-05` | Implement Application Insights for application observability |
| `MGT-06` | Evaluate OpenTelemetry instrumentation |
| `MGT-07` | Implement metrics, logs, and distributed tracing |
| `MGT-08` | Use AMA and DCR for supported VM monitoring |
| `MGT-09` | Learn and implement KQL queries |
| `MGT-10` | Implement Prometheus monitoring |
| `MGT-11` | Implement Grafana dashboards |
| `MGT-12` | Learn and implement PromQL |
| `MGT-13` | Evaluate managed and self-hosted monitoring solutions |
| `MGT-14` | Configure Azure Monitor alerts and action groups |
| `MGT-15` | Configure relevant Azure Service Health alerts |
| `MGT-16` | Measure approved application reliability objectives |
| `MGT-17` | Maintain operational and incident response runbooks |
| `MGT-18` | Implement appropriate patch management processes |
| `MGT-19` | Maintain monitoring during regional recovery where feasible |
| `MGT-20` | Apply telemetry retention, sampling, and cost controls |
| `MGT-21` | Avoid unnecessary duplicate telemetry collection |
| `MGT-22` | Provision monitoring infrastructure through Terraform wherever supported |

---

## 20. Practical Implementation Learning Tracker

*(0/22 completed — all practical exercises are pending; currently in HLD phase.)*

- [ ] Azure Monitor Metrics
- [ ] Log Analytics Workspace
- [ ] KQL queries from scratch
- [ ] Azure diagnostic settings using Terraform
- [ ] Application Insights instrumentation
- [ ] OpenTelemetry and distributed tracing
- [ ] Azure Monitor Agent and DCR
- [ ] Azure Monitor alert rules
- [ ] Action groups and notifications
- [ ] Azure Service Health and Resource Health
- [ ] Prometheus installation
- [ ] Prometheus exporters and service discovery
- [ ] PromQL queries
- [ ] Grafana dashboard creation
- [ ] Helm-based monitoring deployment on AKS
- [ ] Azure-managed Prometheus
- [ ] Azure Managed Grafana
- [ ] Azure Monitor Workbooks
- [ ] Azure Update Manager
- [ ] Operational automation
- [ ] Incident investigation and RCA
- [ ] Monitoring cost optimization

---

## 21. Official Learning References

| Topic | Documentation |
|---|---|
| Landing Zone management | [Azure management design area](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/management) |
| Azure Monitor | [Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview) |
| Log Analytics | [Log Analytics overview](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview) |
| KQL | [Kusto Query Language](https://learn.microsoft.com/en-us/kusto/query/) |
| Application Insights | [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview) |
| Prometheus | [Official Prometheus documentation](https://prometheus.io/docs/introduction/overview/) |
| Grafana | [Official Grafana documentation](https://grafana.com/docs/grafana/latest/) |
| Managed Prometheus | [Azure Monitor managed service for Prometheus](https://learn.microsoft.com/en-us/azure/azure-monitor/metrics/prometheus-metrics-overview) |
| Azure Managed Grafana | [Azure Managed Grafana documentation](https://learn.microsoft.com/en-us/azure/managed-grafana/) |
| Update Manager | [Azure Update Manager overview](https://learn.microsoft.com/en-us/azure/update-manager/overview) |
