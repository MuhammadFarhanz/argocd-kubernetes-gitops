# Workloads

Three apps are active under `manifests/applications/`: nihongokil, jellyfin, and navidrome. The twitter app is still in git but commented out.

## Nihongokil

Japanese CBT web app, deployed from the Helm chart in `manifests/applications/nihongokil/`. Public URL is `https://cocote.my.id`; on LAN it's `https://nihongokil.192.168.1.240.nip.io`.

- Frontend is SvelteKit and scales 1–3 replicas with an HPA.
- Backend is Go and runs migrations on startup, so keep it at 1 replica unless you add migration locking.
- Uses CloudNativePG Postgres `nihongokil-db` and Redis for cache/rate limiting.
- Secrets come from Infisical through External Secrets.
- Images come from private GHCR using `ghcr-pull`.
- NetworkPolicy denies ingress by default and allows only the traffic it needs.

## Jellyfin stack

Managed with Kustomize in `manifests/applications/jellyfin/`. Jellyfin and qBittorrent stay up all the time. Radarr, Sonarr, and Prowlarr sleep after 15 minutes via Sablier.

qBittorrent writes downloads into the shared media volume; Sonarr and Radarr import or hardlink them into `/data/media`; Jellyfin streams from there. The iGPU is passed through to `talos-worker1` at the VM level, but the `/dev/dri` mount in `jellyfin.yaml` is still commented out until hardware transcoding is enabled.

## Navidrome stack

Managed with Kustomize in `manifests/applications/navidrome/`. Navidrome stays up; slskd and DroppedNeedle sleep after 30 minutes. A `slskd-manual-import` CronJob moves completed downloads into the music library.

Lidarr, qBittorrent Music, and MusicGrabber manifests are still there, but their replicas are set to 0 in the kustomization. Navidrome is reachable on LAN and over Tailscale.
