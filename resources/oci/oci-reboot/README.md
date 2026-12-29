# OCI Reboot Controller (oci-reboot)

The OCI Reboot Controller is a Python-based custom Kubernetes controller. It monitors the health of Oracle Cloud Infrastructure (OCI) instances running in the cluster and triggers hardware-level reboots via OCI API calls if a node remains unresponsive (NotReady) for too long.

## Namespace

`oci-controller`

## Breakdown of Files

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | Defines the `oci-controller` namespace, ServiceAccount, ClusterRole/Binding for node access, Secrets containing OCI credentials, and the deployment, which runs the image `ghcr.io/vmd1-lab/oci-reboot-controller` (pinned by digest, built in [vmd1-lab/oci-reboot-controller](https://github.com/vmd1-lab/oci-reboot-controller); non-root, UID 65532). |

## Design Decisions

- **In-Cluster Python Agent**: Runs as a single pod watching the Kubernetes API node resources.
- **Node-to-Account Mapping**: Scalable schema that allows binding specific credentials to specific nodes based on node label `oci-account=<account-name>` mapping to secret name `oci-credentials-<region><account-name>`.
- **Safety Cooldown Guard**: Implements a 20-minute cooldown (`COOLDOWN_SECONDS=1200`) and requires a node to be in `NotReady` state for at least 600 seconds before initiating an OCI RESET command, preventing reboot loops during transient API network hiccups.
