---
title: "DigitalOcean Insights Reaches General Availability: Unified OpenTelemetry Observability for Cloud and AI Stacks"
description: "DigitalOcean Insights is now generally available, unifying OpenTelemetry metrics, logs, and traces across Droplets, Kubernetes, Managed Databases, Load Balancers, and AI Managed Agents—plus an Insights MCP server for coding agents. Here is what changed at GA, pricing details, and what existing users need to review."
date: 2026-12-02
category: "Hosting & DevOps"
draft: false
image: "/images/blog/digitalocean-insights-ga-opentelemetry-observability.webp"
imageAlt: "Tactile 3D editorial illustration of a midnight-navy cloud observability hub unifying telemetry streams from servers, databases, and AI agents through an amber OpenTelemetry prism on warm cream."
---

On November 23, 2026, **DigitalOcean** announced the General Availability (GA) of **DigitalOcean Insights**, a built-in observability stack designed to unify metrics, logs, and distributed traces across traditional cloud infrastructure and newer AI agent workloads—without requiring teams to stand up and maintain a separate monitoring pipeline.

Following its October public preview (which initially covered Kubernetes, App Platform, Managed Agents, and inference endpoints), the GA release expands coverage across virtually every layer of the DigitalOcean stack, standardizes on **OpenTelemetry (OTel)**, introduces infrastructure-as-code and **MCP server** integrations for AI coding agents, and folds legacy **DigitalOcean Monitoring** directly into Insights.

For engineering teams running production apps on DigitalOcean—especially those mixing Droplets, managed databases, and AI services—understanding what is included free, what now bills per gigabyte, and how to wire up OpenTelemetry exports helps prevent both blind spots and unexpected invoice surprises.

---

## Architecture: One OpenTelemetry Model Across Infrastructure and AI

Historically, debugging a production slowdown meant jumping between Droplet CPU charts, database dashboards, load balancer logs, and application traces stored in separate tools. DigitalOcean Insights collapses those layers into a single OTel data model:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ DIGITALOCEAN MANAGED RESOURCES (Zero-Instrumentation Telemetry)         │
│                                                                         │
│  Compute:      Droplets · Kubernetes · App Platform · Functions · MicroVM│
│  Data & DBs:   PostgreSQL/MySQL (Advanced) · MongoDB · Valkey · Kafka   │
│                OpenSearch                                               │
│  Networking:   Load Balancers · NAT Gateway                             │
│  AI Stack:     Inference Engine · Managed Agents · Knowledge Bases      │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │ Unified OpenTelemetry (OTel) Model
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ DIGITALOCEAN INSIGHTS                                                   │
│                                                                         │
│  • Correlated Metrics (free) + Logs & Traces (5 GB/mo free, then $0.50/GB)
│  • Custom App Telemetry via OTel SDK / OTLP-HTTP (Private Preview)      │
│  • Near-real-time Log Export to external endpoints ($0.10/GB)           │
│  • Webhook & Email Alerts · Sampling Rate Controls · Audit Trail        │
│  • Automation: REST API · SDKs · doctl · Insights MCP Server            │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1. Full-Stack Coverage Including MicroVMs and Databases
At GA, Insights adds telemetry support for **Droplets**, **Functions**, **MicroVMs**, **Load Balancers**, **NAT Gateway**, and managed data services including **PostgreSQL and MySQL (Advanced tier)**, **MongoDB**, **Valkey**, **Kafka**, and **OpenSearch**. When an App Platform service spikes in latency, engineers can pivot directly from request-duration metrics to that exact time window's logs and underlying database metrics on the same dashboard—or trace step-by-step execution inside an AI agent's MicroVM.

### 2. Built-In OpenTelemetry Portability & Custom Telemetry
Because Insights ingests metrics, logs, and traces in standard **OpenTelemetry** format rather than a proprietary schema:
- **Telemetry Export**: You can stream ingested logs in near real time to third-party SIEM/observability tools or self-hosted endpoints, with connection and error visibility built in.
- **Custom Application Telemetry (Private Preview)**: Teams can instrument custom application metrics (checkout conversions, queue depths, app errors) using an OTel SDK or an existing OTel Collector pointed at a regional Insights OTLP/HTTP endpoint—then query them with PromQL alongside platform metrics.

### 3. Production Controls, IaC, and the Insights MCP Server
Insights ships with **webhook alerting** (alongside email) and alert history, plus REST API, SDK, and `doctl` support so teams can manage alert rules as code rather than clicking through console forms.

Notably, DigitalOcean also introduced an **Insights MCP server**, giving AI coding and debugging agents direct read access to query metrics, search logs, and inspect traces when investigating failed deploys—while requiring explicit human confirmation before an agent creates or edits alert rules.

---

## Pricing & Action Items for Existing DigitalOcean Users

DigitalOcean began billing for Insights GA usage on **November 19, 2026**. The pricing model separates free baseline metrics from metered log/trace ingestion:

| Signal / Feature | Price | Notes |
| :--- | :--- | :--- |
| **Platform Metrics** | **Free** | Included across all supported products |
| **Logs & Traces Ingestion** | **$0.50 / GB** | First **5 GB/month** free per team (shared across logs & traces) |
| **Extended Retention** *(optional)* | **$0.025 / GB / month** | Configurable separately per signal (uncompressed data) |
| **Telemetry Export (Logs)** *(optional)* | **$0.10 / GB** | Near-real-time streaming to external endpoints |
| **Custom Telemetry** *(private preview)* | **$0.10 / GB** | Custom app metrics & logs via OTLP/HTTP |

### Two Important Migration Notes to Check Today
1. **If You Participated in Public Preview**: Any resources that had log or trace collection turned on during the October preview **continue collecting and billing** at GA rates starting November 19. Open **Insights Settings** in your control panel to verify which resources have billable signals enabled, adjust trace sampling rates, or download the per-resource CSV usage breakdown and set a spend alert.
2. **If You Use Legacy DigitalOcean Monitoring**: DigitalOcean Monitoring is now folded into Insights. Existing Droplet metrics, agents, and alerts continue working without manual migration, **but some alert evaluation windows have changed**—so review your active Droplet alerts inside Insights to verify thresholds still behave as expected.

---

## Primary Sources & References

- **DigitalOcean Blog**: [DigitalOcean Insights is now generally available: Unified observability across every layer of your stack](https://www.digitalocean.com/blog/now-generally-available-insights)

---

## Building Observable, Cost-Predictable Cloud Infrastructure

Unified OpenTelemetry pipelines eliminate the friction of correlating infrastructure spikes with application bugs, while guardrails like trace sampling, spend alerts, and alert-as-code keep observability bills predictable as traffic scales.

If you are architecting workloads on DigitalOcean, migrating legacy monitoring to OpenTelemetry, or optimizing cloud infrastructure costs, explore my [DevOps & Infrastructure Services](/services/devops/) or [contact me directly](/contact/).
