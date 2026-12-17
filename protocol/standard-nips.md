# Standard NIPs Wavlake uses

Which standard NIPs Wavlake uses, how, where it differs from the NIP text, and the status of each.

This page lists each standard NIP Wavlake uses, what Wavlake does with it, and where Wavlake's use differs from the NIP text, with each one's status: live, built but not switched on, proposed or retired. A short table at the end lists the NIPs Wavlake does not use. Every kind named here is on the [kinds page](/protocol/kinds/#4-every-kind), and the relay's rules are on [the relay page](/protocol/relay/#accepted-from-anyone).

## Standard-NIP usage & divergence matrix

| NIP | What Wavlake does with it | Where Wavlake differs | Status |
|---|---|---|---|
| [01](https://github.com/nostr-protocol/nips/blob/master/01.md) | Events, filters and addressable coordinates; kind 0 profiles | A d-tag may contain `:`. Split a coordinate on its first two colons only | live |
| [02](https://github.com/nostr-protocol/nips/blob/master/02.md) | Kind 3 follow lists | Wavlake adds and removes entries over the newest list it read, keeping other apps' entries | live |
| [05](https://github.com/nostr-protocol/nips/blob/master/05.md) | Names at `https://wavlake.com/.well-known/nostr.json?name=<name>` | A query with no `name` returns empty `names` and `relays`: the full list is never published. For a person's name, `relays` lists that person's relays, or Wavlake's default relays when they have set none. A channel's name answers with empty `names` | live |
| [09](https://github.com/nostr-protocol/nips/blob/master/09.md) | Deleting tracks, releases, playlists and shows by `a` coordinate and `e` id, with a `k` per kind | The relay honours a deletion only from the target's own signer. The relay key deletes a deleted channel's 39000 to 39003 and its 39005 | live |
| [11](https://github.com/nostr-protocol/nips/blob/master/11.md) | The relay information document, with `self`, `restricted_writes` and `posting_policy` | `created_at_upper_limit` (900) applies to every event. `created_at_lower_limit` (900) applies only to group events, and to kind 11 and 1111 events with an `h`, which the document cannot say per kind | live |
| [19](https://github.com/nostr-protocol/nips/blob/master/19.md) | `naddr`, `npub` and `nprofile` in links, for example `https://wavlake.com/<naddr>` | — | live |
| [22](https://github.com/nostr-protocol/nips/blob/master/22.md) | Kind 1111 comments on tracks and releases (no `h`), and in a channel (with its `h`) on the owner's kind 11 updates | Wavlake's apps do not show comments rooted on the channel itself | live |
| [25](https://github.com/nostr-protocol/nips/blob/master/25.md) | Kind 7 likes on channel updates and comments | — | live |
| [29](https://github.com/nostr-protocol/nips/blob/master/29.md) | Channels are plain groups on `wss://relay.wavlake.com`: owner-signed 9007 and 9002, relay-signed 39000 to 39003 (and 39005 once a channel has a featured song), `h` on content, joins and follows (10009) | A 9021 is the admission and the relay's 9000 is a receipt. An owner's 9001 is a lasting block. Only the owner manages a channel and publishes into it: the owner is its one `publisher`, and a 9000 giving `publisher` to any other key is refused unless it also offers `owner` (a hand-over). `admin` and `moderator` carry no powers. 9009 invites and kind 9 chat with an `h` are refused. 39004 is not published; 39005 copies the newest accepted 9010. A 9010 with an `e` tag is refused. A 9005 is a hide clients honour. A 9008 is permanent. Extra 39000 fields, a `catalog` tag and `supported_kinds`. Group events dated more than 15 minutes in the past are refused. No subgroups | live |
| [31](https://github.com/nostr-protocol/nips/blob/master/31.md) | `alt` on music events | Kept although the NIP is marked unrecommended upstream | live |
| [37](https://github.com/nostr-protocol/nips/blob/master/37.md) | Kind 31234 drafts of tracks and releases | The encrypted payload is Wavlake's draft document, not an unsigned event, and has no `expiration`. Other apps cannot open these drafts, by design | live |
| [38](https://github.com/nostr-protocol/nips/blob/master/38.md) | Kind 30315 `music` status: an opt-in "now playing" naming the song a person is playing, off until they turn it on | The same slot names a live stream they watch when live streaming is switched on. No listening history | live |
| [44](https://github.com/nostr-protocol/nips/blob/master/44.md) | Encrypting drafts to their author | — | live |
| [47](https://github.com/nostr-protocol/nips/blob/master/47.md) | Wallet connect: Wavlake's apps pay from a wallet a person connects from another app | Wavlake's apps are the client only; the wallet's own service signs its info, answers and notices | live |
| [50](https://github.com/nostr-protocol/nips/blob/master/50.md) | Search at `wss://search.wavlake.com` for people, channels, releases and songs | It answers searches only and accepts no events. Up to 50 results and 4 filters; queries of 2 to 100 characters | live |
| [51](https://github.com/nostr-protocol/nips/blob/master/51.md) | Kind 30003 music sets, kind 30004 channel catalogs, kind 10009 channel follows, kind 10000 mute lists | Playlists are kind 34139 without `["t", "album"]`, not a NIP-51 kind. A catalog set lists releases, in display order | live |
| [52](https://github.com/nostr-protocol/nips/blob/master/52.md) | Kind 31922 show dates on a channel; kind 31923 for scheduled live streams | A show carries its channel's `h`. 31923 is built but not switched on | live |
| [53](https://github.com/nostr-protocol/nips/blob/master/53.md) | Kind 30311 live streams and 1311 chat | In a channel, only its owner or Wavlake's live service key may publish one. Wavlake's API runs streams only for artists it invites, and its apps do not offer live streaming | built but not switched on |
| [56](https://github.com/nostr-protocol/nips/blob/master/56.md) | Kind 1984 reports from a live chat | — | built but not switched on |
| [57](https://github.com/nostr-protocol/nips/blob/master/57.md) | Tips are zaps to the signer's kind 0 `lud16`. Wavlake's address server publishes the kind 9735 receipt for `@wavlake.com` names. Appendix G `zap` tags on tracks and releases say how money is shared | The `zap` tags are the public copy of Wavlake's own split record and carry no fee share. Trust a receipt only from the `nostrPubkey` the payee's own pay endpoint (LNURL) advertises, `@wavlake.com` addresses included | live |
| [58](https://github.com/nostr-protocol/nips/blob/master/58.md) | Wavlake's verified check: a kind 30009 definition per verified name and a kind 8 award to the artist's key, revoked by a kind 5 | Trust the check only from Wavlake's badge key, `51d3e6b66dd1a872c174cafcbac2536ceaf474832706a03762c4d953609aaf67`. Wavlake does not publish a person's profile badges list | live |
| [65](https://github.com/nostr-protocol/nips/blob/master/65.md) | Kind 10002 relay lists are read to choose relays | Wavlake does not write them | live |
| [70](https://github.com/nostr-protocol/nips/blob/master/70.md) | The relay lists it | With no `AUTH`, every event carrying `["-"]` is refused | live |
| [72](https://github.com/nostr-protocol/nips/blob/master/72.md) | — | Channels are NIP-29 groups. Wavlake reads no NIP-72 kind | retired |
| [73](https://github.com/nostr-protocol/nips/blob/master/73.md) | `["i", "podcast:item:guid:<guid>"]` with `["k", "podcast:item:guid"]` on every track; `["i", "podcast:guid:<guid>"]` with `["k", "podcast:guid"]` on every release | Wavlake's publishing API requires the pair and keeps the first GUID an item goes out with | live |
| [75](https://github.com/nostr-protocol/nips/blob/master/75.md) | Kind 9041 tip goals on a live stream | — | built but not switched on |
| [77](https://github.com/nostr-protocol/nips/blob/master/77.md) | Set reconciliation on the relay | — | live |
| [78](https://github.com/nostr-protocol/nips/blob/master/78.md) | Kind 30078 settings for Wavlake's own apps | Not content; other apps need not read it | live |
| [7D](https://github.com/nostr-protocol/nips/blob/master/7D.md) | Kind 11 updates from a channel's owner, with its `h` | A one-line `title` is optional, where the NIP says a thread should carry one | live |
| [89](https://github.com/nostr-protocol/nips/blob/master/89.md) | A kind 31990 advertisement of the kinds Wavlake's apps open | Not published | built but not switched on |
| [92](https://github.com/nostr-protocol/nips/blob/master/92.md) | `imeta` tags for the pictures in a channel's kind 11 updates | Music events carry their media details in their own tags, not in `imeta` | live |
| [98](https://github.com/nostr-protocol/nips/blob/master/98.md) | Signing every write to Wavlake's API, and paid audio | Stricter than the NIP: a `payload` tag is required on a request with a body, `created_at` must be within 60 seconds, and `u` must match the exact URL with its query | live |
| [99](https://github.com/nostr-protocol/nips/blob/master/99.md) | The `price` tag's shape on paid tracks, `["price", "0.01", "USD", "play"]`; kind 30402 listings for products in an artist's store | The fourth slot names what one payment buys. A listing is signed by the artist and written to the relay by Wavlake's API, which holds the price, shipping and stock | live |
| [F4](https://github.com/nostr-protocol/nips/blob/master/F4.md) | Kinds 54 and 10154 for podcasts | No Wavlake app writes them | proposed |

### NIPs Wavlake does not use

Wavlake's services and web app neither publish nor read these. They are listed because a client author may look for them.

| NIP | Note |
|---|---|
| [04](https://github.com/nostr-protocol/nips/blob/master/04.md), [28](https://github.com/nostr-protocol/nips/blob/master/28.md) | Listed in the relay's `supported_nips` by the relay software. Wavlake's web app uses neither |
| [17](https://github.com/nostr-protocol/nips/blob/master/17.md), [59](https://github.com/nostr-protocol/nips/blob/master/59.md) | Private messages. Not in Wavlake's web app |
| [23](https://github.com/nostr-protocol/nips/blob/master/23.md), [71](https://github.com/nostr-protocol/nips/blob/master/71.md) | Articles and video. Reserved: never on kind 36787 or 34139 |
| [42](https://github.com/nostr-protocol/nips/blob/master/42.md) | The relay has no `AUTH` |
| [60](https://github.com/nostr-protocol/nips/blob/master/60.md), [61](https://github.com/nostr-protocol/nips/blob/master/61.md) | Wavlake has no bearer-token wallet; credits are a balance Wavlake's server holds |
| [94](https://github.com/nostr-protocol/nips/blob/master/94.md) | Media details are carried in the music events' own tags |
