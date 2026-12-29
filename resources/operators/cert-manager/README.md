# Cert-Manager

Cert-Manager automatically provisions, renews, and manages TLS certificates in the cluster. It leverages ACME through Let's Encrypt using Cloudflare DNS-01 validation.

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | Defines the HelmChart custom resource that deploys `cert-manager` version `v1.20.2` in the `cert-manager` namespace. |
| [cluster-issuer.yaml](cluster-issuer.yaml) | Configures a Cluster-wide Issuer `letsencrypt-cloudflare` using the Let's Encrypt ACME server and DNS-01 challenge solving via Cloudflare, requesting the 45-day `tlsserver` profile. |
| [certificate.yaml](certificate.yaml) | Deploys a wildcard certificate request (`cluster-wildcard-tls`) for multiple domains (`vmd1.homelab`, `vmd1.homelab`, `vmd1.homelab`, `vmd1.homelab` and their wildcards) targeting the `traefik` namespace. |

## Design Decisions

- **DNS-01 Challenge**: Used instead of HTTP-01 to allow wildcard certificates and to request certificates without exposing internal DNS/ports to the public internet.
- **Custom Recursive Nameservers**: Formatted with values `XXX.XXX.XXX.XXX:53,XXX.XXX.XXX.XXX:53` to bypass potentially buggy local network DNS resolvers during self-check validation loops.
- **Unified Secret Storage**: Secret generated is placed directly in the `traefik` namespace (`cluster-wildcard-tls`), which allows Traefik to instantly mount it for TLS termination.
