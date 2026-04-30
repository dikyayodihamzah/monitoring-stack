# K24Klik Monitoring Stack

## 4.1 Project Overview

This repository contains a production-grade monitoring stack for the K24Klik Order API platform. It provides full-stack observability across host-level and container-level metrics, proactive alerting, and pre-built Grafana dashboards — all deployable with a single `docker compose up -d` command.

**Services monitored:**

- K24Klik API Gateway (`:8080`)
- Order Service (`:3001`)
- Drug Service (`:3002`)
- Worker Process
- PostgreSQL (`:5432`)
- Redis (`:6379`)

**Components in this stack:**


| Component                    | Role                                                |
| ---------------------------- | --------------------------------------------------- |
| **Prometheus**               | Metrics scraping and storage, alert rule evaluation |
| **Grafana**                  | Visualization dashboards, auto-provisioned          |
| **Alertmanager**             | Alert routing and deduplication (Slack webhook)     |
| **node-exporter**            | Host-level metrics (CPU, RAM, disk, network)        |
| **cAdvisor**                 | Per-container metrics (CPU, memory, network I/O)    |
| **redis-exporter** *(bonus)* | Redis instance metrics                              |


---

## 4.2 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    K24Klik Monitoring Stack                     │
│                                                                 │
│  ┌──────────────┐    scrape     ┌─────────────────────────────┐ │
│  │  Prometheus  │◄──────────────│  node-exporter   :9100      │ │
│  │  :9090       │◄──────────────│  cadvisor        :8080      │ │
│  │              │◄──────────────│  alertmanager    :9093      │ │
│  │              │◄──────────────│  redis-exporter  :9121      │ │
│  └──────┬───────┘               └─────────────────────────────┘ │
│         │ alerts                                                │
│         ▼                                                       │
│  ┌──────────────┐    webhook    ┌─────────────────────────────┐ │
│  │ Alertmanager │──────────────►│  Slack #alerts-production   │ │
│  │  :9093       │               └─────────────────────────────┘ │
│  └──────────────┘                                               │
│                                                                 │
│  ┌──────────────┐    queries    ┌─────────────────────────────┐ │
│  │   Grafana    │──────────────►│  Prometheus  :9090          │ │
│  │   :3000      │               └─────────────────────────────┘ │
│  └──────────────┘                                               │
└─────────────────────────────────────────────────────────────────┘

K24Klik App Services (external to this stack):
  API Gateway :8080 | Order Service :3001 | Drug Service :3002
  Worker Process | PostgreSQL :5432 | Redis :6379
```

---

## 4.3 Prerequisites

```
- Docker >= 24.0
- Docker Compose plugin >= 2.24 (docker compose v2, NOT docker-compose v1)
- OS: Linux (Ubuntu 20.04+, Debian 11+) or macOS 13+
- Ports available: 3000, 9090, 9093, 9100, 8080, 9121
- Minimum RAM: 2GB free
```

> **Note on redis-exporter:** The `redis-exporter` service assumes a Redis container named `redis` exists on the same `monitoring` Docker network. If Redis is running externally (on another host or network), update `REDIS_ADDR` in `docker-compose.yml` to point to the actual Redis host/IP, e.g. `redis://192.168.1.100:6379`.

---

## 4.4 Quick Start (Step-by-Step)

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd monitoring-stack

# 2. Start the stack
docker compose up -d

# 3. Wait ~60 seconds for all services to become healthy
docker compose ps

# 4. Verify Prometheus targets are UP
open http://localhost:9090/targets

# 5. Open Grafana dashboard
open http://localhost:3000
# Login: admin / k24monitoring2026
# Navigate to: Dashboards → K24Klik → K24Klik Order API — Infrastructure Overview

# 6. Verify alert rules
open http://localhost:9090/rules

