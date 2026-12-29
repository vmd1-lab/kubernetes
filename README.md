# Kubernetes Configurations (`kubernetes/`)

> **Note:** The legacy Docker deployment lives at [vmd1-lab/lab-compose](https://github.com/vmd1-lab/lab-compose).

This directory contains all the Kubernetes manifests, FluxCD GitOps definitions, and cluster operation scripts for the homelab cluster.

## Directory Structure

```
kubernetes/
├── clusters/                     <- Flux cluster definitions and entrypoints
│   └── vmd1/                     <- Primary cluster definition: one Flux Kustomization per layer/group
│       ├── flux-system/          <- Flux bootstrap manifests (reconciled by Flux)
│       ├── node-labels.yaml, namespaces.yaml, crds.yaml, operators.yaml
│       └── <group>.yaml          <- vpn, oci, proxy, auth, platform, observability, home, media, personal, projects, edge
├── resources/                    <- Manifests reconciled by Flux
│   ├── node-labels/, namespaces/, crds/, operators/   <- foundation, applied in order
│   └── <group>/                  <- purpose groups, each depending only on operators
└── _scripts/                     <- Standalone helper scripts (SOPS secret helper, load tests)
```
