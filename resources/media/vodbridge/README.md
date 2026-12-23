# vodbridge

Takes approved requests from [Seerr](../seerr/README.md), finds them in an Xtream VOD catalogue and downloads them into the Jellyfin library. Status page at `vodbridge.vmd1.homelab` (tailnet only; asks for `API_KEY` once per browser). Source: [vmd1-lab/vodbridge](https://github.com/vmd1-lab/vodbridge).

| File | Description |
| :--- | :--- |
| [manifest.yaml](manifest.yaml) | PVC (2 Gi `longhorn-single-replica`), Deployment and Service (8080). Runs on Jellyfin's node, with the [media volume](../storage/README.md). |
| [ingressroute.yaml](ingressroute.yaml) | Traefik route. |
| [secrets.sops.yaml](secrets.sops.yaml) | `XTREAM_URL`, `XTREAM_USER`, `XTREAM_PASS`, `TMDB_KEY`, `API_KEY`. Edit with `sops`; restart the Deployment afterwards. |

- Files go to `/media/films/Title (Year) [tmdbid-N]/` and `/media/tv/Title (Year) [tmdbid-N]/Season NN/`; partial downloads to `/media/.incomplete`.
- `keep.txt` in `/media/films` and `/media/tv` stops Jellyfin skipping an empty library, so scans can remove missing items.
- `MAX_STREAMS=1`: provider connections are shared with every other player. Do not raise it above the plan.
- `MAX_RES=2160`: 4K releases are preferred when the provider has them.
- `MIN_FREE_GB=20`: downloads fail rather than fill the media disk.
- Optional `JELLYFIN_URL` and `JELLYFIN_API_KEY` trigger a library scan after each download.
