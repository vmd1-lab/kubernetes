# oauth2-proxy (`resources/auth/oauth2-proxy/`)

oauth2-proxy provides Traefik ForwardAuth for every protected domain, using [Authelia](../authelia/README.md) (`identity.vmd1.homelab`) as the OIDC provider. It replaces the `authentik-auth` middleware.

## Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | per domain a Deployment (2 replicas), ClusterIP Service on `:4180`, and a Traefik `forwardAuth` Middleware. |
| [ingressroute.yaml](ingressroute.yaml) | Traefik `IngressRoute` exposing `/oauth2/` on each `secure.<domain>` host. |
| [secrets.sops.yaml](secrets.sops.yaml) | SOPS-encrypted Secret `oauth2-proxy-secrets` (client secret and cookie secret per domain). |
| [kustomization.yaml](kustomization.yaml) | Kustomize entrypoint. |

## Design Decisions

- **One instance per domain**: each Deployment has a fixed `--redirect-url=https://secure.<domain>/oauth2/callback`, `--cookie-domain=.<domain>` and `--whitelist-domain=.<domain>`. Authelia matches redirect URIs exactly, so a fixed callback host per domain keeps Authelia at four registered callbacks, and a new protected host needs no Authelia change.
- **`static://202` upstream**: unauthenticated requests get a redirect to Authelia (`--skip-provider-button`); authenticated requests get `202` plus `X-Auth-Request-*` headers, which is what Traefik's `forwardAuth` needs. `--reverse-proxy` makes oauth2-proxy derive the return URL from `X-Forwarded-*`.
- **Stateless cookie sessions** (`--session-cookie-minimal`, 12h expiry, no refresh): replicas are interchangeable and no session store is needed. A shared cookie secret per domain is used by both replicas.
- **PKCE S256** is enabled and required by the matching Authelia client.
- **Group gate**: each instance also sets `--allowed-group=Domain: <domain>` (lldap group, from the ID token `groups` claim) as a second check behind Authelia's per-client policy.
- **Only `/oauth2/*` is routed** on the `secure.<domain>` hosts; everything else there 404s.
- **Hardened pods**: non-root, read-only root filesystem, all capabilities dropped.
- **Home-only for now**: pods run in `uk-home`; nothing is scheduled on the ingress/edge nodes.
