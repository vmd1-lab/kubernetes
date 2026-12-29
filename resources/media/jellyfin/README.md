# Media Stack (Jellyfin)

This directory manages Jellyfin, the homelab streaming server. Seerr (request management) and the download agent were removed; they can be restored from git history.

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [jellyfin.yaml](jellyfin.yaml) | Deploys Jellyfin via a K3s HelmChart CRD, defining config paths, resources, and dotnet runtime properties. |
| [ingressroute.yaml](ingressroute.yaml) | Traefik `IngressRoute` for `jellyfin.vmd1.homelab`. |

## Design Decisions

- **Scheduling**: pinned to `hades-02` for its GPU; [vodbridge](../vodbridge/README.md) follows it because the media volume is single-attach.
- **Resource Tuning**: Dotnet garbage collection (`DOTNET_GCDynamicAdaptationMode=1`, `MALLOC_TRIM_THRESHOLD_=100000`) is tuned to minimize inactive memory consumption.
- **SSO**: Jellyfin signs in through Authelia using the SSO Authentication plugin (see [Jellyfin SSO](#jellyfin-sso)).
- **Requests and downloads**: [Seerr](../seerr/README.md) and [vodbridge](../vodbridge/README.md) replace the old download agent. vodbridge writes to the folders of the Movies (`/media/films`) and Shows (`/media/tv`) libraries.
