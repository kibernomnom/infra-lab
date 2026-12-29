# Monitoring Stack

A full observability stack — metrics, logs, and alerting — wired end-to-end,
including automated LLM-based incident triage via [log-triage-agent](https://github.com/kibernomnom/log-triage-agent).

## Why this exists

Most "monitoring demo" repos stop at a Grafana dashboard. This one closes the
loop: a Prometheus alert fires, Alertmanager routes it to a webhook, and an
LLM running locally classifies severity and drafts a runbook before a human
even opens their laptop — while logs from every container are independently
shipped to Elasticsearch for search and correlation.

## Architecture
             ┌─────────────┐      ┌──────────────┐

node_exporter →│ │ │ │
cAdvisor →│ Prometheus │─────→│ Alertmanager │──┐
               │ │ │ │ │ webhook
               └──────┬──────┘ └──────────────┘ ▼
                      │ ┌──────────────────┐
                      ▼ │ log-triage-agent │
               ┌─────────────┐ │ (LLM classify + │
               │ Grafana │ │ runbook draft) │
               └─────────────┘ └──────────────────┘

All containers → Filebeat → Logstash → Elasticsearch → Kibana


## Components

| Layer       | Tool                              | Role                                      |
|-------------|------------------------------------|--------------------------------------------|
| Metrics     | Prometheus, node_exporter, cAdvisor | Host + container metrics                  |
| Dashboards  | Grafana (provisioned)              | Infra Overview dashboard, as code          |
| Alerting    | Alertmanager                       | Routes firing alerts to a webhook          |
| Triage      | log-triage-agent                   | LLM classifies alerts, drafts runbooks     |
| Logs        | Filebeat, Logstash, Elasticsearch, Kibana | Container log aggregation & search  |

## Running it

Requires `monitoring-net` external Docker network and a running
`log-triage-agent` instance (see that repo) on the same network.

```bash
docker network create monitoring-net
docker compose up -d
```

Services:
- Grafana: `:3000` (admin/admin)
- Prometheus: `:9090`
- Alertmanager: `:9093`
- Kibana: `:5601`
- Elasticsearch: `:9200`

## Alerting rules

Defined in `prometheus/alerts.yml`: high CPU load, high memory usage, low
disk space, and target-down detection — all routed to the triage agent's
`/webhook/alertmanager` endpoint.

## Notes

- Elasticsearch requires `vm.max_map_count = 262144` on the host (NixOS:
  `boot.kernel.sysctl."vm.max_map_count" = 262144;`).
- Docker's log driver must be `json-file` for Filebeat's container log input
  to work (NixOS defaults to `journald`; see `virtualisation.docker.daemon.settings`).

## Tech stack

Prometheus, Grafana, Alertmanager, Elasticsearch, Logstash, Kibana, Filebeat,
node_exporter, cAdvisor, Docker Compose.
