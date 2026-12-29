# Multus CNI (`resources/operators/multus/`)

This folder deploys the **Multus CNI meta-plugin** (via the `rke2-multus` Helm chart) plus the network attachment definitions that enable secondary interfaces for cluster workloads.

## Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | HelmChart for `rke2-multus` (with `whereabouts` IPAM enabled) and the `NetworkAttachmentDefinition` `storage-macvlan-eth0` in `longhorn-system`. |
| [kustomization.yaml](kustomization.yaml) | Kustomize entrypoint for this folder. |

## Usage

To attach a pod to the storage network:

```yaml
metadata:
  annotations:
    k8s.v1.cni.cncf.io/networks: storage-macvlan-eth0
```
