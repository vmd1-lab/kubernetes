# Ntfy Notification Service

Ntfy (pronounced "notify") is a simple HTTP-based pub-sub notification service. It allows the sending of desktop notifications, mobile alerts, and emails from scripts or apps using simple curl POST commands.

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | Defines two PersistentVolumeClaims for cache and auth files, Deployment running `binwiederhier/ntfy:latest`, HTTP Service, `LoadBalancer` SMTP Service, and Traefik `IngressRoute`. |
| [secrets.sops.yaml](secrets.sops.yaml) | SOPS-encrypted ConfigMap `ntfy-server-config` containing the server configuration, SMTP relay password, WebPush private key, and ACL user credentials. |

## Design Decisions

- **State Separation**: Spreads data storage into two separate PVCs: a transient cache volume and a highly guarded authentication volume.
- **Embedded Access Control Lists (ACLs)**: Configured with `auth-default-access "deny-all"` to restrict topic access by default. Custom ACL permissions define read-only, write-only, and read-write mappings for user accounts (e.g. `admin`, `worker`, `user2`) matching specific topic patterns (like `alerts-*`, `iot-*`, `up*`).
- **SMTP Gateway**: Exposes an SMTP receiver on port `25` utilizing a `LoadBalancer` service type to process inbound emails, translating them directly to push notifications.
- **Behind Proxy Flag**: Configured with `behind-proxy true` to trust headers set by Traefik and accurately extract client remote IPs.
