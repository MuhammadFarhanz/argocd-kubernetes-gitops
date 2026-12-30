# Cluster

This is a three-node Talos Linux cluster running on Proxmox (`proxmox-han`). Terraform creates the VMs, and Argo CD runs inside the cluster and syncs the rest from this repo.

![Cluster architecture](diagrams/cluster-architecture.svg)

## Nodes

- `talos-cp1` — `192.168.1.100` — control plane, 2 vCPU / 4 GiB RAM / 40 GiB disk.
- `talos-worker1` — `192.168.1.101` — stateful apps. Has the 450 GiB data disk (`/dev/vdb`, mounted at `/var/mnt/longhorn`) and the Intel iGPU passthrough.
- `talos-worker2` — `192.168.1.102` — stateless apps and most infra pods.

Every node only has 4 GiB RAM, so the stack is kept light: VictoriaMetrics/VictoriaLogs instead of the full Prometheus stack, `local-path` instead of Longhorn, and some UIs sleep via Sablier.

## Argo CD

Two root applications are applied once during bootstrap:

- `root-infra-app` syncs `argocd/prod/infra/`
- `root-workload-app` syncs `argocd/prod/applications/`

Everything under them is synced from `main` with auto-prune and self-heal. The `argocd` app manages Argo CD itself but does not prune, because the initial Argo CD secrets are created out-of-band.

## Secrets

Real secrets are not committed to git. External Secrets syncs them from Infisical (project `kubernetes-infra`, env `prod`) using the `ClusterSecretStore` named `infisical-infra`.

On a fresh cluster these need to exist before Argo CD can finish syncing:

- `external-secrets/universal-auth-credentials` — Infisical machine identity (`clientId`, `clientSecret`)
- `nihongokil/ghcr-pull` — image pull secret for private GHCR images
- Argo CD's own `argocd-secret` and redis secrets, kept by `createSecret: false`

## Versions

Talos `v1.13.6`, Kubernetes `v1.36.2`, Terraform providers `bpg/proxmox 0.111.0` and `siderolabs/talos 0.11.0`.
