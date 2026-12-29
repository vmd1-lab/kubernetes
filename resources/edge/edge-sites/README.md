# Edge Sites (edge-services platform)

Deploys the CRD-driven edge serving platform: the `edge-operator`, and the stateless `DaemonSet/edge-sites` that serves every `EdgeSite` (static sites and Workers) from the ingress edge nodes. Source and design live in [vmd1-lab/edge-operator](https://github.com/vmd1-lab/edge-operator). It replaced the old `vmd1-dev` DaemonSet (a single baked image of `vmd1.homelab`); `vmd1.homelab` is now the `vmd1-dev` EdgeSite.

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [shared.yaml](shared.yaml) | `ServersTransport/edge-transport` and the `edge-retry` / `static-cache-headers` Middlewares that most apps' IngressRoutes reference. |
| [redirects.yaml](redirects.yaml) | `www.vmd1.homelab` -> `vmd1.homelab` permanent redirect (`Middleware/www-vmd1-dev-redirect` + `IngressRoute/vmd1-dev-www-redirect`). |
| [manifest.yaml](manifest.yaml) | `DaemonSet/edge-sites` (edge-agent + nginx + workerd, amd64 nodes, all taints tolerated, `emptyDir` content store, `edge-manifest` ConfigMap volume) and `Service/edge-sites` (`PreferSameZone`). |
| [operator-rbac.yaml](operator-rbac.yaml) | ServiceAccount, namespaced Role and RoleBinding for the operator (EdgeSites, Jobs, CronJobs, ConfigMaps, Secrets, Pods, DaemonSet patch, IngressRoutes). |
| [sites/](sites) | One `EdgeSite` manifest per hosted site (listed in `kustomization.yaml`); the serve config lives inline under `spec.serve`. See [`SITE-SETUP.md`](https://github.com/vmd1-lab/edge-operator/blob/main/SITE-SETUP.md). |
| [secrets.sops.yaml](secrets.sops.yaml) | SOPS-encrypted `Secret/edge-registry-creds` (registry login for the operator, Kaniko and the edge agents). |
| [operator-deployment.yaml](operator-deployment.yaml) | `Deployment/edge-operator` (1 replica, pinned to `uk-home`). |
