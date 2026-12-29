# Tailscale Integration

Tailscale integrates the local Kubernetes cluster with a secure Tailscale overlay network (tailnet). This directory manages the Tailscale operator and a custom Python controller that automates Tailscale Connector and ProxyClass provisioning based on node geographic regions.

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [operator.yaml](operator.yaml) | Defines the HelmChart custom resource to deploy `tailscale-operator` version `1.104.2` into the `tailscale` namespace, with `apiServerProxyConfig.allowImpersonation` so the kubectl ProxyGroup can impersonate callers (there is no in-process proxy in the operator pod any more). |
| [rbac.yaml](rbac.yaml) | `ClusterRoleBinding` `tailnet-admins`: group `tailnet-admins` (added by the tailnet policy grant `tailscale.com/cap/kubernetes` for `group:admin`) is `cluster-admin`. Group names come from the policy, so this is the only place that decides what a tailnet identity may do in the cluster. |
| [apiserver-proxyclass.yaml](apiserver-proxyclass.yaml) | `ProxyClass` `k8s-api-uk-home`: pins the kubectl ProxyGroup's pods to `topology.kubernetes.io/zone: uk-home` and spreads them one per node (`topologySpreadConstraints` on hostname, `ScheduleAnyway`, so they spread when both nodes are up but can share one while the other is down), so both replicas sit on the home nodes (hades-01, hades-02) on purpose and not just because the cloud nodes are tainted. |
| [apiserver-proxygroup.yaml](apiserver-proxygroup.yaml) | `ProxyGroup` `k8s-api` (`type: kube-apiserver`, 2 replicas, tag `tag:k8s-apiserver`, hostname `k8s-api`): the dedicated kubectl proxy, advertised as a Tailscale Service so a replica can drain or fail without changing the URL. Replaced the in-process proxy that used to run in the operator pod. |
| [automation.yaml](automation.yaml) | Deploys a custom controller (`tailscale-region-controller`) including RBAC ServiceAccount and the Deployment. The controller runs the image `ghcr.io/vmd1-lab/tailscale-region-controller` (pinned by digest, built from [vmd1-lab/tailscale-region-controller](https://github.com/vmd1-lab/tailscale-region-controller)). |
