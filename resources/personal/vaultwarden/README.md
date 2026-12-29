# Vaultwarden (Bitwarden Server)

Vaultwarden is an alternative Bitwarden server API implementation written in Rust. It provides a lightweight backend compatible with official Bitwarden clients, integrating with CNPG PostgreSQL and Authelia for SSO.

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | Defines Deployment running `vaultwarden/server:latest`, Service, and Traefik `IngressRoute`. |
| [secrets.sops.yaml](secrets.sops.yaml) | SOPS-encrypted Secret `vaultwarden-secrets` (stores `DATABASE_URL` and `ADMIN_TOKEN`), Secret `vaultwarden-keys` (RSA signing key), and ConfigMap `vaultwarden-config` (`config.json` with SSO credentials, admin token, and SMTP credentials). |

## Design Decisions

- **PostgreSQL Database Backend**: Configured with `DATABASE_URL` pointing to the cluster's CloudNativePG cluster. This ensures that all login credentials, vaults, and configuration records are fully replicated and backed up off-instance, allowing Vaultwarden to operate as a stateless workload.
- **SSO Integration**: Configured with OIDC authentication pointing to the [Authelia](../../auth/authelia/README.md) OIDC authority (`https://identity.vmd1.homelab`, client `vaultwarden`) to permit Single Sign-On (SSO) login.
- **Strict Registration Limits**: Disables new signups (`"signups_allowed": false`) to prevent unauthorized public registrations, while leaving organization invitations open (`"invitations_allowed": true`).
- **SMTP relaying**: Connects to SMTP2Go using encrypted STARTTLS over port 587 for dispatching secure 2FA tokens, organizational invitations, and vault sharing emails.
- **Admin panel**: `/admin` is protected by Vaultwarden's own `ADMIN_TOKEN` prompt only (the Authelia forward-auth that used to sit in front of it was removed together with the separate `/admin` route; the whole host is tailnet-only).
- **Tailnet only**: the single route has the `tailnet-only` middleware first ([proxy/traefik](../../proxy/traefik/README.md)), so the web vault, the Bitwarden clients and `/admin` are all reachable only with Tailscale on; everyone else gets the branded 403. Devices need Tailscale to sync.
