# The Wavlake protocol

What Wavlake publishes as open Nostr events, on which relay, the order to read these pages in, and where the machine-readable files are.

Wavlake's music, channels and play receipts are public Nostr events on `wss://relay.wavlake.com`, which is live, and any Nostr client can read them. These pages specify each event, the relay's rules and the HTTP calls for playing, paying and publishing, and mark every part live, built but not switched on, proposed, retiring or retired.

## What Wavlake publishes

| What | Kind | Signed by | Page |
|---|---|---|---|
| A track | 36787 | The artist, written to the relay by Wavlake's API | [Music](/protocol/music/#kind-36787-track) |
| A release (album, EP, single), listing its tracks in order | 34139 with `["t", "album"]` | The artist, written by Wavlake's API | [Music](/protocol/music/#kind-34139-with-talbum-release) |
| A listener's playlist | 34139 without `["t", "album"]` | The listener | [Lists](/protocol/lists/#playlists-kind-34139) |
| A listener's library | 30003 | The listener | [Lists](/protocol/lists/#library-sets-kind-30003) |
| A channel (an artist, band or label), as a NIP-29 group | 9007, 9002, 39000 to 39003, 39005 | The owner, then the relay | [Channels](/protocol/channels/#create-edit-read) |
| A channel's catalog | 30004 | The owner | [Channels](/protocol/channels/#the-catalog-set) |
| A record that a play, purchase or distribution settled | 9444 | Wavlake | [Receipts](/protocol/receipts/#kind-9444) |
| Profiles, names, tips and the verified check | 0, 9734, 9735, 8, 30009 | The person; the payee's address server; Wavlake | [Profiles, tips and activity](/protocol/social/#profiles-kind-0) |
| A product in an artist's store | 30402 | The artist, written to the relay by Wavlake's API | [Every kind](/protocol/kinds/#43-people-libraries-and-settings) |

Every kind, with its status and signer, is on [the kinds page](/protocol/kinds/#4-every-kind). Trust an event signed by Wavlake or by the relay only from the keys listed in [its conventions](/protocol/kinds/#1-conventions); trust a tip receipt only from the key the payee's own pay endpoint advertises.

## Where to read it

| Address | For | Status |
|---|---|---|
| `wss://relay.wavlake.com` | Every event above. Read with ordinary NIP-01 filters; no account or key is needed to read | live |
| `wss://search.wavlake.com` | NIP-50 search for people, channels, releases and songs | live |
| `https://stream.wavlake.com/api/v1` | Playing paid tracks, a listener's balance, and publishing music. Writes are signed with NIP-98 | live |
| `https://wavlake.com/.well-known/nostr.json` | NIP-05 names | live |
| `https://wavlake.com/.well-known/lnurlp/<name>` | The pay endpoint (LUD-16) of a `<name>@wavlake.com` Lightning address | live |
| `https://feeds.wavlake.com` | RSS feeds, for releases whose artist turned them on | live |

The relay's own rules, what it signs and its refusal messages are on [the relay page](/protocol/relay/#accepted-from-anyone).

A release and its tracks, the shortest useful read:

```json filter=overview-releases-by-artist
{ "kinds": [34139], "authors": ["<artist-pubkey>"], "#t": ["album"], "limit": 20 }
```

Keep only events that carry `["t", "album"]`, then fetch each release's `a` entries starting `36787:`, in tag order.

## Reading order

1. [Every kind Wavlake uses](/protocol/kinds/#1-conventions): the conventions and the full table.
2. [Music](/protocol/music/#kind-36787-track): tracks and releases.
3. [Channels](/protocol/channels/#create-edit-read): channels, catalogs, follows and comments.
4. [Lists](/protocol/lists/#library-sets-kind-30003): libraries and playlists.
5. [Profiles, tips and activity](/protocol/social/#profiles-kind-0).
6. [Build a client on Wavlake](/protocol/guide/#1-words-used-here): reading the catalog, signing requests and playing a track.
7. [Recipes](/protocol/guide/#15-recipes): copy-ready filters and calls for common jobs.
8. [Paid media](/protocol/paid-media/#tags-on-the-media-event) and [Spend contract v1](/protocol/spend-contract-v1/): how a paid track is paid for and played.
9. [Settlement receipts](/protocol/receipts/#kind-9444).
10. [The Wavlake relay](/protocol/relay/#refusal-messages) and [Standard NIPs Wavlake uses](/protocol/standard-nips/#standard-nip-usage--divergence-matrix).

Publishing music is in its own guide: https://dev.wavlake.com/guides/publishing-music/

## Machine-readable files

| File | What it holds |
|---|---|
| `https://dev.wavlake.com/protocol/kinds.json` | The kinds table: number, name, status, signer and spec for each kind |
| `https://dev.wavlake.com/protocol/filters.json` | Every ready-to-send relay filter on these pages, by id |
| `https://dev.wavlake.com/protocol/examples.json` | Every example event, with the pages that use it |
| `https://dev.wavlake.com/protocol/examples/` | The example events themselves, one JSON file each |
| `https://dev.wavlake.com/llms.txt`, `https://dev.wavlake.com/llms-full.txt` | Every page, for a coding agent |

## Examples and placeholders

Example events on these pages are unsigned templates: they have no `id` and no `sig`, so nothing about them verifies until you sign your own. Their keys are placeholders whose secret keys are the numbers 1 to 5, so they belong to no one and must never hold anything real:

| Role | Placeholder public key |
|---|---|
| Artist, channel owner | `79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798` |
| Second artist | `c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5` |
| Listener | `f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9` |
| Wavlake's service key | `e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd13` |
| The relay's key | `2f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4` |

Titles and names are made up. An example whose file name starts with `refused-` is one the relay or a reader must refuse; the page that shows it says why. In a filter, a value like `<channel-id>` is a placeholder to replace.

## Status words

| Word | Meaning |
|---|---|
| live | Wavlake publishes or reads it today |
| built but not switched on | Wavlake's code has it, and it is off |
| proposed | Designed and not built, or reserved for a later feature |
| retiring | Still accepted, being replaced |
| retired | No longer used |
| not used | Kinds page only: declared in Wavlake's code, and neither Wavlake's services nor its web app publish or read it |

The proposed NIPs on these pages have not been submitted anywhere.
