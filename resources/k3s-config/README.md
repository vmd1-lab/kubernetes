# k3s config (`resources/k3s-config/`)

Canonical content of the k3s control-plane settings that Flux cannot apply because they live on the host. Audit logging was installed on hades-01 on 2026-10-26; secrets encryption is not installed yet. **Not reconciled by Flux**: [../../_scripts/apply-k3s-config.sh](../../_scripts/README.md) diffs and installs them over SSH.

## Files

| File | Installed as | Description |
| :--- | :--- | :--- |
| [config.yaml.d/10-audit-logging.yaml](config.yaml.d/10-audit-logging.yaml) | `/etc/rancher/k3s/config.yaml.d/10-audit-logging.yaml` | The API audit-log flags (appended to the existing `kube-apiserver-arg`). |
| [config.yaml.d/20-secrets-encryption.yaml](config.yaml.d/20-secrets-encryption.yaml) | `/etc/rancher/k3s/config.yaml.d/20-secrets-encryption.yaml` | `secrets-encryption: true`. Not installed unless `--with-encryption` is passed. |
| [config.yaml.d/30-leader-election.yaml](config.yaml.d/30-leader-election.yaml) | `/etc/rancher/k3s/config.yaml.d/30-leader-election.yaml` | 60 s lease / 45 s renew deadline for the in-process controller-manager, scheduler and cloud-controller-manager, so a node stall no longer ends in `leaderelection lost` and a k3s exit. See [hades-01 control plane stalls](#hades-01-control-plane-stalls). |
| [k3s.service.d/20-memory-protect.conf](k3s.service.d/20-memory-protect.conf) | `/etc/systemd/system/k3s.service.d/20-memory-protect.conf` | `MemoryLow=2G`, `OOMScoreAdjust=-900`: the kernel reclaims from pods before it swaps k3s. Needs `systemctl daemon-reload` before the restart. |
| [config.yaml.d/40-node-allocatable.yaml](config.yaml.d/40-node-allocatable.yaml) | `/etc/rancher/k3s/config.yaml.d/40-node-allocatable.yaml` | `kube-reserved` 1 GiB + `system-reserved` 0.5 GiB and a 300 Mi `eviction-hard`, so allocatable stops equalling capacity. See [hades-01 control plane stalls](#hades-01-control-plane-stalls). |
| [k3s.service.d/30-go-memory.conf](k3s.service.d/30-go-memory.conf) | `/etc/systemd/system/k3s.service.d/30-go-memory.conf` | `GOMEMLIMIT=1536MiB`: clamps the Go heap peak of the k3s process. |
| [sysctl.d/99-zzz-vmd1-vm.conf](sysctl.d/99-zzz-vmd1-vm.conf) | `/etc/sysctl.d/99-zzz-vmd1-vm.conf` | `vm.swappiness=60`, replaces the two conflicting files. Needs `sysctl --system`. |
| [audit-policy.yaml](audit-policy.yaml) | `/etc/rancher/k3s/audit-policy.yaml` | What the API server logs: metadata only for Secrets/ConfigMaps, full request and response for RBAC and admission changes, no routine node reads or events. |
