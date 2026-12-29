# Longhorn Storage Engine (`resources/operators/longhorn/`)

Longhorn is a lightweight, reliable, and powerful distributed block storage system for Kubernetes. It aggregates local storage from designated nodes and provisions persistent volumes (PVCs) for applications in the cluster.

This folder holds the **operator chart, recurring backup jobs, and the backup credential secret**. The Longhorn UI `IngressRoute` and the S3 `BackupTarget` live in [platform/longhorn/](../../platform/longhorn/README.md).

## Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | The `HelmChart` custom resource deploying Longhorn from `charts.longhorn.io`, configured with node selectors, the `storage-macvlan-eth0` storage network, and the default S3 backup target. |
| [recurring-jobs.yaml](recurring-jobs.yaml) | `RecurringJob` resources: `backup-hourly`, `backup-daily`, `backup-weekly`, `snapshot-cleanup`, `snapshot-delete`, and `filesystem-trim` for volumes in the `default` and `rca-daily` groups. |
| [manual-backup-trigger.yaml](manual-backup-trigger.yaml) | Example `Snapshot` + `Backup` pair to trigger a one-off backup of a specific volume. |
| [secrets.sops.yaml](secrets.sops.yaml) | SOPS-encrypted `longhorn-backup-secret` (S3 credentials for the backup target). |
| [kustomization.yaml](kustomization.yaml) | Kustomize entrypoint for this folder. |
