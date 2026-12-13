# Migrating off Longhorn to local-path

Status: **completed** on 2026-12-13. Longhorn was removed and every PVC now
lives on `local-path` on `talos-worker1`. This document records what was done,
how it was verified, and how to operate the new setup.

## Why

Longhorn used ~1.2 GiB of RAM across `instance-manager`, managers and CSI pods on
three 4 GiB nodes. All Longhorn replicas already lived on the single data disk of
`talos-worker1`, so there was no redundancy to lose. `local-path` uses almost no
RAM and simply stores each volume in a directory on that same disk.

An NFS option was evaluated (it would keep RWX) but it required rebuilding the
Talos image with the `siderals/nfsd` extension and rebooting a worker. The
cluster did not need RWX: every consumer can run on `talos-worker1`.

## Current layout

| Item | Value |
|---|---|
| StorageClass | `local-path` (default, `reclaimPolicy: Retain`, `WaitForFirstConsumer`) |
| Provisioner | `local-path-provisioner` v0.0.30 in `local-path-storage` |
| Data root | `/var/mnt/longhorn/local-path` on `talos-worker1` |
| Disk | Talos `UserVolumeConfig` `longhorn`, 450 GiB virtio disk (`vdb`) |
| Node pinning | Every local-path PV carries node affinity for `talos-worker1` |

The Talos volume is still called `longhorn` and still mounts at
`/var/mnt/longhorn`. Only the Kubernetes storage layer changed, so no Talos
change or reboot was needed (see `cluster/longhorn-disk.yaml`).

`local-path` uses `Retain`: deleting a PVC leaves the PV and its directory
behind on purpose. Remove leftover PV objects and directories by hand after
confirming they are no longer needed.

## Volume map

| Namespace | Old PVC (Longhorn) | New PVC (local-path) |
|---|---|---|
| jellyfin | jellyfin-media | jellyfin-media-local |
| jellyfin | jellyfin-config | jellyfin-config-local |
| jellyfin | qbittorrent-config | qbittorrent-config-local |
| jellyfin | radarr-config | radarr-config-local |
| jellyfin | sonarr-config | sonarr-config-local |
| jellyfin | prowlarr-config | prowlarr-config-local |
| navidrome | music | music-local (150Gi) |
| navidrome | navidrome-data | navidrome-data-local |
| navidrome | lidarr-config | lidarr-config-local |
| navidrome | qbittorrent-music-config | qbittorrent-music-config-local |
| navidrome | slskd-config | slskd-config-local |
| navidrome | droppedneedle-config | droppedneedle-config-local |
| navidrome | droppedneedle-cache | droppedneedle-cache-local |
| navidrome | droppedneedle-plugins | droppedneedle-plugins-local |
| navidrome | musicgrabber-config | musicgrabber-config-local |
| navidrome | musicgrabber-data | musicgrabber-data-local |
| navidrome | musicgrabber-cache | musicgrabber-cache-local |
| garage | data-garage-0 | data-garage-0 |
| garage | meta-garage-0 | meta-garage-0 |
| nihongokil | nihongokil-db-1 | nihongokil-db-1 |

Garage and CNPG keep the same PVC names because the StatefulSet/Cluster
controller generates them; the StorageClass in the template/values changed
instead. Both objects had to be recreated (their volume claim templates are
immutable).

## Migration procedure that was used

General rules:

1. Turn off Argo CD auto-sync first so it cannot recreate Longhorn PVCs.
2. Stop every writer before copying. Never copy a live database or LMDB store.
3. Copy old -> new with rsync inside a pod that mounts both.
4. Verify with `rsync --checksum --dry-run --itemize-changes` (empty output =
   identical) and compare file counts.
5. Only then point workloads at the new PVC and start them.
6. Delete the old Longhorn copies only at the very end.

Practical notes:

- Copy pod: `instrumentisto/rsync-ssh:latest`, `nodeSelector` on
  `talos-worker1`.
- Use `rsync -aHA --numeric-ids`. Do **not** use `-X`: SELinux xattrs on the
  Longhorn volumes cannot be set on the destination and rsync aborts with
  `security.selinux ... Permission denied (13)`.
- Jellyfin media contains a 50 GB sparse MKV; the destination expands to its
  real ~83 GB size. Allow for that when checking free space.
- `kubectl apply -k` and raw `kubectl apply -f` use the current context
  namespace. Always pass `-n <namespace>` explicitly. Applying the Jellyfin
  stack once without `-n jellyfin` created duplicate workloads in `default`
  that wrote into the new volumes; they were stopped and the configs re-copied
  before cutover.