# 7. Verify Alertmanager
open http://localhost:9093
```

---

## 4.5 UI URLs and Credentials


| Service        | URL                                                            | Credentials               |
| -------------- | -------------------------------------------------------------- | ------------------------- |
| Grafana        | [http://localhost:3000](http://localhost:3000)                 | admin / k24monitoring2026 |
| Prometheus     | [http://localhost:9090](http://localhost:9090)                 | —                         |
| Alertmanager   | [http://localhost:9093](http://localhost:9093)                 | —                         |
| node-exporter  | [http://localhost:9100/metrics](http://localhost:9100/metrics) | —                         |
| cAdvisor       | [http://localhost:8080](http://localhost:8080)                 | —                         |
| redis-exporter | [http://localhost:9121/metrics](http://localhost:9121/metrics) | —                         |


---

## 4.6 Technical Decisions

**Decision 1: Disk threshold set at 20% (not 15% or 10%)**

Prometheus TSDB stores time-series data locally. With default retention of 15 days and scraping 5 exporters every 15 seconds, TSDB growth can be significant. A 20% threshold gives the on-call engineer enough runway (typically several hours) to act before the disk fills completely and Prometheus stops writing. A threshold of 15% is too tight for overnight escalations; 20% balances sensitivity with actionability.

**Decision 2: `for: 2m` on HighCPUUsage (not 30s or 5m)**

CPU spikes are common and transient, a brief spike during a deployment restart or a Redis cache miss burst should not page the team. The 2-minute window filters out noise from legitimate short spikes while still catching sustained load that requires investigation. `CriticalCPUUsage` at >95% uses `for: 1m` because at that level any sustained period is genuinely dangerous for SLA compliance.

**Decision 3: Grafana `depends_on` with `condition: service_healthy`**

Grafana's datasource provisioning connects to Prometheus on startup. If Prometheus is not yet ready, the datasource test fails and dashboards may not load correctly. Using `condition: service_healthy` ensures Prometheus is confirmed healthy before Grafana starts, preventing race conditions in `docker compose up -d`.

**Decision 4: Recording rules for CPU and memory**

`k24klik:cpu_usage:avg5m` and `k24klik:memory_usage:pct` are pre-computed every 15 seconds. These same expressions are used in: 
- alert rules, 
- 3 Grafana panels, and 
- the dashboard's time-series queries. 

Without recording rules, Prometheus re-evaluates the same expensive `rate()` + `avg()` calculation for each consumer. Recording rules compute once and store the result, reducing evaluation time from O(n_consumers × query_cost) to O(1 × query_cost). This matters when Grafana refreshes every 30 seconds across multiple dashboard users.

---

## 4.7 PromQL Reference Explained

The core CPU query:

```promql
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```


| Part                                  | Explanation                                              |
| ------------------------------------- | -------------------------------------------------------- |
| `node_cpu_seconds_total{mode="idle"}` | Counter of seconds each CPU core spent idle              |
| `rate(...[5m])`                       | Converts counter to per-second rate over 5-minute window |
| `avg by(instance)(...)`               | Averages across all CPU cores per host instance          |
| `* 100`                               | Converts fraction (0–1) to percentage                    |
| `100 - (...)`                         | Inverts idle percentage to get usage percentage          |


---

## 4.8 Known Limitations


| Item                                                               | Reason                                                                                                                                               |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Actual Slack webhook URL                                           | Requires a live Slack workspace. A dummy URL `http://localhost:5001` is used as a placeholder. Replace with real Slack incoming webhook.             |
| Application-level metrics (HTTP request rate, latency, error rate) | K24Klik app services do not expose a `/metrics` endpoint in this test scope. Would require instrumenting the Node.js/Go services with `prom-client`. |
| TLS/HTTPS on Grafana                                               | Out of scope for local development stack. In production, use a reverse proxy (Nginx/Traefik) with Let's Encrypt.                                     |
| Prometheus remote_write                                            | Not configured. For long-term retention, integrate with Thanos or Grafana Mimir.                                                                     |


---

## Troubleshooting

**Grafana doesn't load dashboards on first start:**

```bash
docker compose restart grafana
```

This is rare but can happen if Prometheus takes longer than expected. The `depends_on: condition: service_healthy` usually prevents this.

**Prometheus targets show as DOWN:**

- Verify all containers are running: `docker compose ps`
- Check the monitoring network: `docker network inspect monitoring-stack_monitoring`
- For node-exporter on macOS, `/proc` and `/sys` may not exist — this is expected; the exporter falls back to available host metrics.

**Port conflicts:**

```bash
# Check which process is using a port (e.g. 9090)
lsof -i :9090
```

**Stopping the stack:**

```bash
# Stop without removing volumes
docker compose down

# Stop and remove all data (fresh start)
docker compose down -v
```

