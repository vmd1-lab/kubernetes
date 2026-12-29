# Home Assistant

Home Assistant is a home automation platform running locally in the cluster. It integrates smart home components and runs a file manager sidecar to permit direct configuration edits.

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | Defines the namespace, deployment running `home-assistant` (with a `filebrowser` sidecar container), PVC, services, and two Traefik `IngressRoute` records. |
| [migrate.ps1](migrate.ps1) | A PowerShell migration script that waits for the seed pod, copies local configuration data via `kubectl cp` into the cluster PVC, and then scales up the Home Assistant deployment. |

| [config-sync.yaml](config-sync.yaml) | Nightly CronJob that snapshots the non-secret config to git (see [Config sync to git](#config-sync-to-git)). |
| [config-sync/](config-sync/) | The sync script, the allowlisting snapshot script and GitHub's pinned host keys. |
| [config-sync-secret.sops.yaml](config-sync-secret.sops.yaml) | SOPS-encrypted SSH deploy key with write access to `vmd1-lab/home-assistant` only. |
