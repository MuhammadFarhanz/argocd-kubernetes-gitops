# Monitoring and alerts

Everything lives in the `monitoring` namespace.

Metrics go into VictoriaMetrics (`vmsingle`), logs go into VictoriaLogs (`vlsingle`), and both keep 7 days on 5 GiB PVCs. Fluent Bit runs on every node and tails the container logs.

The flow is:

- node-exporter, kube-state-metrics, Traefik, cloudflared, cert-manager, and CNPG metrics → `vmagent` → `vmsingle`
- container logs → Fluent Bit → `vlsingle`
- `vmalert` checks the alert rules → Alertmanager → `telegram-bridge` → Telegram

## Alerts

There are two VMRule files:

- `manifests/infra/dashboards/alert-rules.yaml` — pod crash/not-ready, node memory, node disk, CNPG collector
- `manifests/infra/public-apps-monitoring/alert-rules.yaml` — public probe failures, slow responses, cert expiry, Traefik 5xx/latency, cloudflared tunnel/restarts, unavailable deployments, cert-manager issues

`blackbox-exporter` probes `https://cocote.my.id` every 60s and checks for a 2xx response, response time, and cert expiry. Traefik and cloudflared are scraped every 30s, cert-manager every 60s. Don't probe Sablier-managed LAN apps.

Alertmanager sends firing and resolved alerts to `telegram-bridge`. The bridge gets its bot token and chat ID from Infisical (`monitoring/alertmanager-telegram`), so no credentials are in git.

These alerts only work while the cluster and home internet are up. If power or internet dies, nothing local can send the message. For that case, use an external uptime check or heartbeat outside the house.

## UIs

- Grafana — `https://grafana.192.168.1.240.nip.io` (sleeps after 30m). Has two dashboards: Cluster Overview and Public Apps.
- VictoriaMetrics UI — `https://vm.192.168.1.240.nip.io`
- VictoriaLogs — `https://logs.192.168.1.240.nip.io`
- Alertmanager — `https://alertmanager.192.168.1.240.nip.io`
- Headlamp — `https://headlamp.192.168.1.240.nip.io`

Headlamp login token:

```bash
kubectl create token headlamp-admin -n monitoring --duration=720h
```
