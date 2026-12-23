# Media storage

| File | Description |
| :--- | :--- |
| [volumes.yaml](volumes.yaml) | `longhorn-media` StorageClass, the 200 Gi `media` volume (library for Jellyfin and vodbridge) and Jellyfin's config volume. |

- `media` has one replica, on `/mnt/longhorn-media` on `hades-01` (a 228 GB disk taken out of the mergerfs pool on 2026-12-23). The pods can run on either uk-home node; the data is only there while `hades-01` is.
- The disk is added on the Longhorn `Node` object, not in git: name `media-disk`, path `/mnt/longhorn-media`, tag `media`, 5 GiB reserved. `allow-empty-disk-selector-volume` is off, so other volumes stay off it.
- Not backed up.
