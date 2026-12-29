# BookOrbit (`resources/media/bookorbit/`)

BookOrbit is a self-hosted digital library and reading platform for ebooks, audiobooks, comics, and PDFs.

## Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | Deployment of BookOrbit app (`ghcr.io/bookorbit/bookorbit:latest`), Longhorn PVCs, and ClusterIP service on port 3000. |
| [ingressroute.yaml](ingressroute.yaml) | Traefik `IngressRoute` exposing `read.vmd1.homelab`. |
| [secrets.sops.yaml](secrets.sops.yaml) | SOPS-encrypted Secret `bookorbit-secrets` with database credentials, JWT secret, and bootstrap tokens. |
| [kustomization.yaml](kustomization.yaml) | Kustomize manifest for BookOrbit. |

## Design Decisions

- **PostgreSQL & pgvector Backend**: Uses shared CNPG cluster `pg-cluster` in namespace `cnpg` with `vector`, `uuid-ossp`, `pg_trgm`, and `unaccent` extensions enabled.
- **SSO through Authelia**: sign-in is delegated to the cluster-wide Authelia (OIDC provider `authelia`, client `bookorbit`, `client_secret_post`, PKCE). The provider is configured inside BookOrbit (Settings > OIDC / SSO, stored in its database, not in this repo): issuer `https://identity.vmd1.homelab`, scopes `openid profile email groups`, username claim `preferred_username`, and "Allow local account linking" on so existing local accounts attach by username. Auto-provisioning is off and no group-to-permission mappings are defined yet. `DISABLE_LOCAL_AUTH=true` removes the password form; to recover, unset it and redeploy. The Authelia policy `bookorbit_users` currently allows the lldap group `family`.
- **Single Replica Strategy**: Deployment uses strategy `Recreate` to ensure safe volume detachment on Longhorn RWO volumes.
