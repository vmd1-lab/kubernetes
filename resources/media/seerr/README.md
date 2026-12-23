# Seerr

Request management at `seerr.vmd1.homelab` (tailnet only). Approved requests are sent to [vodbridge](../vodbridge/README.md) by webhook; there is no Radarr or Sonarr.

| File | Description |
| :--- | :--- |
| [seerr.yaml](seerr.yaml) | K3s `HelmChart`: 2 Gi `longhorn-single-replica` config volume, prefers `hades-02`. |
| [ingressroute.yaml](ingressroute.yaml) | Route to `seerr-seerr-chart:80`. |

Set up in the Seerr UI (stored in its config volume, not in git):

1. Sign in with Jellyfin at `http://jellyfin.media.svc:8096` and enable the Movies (`/media/films`) and Shows (`/media/tv`) libraries. Add no Radarr or Sonarr server.
2. Settings > Notifications > Webhook: enable it, URL `http://vodbridge.media.svc:8080/hook/seerr`, Authorization Header = vodbridge's `API_KEY`, keep the default JSON payload, and select **Request Approved**, **Request Automatically Approved** and **Request Declined**.
