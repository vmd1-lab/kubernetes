# Authelia (`resources/auth/authelia/`)

Authelia is the cluster-wide OpenID Connect 1.0 provider, served at `identity.vmd1.homelab`. It replaces the former Authentik deployment and the former QEComp-only Authelia instance. Authelia's own ForwardAuth is **not** used: Traefik forward-auth is handled by [oauth2-proxy](../oauth2-proxy/README.md), which is an OIDC client of this instance. Apps with native OIDC support are registered as their own clients (see [OIDC Clients](#oidc-clients)). This is separate from the QEComp-only Authelia in [qecomp](../../projects/qecomp/README.md).

## Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | ConfigMap `authelia-config`, Deployment `authelia` (1 replica, prefers hades-02), ClusterIP Service on `:9091`. |
| [ingressroute.yaml](ingressroute.yaml) | Traefik `IngressRoute` for `identity.vmd1.homelab` (covered by the `*.vmd1.homelab` wildcard certificate). |
| [secrets.sops.yaml](secrets.sops.yaml) | SOPS-encrypted Secret `authelia-secrets`. |
| [kustomization.yaml](kustomization.yaml) | Kustomize entrypoint. |

## Design Decisions

- **lldap backend**: users and groups come from lldap (`implementation: lldap`, base DN `dc=kmnet,dc=uk`), so passwords and group membership are shared with everything else that uses lldap. Authelia holds no user database of its own.
- **Stateless pods**: storage is PostgreSQL (CNPG) and sessions are in Redis (database index `5`), so both replicas are interchangeable and there is no PVC.
- **Config templating**: `X_AUTHELIA_CONFIG_FILTERS=template` lets the config read the SMTP username and the OIDC signing key from the mounted Secret instead of embedding them in the ConfigMap.
- **Authorization policies**: each oauth2-proxy client has its own policy (`domain_<slug>`) that allows only members of the matching lldap group `Domain: <domain>` (`two_factor`, deny everyone else), so access to one domain never implies another. Every other client has its own policy named `<app>_users` that allows only members of specific lldap groups (see the table below); Grafana requires `two_factor`, the rest `one_factor`. Vaultwarden uses the built-in `one_factor` policy (any lldap user). Tighten or loosen per client in `identity_providers.oidc.authorization_policies`.
- **Claims policy**: the `default` claims policy puts `email`, `email_verified`, `preferred_username`, `groups` and `name` into the ID token, which oauth2-proxy reads for headers.
- **`enableServiceLinks: false`**: the Service is named `authelia`, so Kubernetes would otherwise inject `AUTHELIA_*` variables that collide with Authelia's env-based config and crash-loop the pod (same issue as the qecomp instance).
- **Token endpoint auth method matters**: Authelia rejects a client that authenticates with a method other than the one registered (`invalid_client`, "Client authentication failed"). BookOrbit, Jellyfin and Home Assistant use `client_secret_post` (SFTPGo uses `client_secret_post` too, and sends no PKCE challenge, so its client has `require_pkce: false`); the others use `client_secret_basic`. If a new app fails at the token exchange, read the Authelia log: it names the method the app actually used.
- **Config changes need a restart**: the ConfigMap is mounted as a file, so after Flux applies a change run `kubectl -n authelia rollout restart deploy/authelia`.
- **Image pinned** to `authelia/authelia:4.39.28`.
