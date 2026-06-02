# Machine Supervision Stack

Prometheus + Blackbox Exporter + Grafana — fully wired for ping and SSH monitoring.

## Directory layout

```tree
monitoring/
├── docker-compose.yml
├── blackbox/
│   └── blackbox.yml          # ICMP and TCP/SSH probe modules
├── prometheus/
│   └── prometheus.yml        # Scrape configs + relabeling
└── grafana/
    └── provisioning/
        ├── datasources/
        │   └── prometheus.yml
        └── dashboards/
            ├── dashboards.yml
            └── machine-supervision.json   ← auto-imported dashboard
```

## Quick start

```sh
# 1. Replace placeholder hostnames with real IPs / DNS names
#    Edit prometheus/prometheus.yml → targets: [machine-1, machine-2]

# 2. Start everything
docker compose up -d

# 3. Open Grafana
#    http://localhost:3000   (admin / admin)
#    The dashboard "Machine Supervision" is already loaded.
```

## Prometheus targets

In `prometheus/prometheus.yml`, two jobs are defined:

| Job   | Module      | What it checks                        |
|-------|-------------|---------------------------------------|
| ping  | icmp_ping   | ICMP echo → latency in ms             |
| ssh   | tcp_ssh     | TCP :22 + SSH banner (`^SSH-` regex)  |

Each target carries a `group` label:

```yaml
- targets: [machine-1]
  labels:
    group: "AAA"
- targets: [machine-2]
  labels:
    group: "BBB"
```

Add more machines by duplicating a block and setting the right group.

## Dashboard

| Column    | Value when UP                          | Value when DOWN |
|-----------|----------------------------------------|-----------------|
| Host      | hostname / IP                          | —               |
| Group     | AAA or BBB                             | —               |
| Ping (ms) | green background + latency in ms       | red — TIMEOUT   |
| SSH       | green background + **OK**              | red — FAILED    |

### Filters (top of the dashboard)

* **Host** — multi-select, lists all discovered instances dynamically
* **Group** — dropdown: All / AAA / BBB

## Key metrics used

```promql
# Ping latency (seconds → multiply ×1000 for ms)
probe_duration_seconds{job="ping"}

# SSH reachability (1 = success, 0 = failure)
probe_success{job="ssh"}
```

## Ports

| Service           | Port  |
|-------------------|-------|
| Grafana           | 3000  |
| Prometheus        | 9090  |
| Blackbox Exporter | 9115  |

## Troubleshooting

**Ping not working inside Docker?**

Blackbox needs `CAP_NET_RAW` for ICMP. Add to `docker-compose.yml`:

```yaml
blackbox-exporter:
  cap_add:
    - NET_RAW
```

**SSH probe shows FAILED but port is open?**
The module expects an SSH banner starting with `SSH-`. If the target
firewall drops the connection silently, increase the timeout in
`blackbox/blackbox.yml` (`timeout: 10s`).

**Metrics not appearing in Grafana?**
Check Prometheus targets: http://localhost:9090/targets
All three jobs (prometheus, ping, ssh) should show state=UP.
