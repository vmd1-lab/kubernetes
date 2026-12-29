# Headlamp

Headlamp is an easy-to-use, extensible Kubernetes web UI. It provides a visual dashboard to manage, monitor, and configure resources within the cluster.

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | Full K8s manifest containing ServiceAccount, RBAC ClusterRoleBinding, Deployment (running Headlamp), Service, and Traefik `IngressRoute` configuration. |

## Design Decisions

- **Admin Service Account Integration**: Employs `-in-cluster` and `-unsafe-use-service-account-token` args, letting Headlamp authenticate via the cluster-admin service account (`headlamp`). This removes the need for users to manually input kubeconfigs or tokens to log in.
- **SSO Authentication Gate**: Secured behind the `oauth2-proxy-kmnet-uk` (oauth2-proxy + Authelia) middleware at the Traefik router level to prevent unauthorized access.

## Dependencies

- **oauth2-proxy**: oauth2-proxy namespace middleware `oauth2-proxy-kmnet-uk` is required to authenticate requests to the ingress.
- **K8s RBAC**: Relies on the default Kubernetes cluster-admin role mapping.
