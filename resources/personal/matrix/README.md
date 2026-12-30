# Matrix Stack (continuwuity + bridges)

Self-hosted Matrix: the `continuwuity` homeserver for `vmd1.homelab`, a FluffyChat web client at
`chat.vmd1.homelab`, and one mautrix bridge per network.

## Bridges

| Network | Manifest | Image | Bot | Port | State |
| :--- | :--- | :--- | :--- | :--- | :--- |
| WhatsApp | [bridges/whatsapp.yaml](bridges/whatsapp.yaml) | `mautrix/whatsapp` | `@whatsappbot` | 29318 | running |
| Instagram | [bridges/instagram.yaml](bridges/instagram.yaml) | `mautrix/meta:ig-*` | `@metabot` | 29319 | running |
| X | [bridges/twitter.yaml](bridges/twitter.yaml) | `mautrix/twitter` | `@twitterbot` | 29327 | running |
| Telegram | [bridges/telegram.yaml](bridges/telegram.yaml) | `mautrix/telegram` | `@telegrambot` | 29317 | **0 replicas** until it has API credentials |
| Discord | [bridges/discord.yaml](bridges/discord.yaml) | `mautrix/discord` (legacy layout) | `@discordbot` | 29334 | running |
| LinkedIn | [bridges/linkedin.yaml](bridges/linkedin.yaml) | `mautrix/linkedin` | `@linkedinbot` | 29341 | running |

## Signing out

The bridgev2 bridges set `bridge.cleanup_on_logout`, so signing out deletes that login's
rooms. An expired session does not. Discord's legacy bridge has no such setting: send
`@discordbot` `delete-all-portals` (removes every Discord room), then `logout`.

Instagram keeps the appservice id `meta`, the `meta_*` ghost names and the `mautrix_meta`
database from the old combined Meta bridge, which upstream split into separate Instagram and
Messenger bridges in v26.07.