### Jellyfin

1. Scale the `jellyfin` namespace to 0.
2. Create `*-local` PVCs and run the copy pod for all six volumes.
3. Back up the five config volumes to the Proxmox NVMe host:
   `tar -C /old/<vol> -czf - . | ssh root@192.168.1.5 'cat > ...'`.
4. Verify all volumes, then `kubectl apply -k manifests/applications/jellyfin -n jellyfin`
   and scale the deployments back up.

### Navidrome

1. Scale all deployments to 0 and suspend the `slskd-manual-import` CronJob.
2. Copy the ten small volumes and `music` (77 GB on Longhorn).
3. Verify, apply the manifests, start the deployments, unsuspend the CronJob.

### Garage

Garage keeps metadata in LMDB, so it must be stopped.

1. Scale the StatefulSet to 0.
2. Copy `meta-garage-0` and `data-garage-0` to temporary local-path PVCs.
3. Back up the old volumes as tarballs to the Proxmox NVMe host.
4. Delete the StatefulSet and the old PVCs, create the new empty PVCs with the
   same names, copy again from the temporary PVCs, verify.
5. Render the chart with the updated values and apply the StatefulSet:
   `helm template garage garage --repo https://garagehq.deuxfleurs.fr/_helm --version 0.10.7 -n garage -f manifests/infra/garage/values-prod.yaml`
6. Verify with `/garage status`, `/garage bucket list`, `/garage bucket info nihongo-audio`.
   The `Error while publishing node to Kubernetes: 404` log line is the missing
   Kubernetes discovery CRD and is harmless.

### Postgres (nihongokil)

A logical dump was used, not a physical copy of the running data directory.

1. Scale the nihongokil deployments to 0.
2. `kubectl exec nihongokil-db-1 -- pg_dumpall -U postgres > nihongokil.sql`
   and copy the dump to the Proxmox NVMe host.
3. Validate the dump by restoring it into a throwaway PostgreSQL 16 pod and
   comparing table/row counts with the live database.
4. Delete the CNPG `Cluster`, which also deletes its PVC.
5. Apply the chart with `database.storage.storageClass: local-path`.
6. Restore the data section into the new `nihongo_cbt` database:
   `kubectl exec -i nihongokil-db-1 -c postgres -- psql -U postgres -d nihongo_cbt < nihongokil-data.sql`
   (roles and `CREATE DATABASE` already exist on the new cluster, so only the
   data section is replayed).
7. Compare counts (`users=5`, `exams=10`, `attempt_items=370`,
   `exam_attempts=9`, 19 tables) and start the deployments.

### Final cutover

1. Make `local-path` the default StorageClass and remove the default annotation
   from `longhorn`.
2. Remove `argocd/prod/infra/longhorn-application.yaml` and
   `manifests/infra/longhorn/`.
3. Delete the Longhorn Argo application and the `longhorn-system` namespace.
4. Re-enable Argo CD auto-sync, root applications first, then children.
5. Confirm every application is `Synced`/`Healthy` and check
   `kubectl top nodes` for the RAM drop.

## Verification

- Jellyfin media: file counts match and `rsync --checksum --dry-run` reports 0
  differences; all five config volumes likewise.
- Navidrome: `music` and all config volumes verified the same way.
- Garage: 0 checksum differences; cluster healthy; `nihongo-audio` still has
  157 objects / 14.1 MB.
- Postgres: same table and row counts as before the migration.
- Backups kept on the Proxmox NVMe host in
  `/var/lib/vz/backup/cutover-2026-12-13/` (not on the same physical disk as
  the cluster data): the Jellyfin config tarballs, the Garage tarballs and the
  SQL dump.

## Rollback

Before Longhorn was removed, rollback meant pointing the workloads back at the
old `<name>` PVCs and re-enabling sync. After removal there is no Longhorn, so
rollback is restore-from-backup:

- Config volumes and Garage: untar the NVMe tarballs into a new local-path PVC.
- Postgres: restore the SQL dump into a fresh cluster.
- Media/music: re-downloadable; Jellyfin/Navidrome can rebuild their libraries.

## Gotchas

- A pod that mounts a local-path PVC is pinned to that PV's node. If
  `talos-worker1` is down, those pods cannot start anywhere else.
- Local-path volumes are not replicated. The 450 GiB disk is the only copy;
  back up anything that is not re-downloadable.
- `Retain` means deleting a PVC does not delete data. Clean up PVs and the
  `/var/mnt/longhorn/local-path/pvc-*` directories deliberately.
- `kubectl apply` without `-n` is the most common way to break this setup.
