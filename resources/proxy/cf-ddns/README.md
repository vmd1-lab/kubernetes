# Cloudflare Dynamic DNS (cf-ddns)

This component periodically checks the public IP address of the home network and updates a Cloudflare A record (`home.d-ingress.vmd1.homelab`) accordingly. This ensures the cluster's ingress is always reachable dynamically.

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | Declares Secret containing API credentials, ConfigMap containing the bash/sh updater script, and the CronJob scheduling the checks. |

## Design Decisions

- **CronJob-based Triggering**: Leverages a K8s `CronJob` resource running every 5 minutes rather than keeping a long-running pod active, saving cluster resources.
- **Alpine & Shell Injection**: Uses a lightweight base image (`alpine:3.20`), installs runtime dependencies (`curl` and `jq`) on startup, and mounts the update logic directly via a ConfigMap.
- **Idempotency**: The shell script fetches the current value of the target DNS record and only pushes updates (via Cloudflare `PATCH` API) if the actual public IP differs from the DNS record.
