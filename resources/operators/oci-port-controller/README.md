# OCI Port Controller (`resources/operators/oci-port-controller/`)

The `oci-port-controller` opens specified TCP/UDP ports in OCI subnet security lists (and, for the legacy non-image nodes, host `iptables` over SSH) from `FirewallRule` objects of `type: OCI`.

## Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | ServiceAccount, ClusterRole & Binding (`firewallrules`, `ociportrules` and their status), and the Deployment, which runs the image `ghcr.io/vmd1-lab/oci-port-controller` (pinned by digest, built in [vmd1-lab/oci-port-controller](https://github.com/vmd1-lab/oci-port-controller); runs as root because it reads the 0600 SSH key). Unit tests: `python3 -m unittest test_controller` in that repo. |
| [kustomization.yaml](kustomization.yaml) | Kustomize entrypoint for this folder. |
| [secrets.sops.yaml](../oci-controller/secrets.sops.yaml) | Shared SOPS-encrypted secrets (`node-ssh-key`, `oci-credentials-<region>*`) — see [oci-controller/](../oci-controller/README.md). |

## Namespace

`oci-controller`
