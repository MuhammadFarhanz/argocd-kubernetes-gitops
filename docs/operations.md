# Operations

Useful commands for day-to-day work on the cluster.

## Quick checks

```bash
kubectl get nodes -o wide
kubectl top nodes
kubectl -n argocd get applications
kubectl get externalsecrets -A
kubectl get certificates -A
kubectl -n nihongokil get cluster,scheduledbackup,backup
kubectl -n cloudflared get pods
```

Headlamp login token:

```bash
kubectl create token headlamp-admin -n monitoring --duration=720h
```

Trust the internal CA on a LAN device:

```bash
kubectl -n cert-manager get secret homelab-root-ca-secret \
  -o jsonpath='{.data.ca\.crt}' | base64 -d > homelab-root-ca.crt
```

Import that file into the OS/browser trust store. On Debian/Ubuntu copy it to `/usr/local/share/ca-certificates/` and run `update-ca-certificates`.

## Add a Sablier app

1. Add a Traefik Middleware in `manifests/infra/sablier/middlewares.yaml` (copy an existing one and change the namespace/deployment name and timeout).
2. Add the middleware annotation to the app's Ingress:
   `traefik.ingress.kubernetes.io/router.middlewares: sablier-sablier-<app>@kubernetescrd`
3. In the Argo CD Application add `ignoreDifferences` for Deployment `/spec/replicas` and enable `RespectIgnoreDifferences=true`.
4. Don't add it to the blackbox probe targets.

## Expose a new service

**LAN only:** create a Traefik Ingress with `<app>.192.168.1.240.nip.io`. The default wildcard cert is used automatically.

**Tailscale:** add an Ingress with `ingressClassName: tailscale` pointing at the service, like `jellyfin` and `navidrome`.

**Public:** create a cert-manager Certificate for the hostname using `ClusterIssuer/letsencrypt-prod`, add the TLS secret to the Ingress, add the public hostname in the Cloudflare dashboard pointing to `https://traefik.traefik.svc.cluster.local:443`, then add a NetworkPolicy and probe target if it's a public app.

## Secrets

Secrets are managed in Infisical (`kubernetes-infra` / `prod`). After changing one, force a sync and restart the pods that read it as env vars:

```bash
kubectl -n <namespace> annotate externalsecret <name> force-sync="$(date +%s)" --overwrite
kubectl -n <namespace> rollout restart deployment/<name>
```

Bootstrap secrets that are not in Infisical-managed ExternalSecrets:

```bash
kubectl -n external-secrets create secret generic universal-auth-credentials \
  --from-literal=clientId='<ID>' --from-literal=clientSecret='<SECRET>' \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl -n nihongokil create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io --docker-username='<USER>' --docker-password='<PAT>' \
  --dry-run=client -o yaml | kubectl apply -f -
```

## Backups and restore

Manual CNPG backup to Garage:

```bash
kubectl -n nihongokil apply -f - <<'EOF'
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata:
  name: nihongokil-db-manual
spec:
  method: barmanObjectStore
  cluster:
    name: nihongokil-db
EOF
```

Off-disk SQL dump to the Proxmox host:

```bash
STAMP=$(date +%F)
kubectl -n nihongokil exec nihongokil-db-1 -c postgres -- \
  pg_dumpall -U postgres | gzip > "nihongokil-${STAMP}.sql.gz"
scp "nihongokil-${STAMP}.sql.gz" root@192.168.1.5:/var/lib/vz/backup/
```

Restore by scaling `nihongokil-be` to 0, restoring the dump/backup, then scaling it back to 1. Pause Argo CD auto-sync while doing this if needed.

## Reclaiming old PVCs

`local-path` uses `Retain`, so after deleting a PVC check `kubectl get pv`, delete the Released PV, then remove its `/var/mnt/longhorn/local-path/pvc-*` directory on `talos-worker1` once you're sure you don't need it.

## Upgrades

Update the version in `cluster/variable.auto.tfvars`, then run `talosctl upgrade` one node at a time: `talos-cp1`, then `talos-worker2`, then `talos-worker1`. Use the i915 image for `talos-worker1` so GPU passthrough keeps working.

For Kubernetes: `talosctl upgrade-k8s --nodes 192.168.1.100 --to <version> --dry-run` first, then without `--dry-run`. Update the version in `variable.auto.tfvars` and commit.
