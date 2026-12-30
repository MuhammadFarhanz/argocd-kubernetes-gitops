# Storage and backups

All PVCs use `local-path`, backed by one 450 GiB virtio disk (`/dev/vdb`) on `talos-worker1`. It's mounted at `/var/mnt/longhorn` because that's the Talos volume name left over from when Longhorn was used.

Only `talos-worker1` has this disk, so every pod with a PVC lands there. The StorageClass uses `WaitForFirstConsumer` and `Retain`: deleting a PVC leaves the PV and its directory behind until you clean it up yourself.

## What uses the space

- `jellyfin-media-local` — 150 GiB request, currently around 340 GB used. Shared by Jellyfin, qBittorrent, Sonarr, and Radarr; all on `talos-worker1`. Downloads and library files are hardlinked for seeding, so `du` on `/data/downloads` looks huge but it shares space with `/data/media`.
- `music-local` — 150 GiB request, around 47 GB used. Shared by Navidrome, slskd, and DroppedNeedle.
- `data-garage-0` / `meta-garage-0` — 20 GiB and 2 GiB for Garage S3.
- Monitoring — `vmsingle` 5 GiB, `vlsingle` 5 GiB, Grafana 1 GiB.
- `nihongokil-db-1` — 5 GiB for Postgres.
- The rest are small app config volumes.

## Databases and backups

`nihongokil-db` is a single CloudNativePG Postgres cluster. Barman streams WAL archives and runs a daily base backup at 03:00 UTC to the Garage bucket `nihongokil-db-backups`, with 14 days retention.

Garage is a single-node S3-compatible store. It has two buckets:

- `nihongo-audio` — audio assets for Nihongokil
- `nihongokil-db-backups` — the Postgres backups above

## The catch

Everything is on one disk on one node. The Garage backups protect you from a bad migration or accidental delete, not from that disk dying. Copy the database dump to the Proxmox NVMe host (see [operations.md](operations.md)) or use Cloudflare R2 / Backblaze B2 if you want off-site copies.

Deleting a PVC does not free space because the PV uses `Retain`. Remove the PV and the surviving directory on `talos-worker1` manually after checking the backup.
