# OCI Controller Secrets (`resources/operators/oci-controller/`)

This folder holds the **shared SOPS-encrypted secrets** for the `oci-controller` namespace. It contains no workloads itself — the controllers that consume these secrets are [oci-reboot](../../oci/oci-reboot/README.md) and [oci-port-controller](../oci-port-controller/README.md).

## Files

| File | Description |
| :--- | :--- |
| [secrets.sops.yaml](secrets.sops.yaml) | SOPS-encrypted (Age) secrets for the `oci-controller` namespace. |
| [kustomization.yaml](kustomization.yaml) | Kustomize entrypoint that includes `secrets.sops.yaml`. |

## Secrets

Per docs/manifests.md (project wiki), the encrypted file contains:

| Secret | Purpose |
| :--- | :--- |
| `node-ssh-key` | Private SSH key used by `oci-port-controller` to reach node host firewalls. |
| `oci-credentials-<region>` | OCI API credentials for the UK London (`zeus-01`, `zeus-02`) region. |
| `oci-credentials-<region>` | OCI API credentials for the India West (`ares-01`, `ares-02`) region. |
| `oci-credentials-<region>` | OCI API credentials for the EU Marseille (`hera-01`, `hera-02`) region. |
