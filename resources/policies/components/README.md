# NetworkPolicy components

Reusable kustomize Components for default-deny networking (see `docs/cluster-hardening-plan.md`, PR 2). An app includes them from its own `kustomization.yaml`; no shared policy is edited when an app is added.

| Component | Adds | Use for |
| :--- | :--- | :--- |
| [netpol-baseline](netpol-baseline/README.md) | default-deny (Ingress + Egress), DNS egress, ingress from Traefik (the pod CIDR, see the component README) and Prometheus | every enrolled app |
| [netpol-egress-public](netpol-egress-public/README.md) | internet egress minus private, tailnet and link-local ranges | apps that call out (SMTP, APIs) |
| [netpol-db-client](netpol-db-client/README.md) | egress to the database namespaces by label | apps using CNPG or Redis |
| [netpol-egress-any](netpol-egress-any/README.md) | unrestricted egress (ingress stays denied) | probes, scanners, monitoring |
| [netpol-api-server](netpol-api-server/README.md) | egress to the Kubernetes API | operators, controllers, Headlamp |

Always include `netpol-baseline`; the others only add allows on top of it.
