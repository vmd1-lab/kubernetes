# Tunnel Gateway

Server side of [`tunnel-agent`](https://github.com/vmd1-lab/tunnel-gateway/tree/main/agent): a deny-by-default `wstunnel` gateway at `wss://coordination.vmd1.homelab`. An agent on a server whose network blocks Tailscale dials out to it over HTTPS, and either carries Tailscale's own control-plane/DERP traffic through it (the unprivileged secret) or, as a last resort, reaches the homelab and exposes ssh through it (the privileged secret).

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | StatefulSet `tunnel-gateway` (2 replicas, one per `uk-home` node; upstream `ghcr.io/erebe/wstunnel` pinned by digest; read-only root FS; an init container and a sidecar that copy the restrictions in place), a Service for any replica, one Service per replica, and a PodDisruptionBudget (`minAvailable: 1`). |
| [controller.yaml](controller.yaml) | The `TunnelAgent` controller (ServiceAccount, Role, Deployment). Its code, [controller.py](https://github.com/vmd1-lab/tunnel-gateway/blob/main/controller/controller.py), is built in that repo into `ghcr.io/vmd1-lab/tunnel-controller` (pinned by digest here; Renovate raises it). |
| [bridge-rbac.yaml](bridge-rbac.yaml) | The controller's Role in the `tunnel-bridge` namespace (Secrets, Services, Deployments of the lab bridges). |
| [agents.yaml](agents.yaml) | The `TunnelAgent` objects: one per server running tunnel-agent. This is the only place an agent is added or removed. |
| [ingressroute.yaml](ingressroute.yaml) | Traefik routes on `websecure` only, priority 950000 (above the Cloudflare-only catch-all): `tunnel` (any replica), `tunnel-0` and `tunnel-1` (one replica each). |

All the code is in [vmd1-lab/tunnel-gateway](https://github.com/vmd1-lab/tunnel-gateway) (public): `agent/`, `bridge/`, `controller/` (with `sync.py`, which copies the restrictions Secret in place onto the file wstunnel watches, and `provision.template.sh`). This folder is only the deployment. `agent/scripts/*` below are run from a clone of that repo, against this cluster.

The CRD is in [`crds/tunnelagent`](../../crds/tunnelagent/README.md).
