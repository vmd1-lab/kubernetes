# Cluster `vmd1` (`clusters/vmd1/`)

This folder is the **Flux entrypoint for the `vmd1` k3s cluster**. It declares the GitOps reconciliation layers as Flux `Kustomization` resources. Flux reconciles the cluster by applying this folder; each layer below points at a sub-tree of [resources/](../../resources/README.md).

## Files

| File | Description |
| :--- | :--- |
| [kustomization.yaml](kustomization.yaml) | Kustomize entrypoint; references `flux-system/` and the 15 Flux Kustomization manifests. |
| [node-labels.yaml](node-labels.yaml), [namespaces.yaml](namespaces.yaml), [crds.yaml](crds.yaml) | Foundation layers (no SOPS, 2m timeout; `node-labels` has `wait: false`). |
| [operators.yaml](operators.yaml) | Operators layer, with SOPS decryption. |
| `<group>.yaml` (10) and [edge.yaml](edge.yaml) | One Flux `Kustomization` per purpose group: `./resources/<group>`, `dependsOn: operators`, SOPS decryption, 5m timeout. |
| [flux-system/](flux-system/README.md) | Flux bootstrap manifests (components + GitRepository sync), reconciled by Flux. |

> Every layer uses `interval: 10m` and `prune: true`; all but `node-labels` use `wait: true`. Objects that must never be deleted by a prune (Namespaces, CRDs, Nodes) carry `kustomize.toolkit.fluxcd.io/prune: disabled`. To move objects between Kustomizations, pause pruning on the source in git first; see docs/history/flux-layer-split-2026-10-25.md (project wiki).
