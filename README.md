# Kubernetes Monitoring Stack

> Full observability stack for Kubernetes clusters using Prometheus, Grafana, and Alertmanager — deployed via Helm with GitOps-ready configuration.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                        │
│                                                             │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │  App Pod 1   │    │  App Pod 2   │    │  App Pod 3   │  │
│  │  /metrics    │    │  /metrics    │    │  /metrics    │  │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘  │
│         │                   │                   │           │
│         └───────────────────▼───────────────────┘           │
│                             │                               │
│                    ┌────────▼────────┐                      │
│                    │   Prometheus    │                      │
│                    │  (Scrape+Store) │                      │
│                    └────────┬────────┘                      │
│                             │                               │
│          ┌──────────────────┼──────────────────┐            │
│          │                  │                  │            │
│  ┌───────▼──────┐  ┌────────▼───────┐  ┌───────▼──────┐   │
│  │   Grafana    │  │ Alertmanager   │  │  PushGateway  │   │
│  │  Dashboards  │  │ (Notify+Route) │  │  (Batch Jobs) │   │
│  └───────┬──────┘  └────────┬───────┘  └──────────────┘   │
│          │                  │                               │
└──────────┼──────────────────┼───────────────────────────────┘
           │                  │
    ┌──────▼──────┐    ┌──────▼──────┐
    │   Browser   │    │  PagerDuty  │
    │  (Engineer) │    │  / Slack    │
    └─────────────┘    └─────────────┘
```

## Problem Statement

Kubernetes clusters running without visibility into pod health, node resource usage, or SLO breach alerting means incidents are discovered by end-users before engineers.

## Solution

Full observability stack deployed via Helm charts:

- **Prometheus**: Scrapes metrics from all pods, nodes, and Kubernetes components
- **Grafana**: Pre-built dashboards for cluster health, pod metrics, node resource usage, and custom SLO tracking
- **Alertmanager**: Routes alerts to Slack/PagerDuty based on severity with deduplication and silencing
- **GitOps**: All configuration stored in Git — any change is auditable and reproducible

## Included Dashboards

| Dashboard | Description |
|---|---|
| Cluster Overview | Node CPU, memory, disk usage across all nodes |
| Pod Health | Restart counts, OOM kills, resource requests vs limits |
| SLO Tracker | Error rate, latency P99, availability percentage |
| Alertmanager | Active alerts, silences, routing tree |

## Key Outcomes

- Real-time visibility into cluster health across all namespaces
- SLO alerting fires before end-users notice degradation
- Reduced Mean Time to Detect (MTTD) for production incidents
- Full audit trail of all configuration changes via Git history

## Technologies

| Category | Tools |
|---|---|
| Orchestration | Kubernetes |
| Monitoring | Prometheus, Grafana, Alertmanager |
| Deployment | Helm Charts |
| GitOps | Git-based configuration management |

## Author

**Sugandha Vashishtha** — Cloud & Site Reliability Engineer  
[LinkedIn](https://linkedin.com/in/sugandha-vashishtha) · [Portfolio](https://sugandha.dev)
