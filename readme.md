# ArgoCD Kubernetes GitOps

My homelab cluster: three Talos Linux VMs on Proxmox, managed with Argo CD using the App-of-Apps pattern.

![Cluster architecture](docs/diagrams/cluster-architecture.svg)

## Docs

- [Architecture](docs/architecture.md) — nodes, Argo CD layout, secrets
- [Networking](docs/networking.md) — LAN, Cloudflare Tunnel, Tailscale, Sablier
- [Storage & backups](docs/storage-and-data.md) — local-path disk, Garage, Postgres backups
- [Monitoring](docs/observability.md) — VictoriaMetrics, VictoriaLogs, Telegram alerts
- [Workloads](docs/workloads.md) — nihongokil, Jellyfin stack, Navidrome stack
- [Operations](docs/operations.md) — common commands and runbooks
- [Moving off Longhorn](docs/migrate-off-longhorn.md) — old migration notes

## Repo layout

```text
├── app-of-apps/        # the two root Argo CD Applications
├── argocd/prod/        # infra and workload Application manifests
├── cluster/            # Terraform for Proxmox + Talos, bootstrap files
├── docs/               # notes and diagrams
├── manifests/          # apps and infra manifests, Helm values, Kustomize
└── readme.md
```

## Bootstrap

1. Create the cluster and kubeconfig:

   ```bash
   cd cluster
   terraform apply
   terraform output -raw kubeconfig > ~/.kube/config
   terraform output -raw talosconfig > ~/.talos/config
   ```

2. Install Metrics Server:

   ```bash
   kubectl apply -f cluster/components.yaml
   ```

3. Install Argo CD once:

   ```bash
   kubectl create namespace argocd
   kubectl apply -n argocd --server-side --force-conflicts \
     -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.1/manifests/install.yaml
   ```

4. Create the bootstrap secrets outside git:
   - `external-secrets/universal-auth-credentials` for Infisical
   - `nihongokil/ghcr-pull` for private GHCR images

   Details are in [docs/architecture.md](docs/architecture.md).

5. Apply the root apps:

   ```bash
   kubectl apply -f app-of-apps/root-infra-app.yaml
   kubectl apply -f app-of-apps/root-workload-app.yaml
   ```

## Argo CD itself

Argo CD is managed by the `argocd` app using the upstream Helm chart. Change settings in `manifests/infra/argocd/values.yaml`. Don't re-apply the install manifest later, because that resets the trimmed replicas and resource limits.

Argo CD's initial secrets are created out-of-band, so the app is synced with `prune: false` and `createSecret: false`.
