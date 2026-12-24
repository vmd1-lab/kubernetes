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

## Services & Routers

- **Services**: `jellyfin` (ClusterIP: `8096`).
- **Ingress Routes**: `jellyfin.vmd1.homelab` -> `jellyfin` on port `8096`.

## Storage

- **Media**: the 200 Gi Longhorn volume `media` at `/media` ([storage](../storage/README.md)).
- **Config**: `jellyfin-config-longhorn` (`5Gi`), holding server metadata, images and user progress databases. The old `local-path` claim `jellyfin-config` is kept by hand as a fallback.

## Constraints & Scheduling

- **Node Selectors**: `kubernetes.io/hostname: hades-02`. Jellyfin does not fail over to `hades-01`.
- **Resource Limits**: request `50m` CPU, `256Mi` RAM; limit `2` CPU, `4Gi` RAM; one `gpu.intel.com/i915`.

## Hardware transcoding

VA-API on the HD Graphics 520 (Skylake) of `hades-02`, given to the pod by the [Intel GPU device plugin](../../platform/intel-gpu-plugin/README.md). The setting is in the config volume (Dashboard > Playback > Transcoding), not in this repo. HEVC 10-bit, VP9 and AV1 are decoded on the CPU: this GPU has no full hardware decoder for them.

## Jellyfin SSO

Jellyfin uses the SSO Authentication plugin (XXX.XXX.XXX.XXX, from the `https://raw.githubusercontent.com/9p4/jellyfin-plugin-sso/manifest-release/manifest.json` plugin repository) against the cluster-wide Authelia. The configuration is stored in the Jellyfin config volume, not in this repo:

- **Provider `authelia`** (`/config/plugins/configurations/SSO-Auth.xml`): issuer `https://identity.vmd1.homelab`, client ID `jellyfin` (registered in Authelia with `client_secret_post`), role claim `groups`, allowed roles `jellyfin` and `jellyfin_admin`, admin role `jellyfin_admin`, scheme override `https`, pushed authorization disabled. The client secret is in that file (plaintext counterpart: `jellyfin_oidc_client_secret` in the Authelia Secret).
- **Login button**: added through Dashboard > General > Branding (login disclaimer HTML plus a CSS line) with the Authelia logo; it links to `https://jellyfin.vmd1.homelab/sso/OID/start/authelia`.
- **LDAP removed**: the LDAP-Auth plugin is disabled. Existing users created through LDAP keep their accounts; they sign in through Authelia, which matches by username. A local administrator (`admin_local`) remains as a fallback. Accounts that must use a password (for example shared TV devices) need a local password set under Dashboard > Users.
- **Changing config**: edit the plugin's configuration and restart Jellyfin; the plugin reads it at startup.

## Network policy

Enrolled in `netpol-baseline` (these policies cover the whole `media` namespace: Traefik may reach 8096, Seerr's 5055 and vodbridge's 8080; Prometheus 8096) and `netpol-egress-public` (metadata providers and the SSO plugin's calls to `identity.vmd1.homelab`, which resolves to Cloudflare's public addresses from inside the cluster, checked 2026-11-02). The LAN, other nodes and the cloud metadata endpoint are blocked. Jellyfin is ClusterIP only, so no LAN-ingress rule is needed. See [policies/components](../../policies/components/README.md).

## Sign-in

SSO (Authelia, via the SSO-Auth plugin) finishes in a same-origin iframe, so the route uses `security-headers-sameorigin`.
