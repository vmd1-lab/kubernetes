# Cinepro

Cinepro is a media-aggregation API backend (`cinepro-core`) connecting to external movie APIs (TMDB) and caching results using the cluster's shared Redis server.

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | Defines the namespace, deployment (running 2 replicas of `cinepro-core`), service, and Traefik `IngressRoute` configuration for routing endpoints. |
| [secrets.sops.yaml](secrets.sops.yaml) | SOPS-encrypted Secret `cinepro-secrets` storing `TMDB_API_KEY`. |

## Design Decisions

- **Multi-replica Setup**: Deploys `2` replicas of `cinepro-core` to provide high availability and load balancing across cluster nodes.
- **In-Memory Cache Layer**: Configured with `CACHE_TYPE=redis` linking to the main Redis master. This avoids excessive TMDB API rate-limit usage by keeping metadata local.
- **Strict Endpoint Routing**: Traefik ingress rules route only `/v1/movies` and `/v1/tv` paths on `api.vmd1.homelab` to the application, restricting access to backend management endpoints.
