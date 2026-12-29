# Scripts (`_scripts/`)

This folder contains standalone helper scripts used when operating the cluster or repository. They are **not** deployed into the cluster by Flux.

## Files

| File | Description |
| :--- | :--- |
| [apply-secrets.sh](apply-secrets.sh) | Decrypts and applies SOPS-encrypted `secrets.sops.yaml` files to the cluster. |
| [apply-k3s-config.sh](apply-k3s-config.sh) | Diffs or installs the k3s control-plane config from [../resources/k3s-config/](../resources/k3s-config/README.md) over SSH (never restarts k3s). |
| [slim-node.sh](slim-node.sh) | Removes snapd, apport, ModemManager, udisks2 and fwupd from a small Ubuntu node over SSH (dry run by default; refuses if apt would remove anything protected). |
| [load-test.js](load-test.js) | [k6](https://k6.io) load-test script that hammers the ingress edge nodes and asserts latency/error thresholds. |

## apply-secrets.sh

Helper script for working with the repository's [SOPS-encrypted secrets](../../.sops.yaml).

```bash
_scripts/apply-secrets.sh --dry-run   # validate all secrets client-side (no cluster changes)
_scripts/apply-secrets.sh --diff      # show diff between SOPS secrets and live cluster state
_scripts/apply-secrets.sh --apply     # decrypt and apply to the cluster (default)
```

- Discovers every `secrets.sops.yaml` under `resources/` and pipes the decrypted output into `kubectl`.
- Requires the Age key (`SOPS_AGE_KEY_FILE` or `~/.config/sops/age/keys.txt`) and a working `kubectl` context.
- Note: SOPS decryption happens automatically in-cluster via Flux, so this script is only needed for manual/one-off operations.
