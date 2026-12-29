# CloudNativePG (cnpg) (`resources/operators/cnpg/`)

CloudNativePG (CNPG) is an operator designed to manage PostgreSQL database clusters on Kubernetes. It automates replication, failover, backup, recovery, and updates for highly available Postgres deployments.

## Files

| File | Description |
| :--- | :--- |
| [operator.yaml](operator.yaml) | Full deployment of the CloudNativePG Operator (v1.25.0), including CRDs, ServiceAccounts, RBAC permissions, and manager deployment. |
| [manifest.yaml](manifest.yaml) | The PostgreSQL cluster `pg-cluster`: 1 instance (no replica), tuned parameters, bootstrap settings, scheduling rules, and S3-based WAL archiving/backup rules. |
| [scheduled-backup.yaml](scheduled-backup.yaml) | `ScheduledBackup` `pg-cluster-daily-backup` running daily at 00:00 (UTC). |
| [manual-backup-trigger.yaml](manual-backup-trigger.yaml) | A `Backup` resource used to perform a one-off database backup when applied. |
| [secrets.sops.yaml](secrets.sops.yaml) | SOPS-encrypted `cnpg-backup-secret` (S3 credentials for backup destinations) plus additional database secrets. |
| [kustomization.yaml](kustomization.yaml) | Kustomize entrypoint for this folder. |
