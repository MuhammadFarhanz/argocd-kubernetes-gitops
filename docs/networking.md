# Networking

There are three ways into the cluster and no ports are forwarded on the home router.

![Network paths](diagrams/network-topology.svg)

## LAN

Local hosts use `*.192.168.1.240.nip.io`. MetalLB gives Traefik the `192.168.1.240` VIP from the `.240–.250` pool, and Traefik terminates TLS with the internal wildcard cert.

Node IPs are `.100–.102`. If a LAN device complains about the cert, trust `homelab-root-ca` once (the command is in [operations.md](operations.md)).

## Public

Public apps go through Cloudflare Tunnel. Cloudflare terminates HTTPS at the edge, and `cloudflared` opens an outbound tunnel to Traefik on port 443. No inbound firewall rule is needed.

Public hostnames:

- `cocote.my.id` → nihongokil
- `cpns.cocote.my.id` → cpns

The Cloudflare public hostnames are configured in the Cloudflare dashboard, not in git. Certificates for these hostnames come from Let's Encrypt via DNS-01, using the Cloudflare API token synced from Infisical.

## Tailscale

The Tailscale operator exposes Jellyfin, Navidrome, and the Kubernetes API privately to the tailnet. Those requests don't go through Traefik.

## Sablier

A few low-use apps scale to zero so they don't eat RAM. A Traefik middleware shows a waiting page when you open them, wakes the deployment, then forwards the request.

- Grafana — sleeps after 30m
- Radarr, Sonarr, Prowlarr — sleep after 15m
- slskd, DroppedNeedle — sleep after 30m

The Argo CD apps for these workloads ignore `/spec/replicas` so self-heal doesn't fight Sablier. Don't add sleepy apps to blackbox probes, or the probe will keep waking them up.

## Nihongokil isolation

Since nihongokil is public, its namespace has a default-deny ingress NetworkPolicy. Only Traefik can reach the frontend/backend, the backend can reach Postgres and Redis, and monitoring can scrape metrics.
