# Matrix Stack (continuwuity + bridges)

Self-hosted Matrix: the `continuwuity` homeserver for `vmd1.homelab`, a FluffyChat web client at
`chat.vmd1.homelab`, and one mautrix bridge per network.

## Bridges

| Network | Manifest | Image | Bot | Port | State |
| :--- | :--- | :--- | :--- | :--- | :--- |
| WhatsApp | [bridges/whatsapp.yaml](bridges/whatsapp.yaml) | `mautrix/whatsapp` | `@bot.whatsapp` | 29318 | running |
| Instagram | [bridges/instagram.yaml](bridges/instagram.yaml) | `mautrix/meta:ig-*` | `@bot.instagram` | 29319 | running |
| X | [bridges/twitter.yaml](bridges/twitter.yaml) | `mautrix/twitter` | `@bot.twitter` | 29327 | running |
| Telegram | [bridges/telegram.yaml](bridges/telegram.yaml) | `mautrix/telegram` | `@bot.telegram` | 29317 | **0 replicas** until it has API credentials |
| Discord | [bridges/discord.yaml](bridges/discord.yaml) | [`vmd1/discord`](https://github.com/vmd1/discord) (bridgev2 fork) | `@bot.discord` | 29334 | running |
| LinkedIn | [bridges/linkedin.yaml](bridges/linkedin.yaml) | `mautrix/linkedin` | `@bot.linkedin` | 29341 | running |
| Google Messages | [bridges/gmessages.yaml](bridges/gmessages.yaml) | `mautrix/gmessages` | `@bot.gmessages` | 29336 | running |
| Google Chat | [bridges/googlechat.yaml](bridges/googlechat.yaml) | [`vmd1/googlechat`](https://github.com/vmd1/googlechat) (bridgev2 fork) | `@bot.googlechat` | 29320 | running |

## Encryption

Bridged rooms are end-to-end encrypted between your client and the bridge (`encryption` in
[config/](config)); the bridge still reads messages in order to pass them on. The bots create their
devices with MSC4190, so each registration has `io.element.msc4190: true`, and continuwuity has to be
restarted after a registration changes. Losing a bridge database or its pickle key (in
`secrets.sops.yaml`) loses that bridge's keys.

## Signing out

The bridgev2 bridges set `bridge.cleanup_on_logout`, so signing out deletes that login's
rooms. An expired session does not.

Instagram keeps the appservice id `meta`, the `meta_*` ghost names and the `mautrix_meta`
database from the old combined Meta bridge, which upstream split into separate Instagram and
Messenger bridges in v26.07.

## Browser (OAuth) sign-in

Continuwuity builds its OAuth URLs from `CONTINUWUITY_WELL_KNOWN__CLIENT` (set to `https://matrix.vmd1.homelab`). Unset, they point at the apex `vmd1.homelab`, which only routes `/.well-known/matrix/support` to it.
