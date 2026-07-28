# Docker Compose Observability Stack

Complete local observability stack for development and learning.

## Stack Components

| Component     | Purpose                    | Port  |
|---------------|----------------------------|-------|
| Prometheus    | Metrics collection         | 9090  |
| Grafana       | Dashboards & visualization | 3000  |
| Loki          | Log aggregation            | 3100  |
| Tempo         | Distributed tracing        | 3200  |
| Alertmanager  | Alert routing              | 9093  |
| Node Exporter | Host metrics               | 9100  |
| cAdvisor      | Container metrics          | 8080  |

## Quick Start

```bash
docker compose up -d

# Grafana: http://localhost:3000  (admin / admin)
# Prometheus: http://localhost:9090
# Alertmanager: http://localhost:9093
```

## Structure

```
├── docker-compose.yml
├── prometheus/
│   ├── prometheus.yml
│   └── alerts.yml
├── grafana/
│   └── provisioning/
├── loki/
├── tempo/
└── alertmanager/
```

Perfect for learning SRE observability concepts locally.
