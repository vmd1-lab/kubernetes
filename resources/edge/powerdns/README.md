# PowerDNS Authoritative Server

PowerDNS is the authoritative DNS server on the ingress nodes. Each ingress node runs a secondary of a hidden primary in uk-home (see [Primary / secondary](#primary--secondary)). It steers clients (e.g. for `ingress.vmd1.homelab`) to the closest healthy edge node (UK, Europe or India) with LUA records.

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [secondary.yaml](secondary.yaml) | DaemonSet `powerdns-secondary`, the public name servers. |
| [primary/](primary) | The hidden primary, the controllers that write to it, and their ServiceAccount ([rbac.yaml](primary/rbac.yaml)). |
| [lan-dns.yaml](lan-dns.yaml) | CoreDNS for tailnet-only LAN and event names. |
| [secrets.sops.yaml](secrets.sops.yaml) | SOPS-encrypted Secret `powerdns-secrets` holding `PDNS_API_KEY`, a random 64-character hex key. |
| [kustomization.yaml](kustomization.yaml) | Generates ConfigMap `powerdns-shadow-zones` from `shadow-zones/` (no name hash, so a zone edit does not restart the DNS pods). |
| [shadow-zones/](shadow-zones) | **Generated, do not edit:** the rrsets JSON the primary loads and the secondaries' `named.secondary.conf`. Rendered by [`dns/shadow/render.js`](../../../../dns/README.md#shadow-zones-for-tailnet-split-dns) from the DNSControl source. |
