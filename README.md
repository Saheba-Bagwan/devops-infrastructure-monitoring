# DevOps Infrastructure Monitoring System

An end-to-end infrastructure monitoring project using Docker Compose, Prometheus, Grafana, Node Exporter, cAdvisor, and Alertmanager.

## Tech Stack

- Docker & Docker Compose
- Prometheus 3.5.0
- Grafana 12.1.0
- Node Exporter 1.9.1
- cAdvisor 0.52.1
- Alertmanager 0.28.1

## Architecture

```text
              Linux Host
                  |
          +-------+-------+
          |               |
     Node Exporter     cAdvisor
          |               |
          +-------+-------+
                  |
              Prometheus
                  |
           +------+------+
           |             |
         Grafana     Alertmanager
```

## Dashboard

![Infrastructure Monitoring Dashboard](screenshots/dashboard-overview.jpg)

## Grafana Metrics Explorer

![Grafana Metrics Explorer](screenshots/prometheus-metrics-explorer.jpg)

## Grafana Home

![Grafana Home](screenshots/grafana-home.jpg)

## Prometheus Alert Monitoring

![Prometheus Alert Rules](screenshots/prometheus-alerts.jpg)

## Features

- Linux CPU, memory, disk, and network monitoring.
- Prometheus metrics collection and storage.
- Grafana dashboard provisioning.
- Infrastructure alert rules.
- Alertmanager integration.
- Docker Compose orchestration.
- Persistent monitoring data.
- Environment-based Grafana credentials.

## Project Structure

```text
devops-monitoring-system/
├── alertmanager/
│   └── alertmanager.yml
├── grafana/
│   ├── dashboards/
│   └── provisioning/
├── prometheus/
│   ├── prometheus.yml
│   └── alert-rules.yml
├── screenshots/
│   ├── dashboard-overview.jpg
│   ├── grafana-home.jpg
│   └── prometheus-metrics-explorer.jpg
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

## Run Locally

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/devops-monitoring-system.git
cd devops-monitoring-system

cp .env.example .env
```

Set your Grafana password in `.env`:

```env
GRAFANA_ADMIN_PASSWORD=your_password
```

Start the monitoring stack:

```bash
docker compose up -d
```

## Service URLs

| Service | URL |
|---|---|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |

## Alert Rules

| Alert | Condition | Severity |
|---|---|---|
| HighCPUUsage | CPU > 80% for 2 minutes | Warning |
| HighMemoryUsage | Memory > 85% for 2 minutes | Warning |
| LowDiskSpace | Root disk usage > 85% | Critical |
| DockerContainerMetricsUnavailable | Docker container metrics unavailable | Warning |

## Known Limitation

Linux host metrics are working. However, cAdvisor 0.52.1 encounters compatibility issues with the current Docker Engine containerd image store and overlayfs snapshotter.

Docker container-specific dashboard panels currently show no data. The `DockerContainerMetricsUnavailable` alert identifies this missing telemetry.