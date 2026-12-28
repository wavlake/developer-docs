# Music: tracks and releases

Tracks on kind 36787 and releases on kind 34139 with t=album: the tags, the track order, colon-safe coordinates and how to read them from Wavlake's relay.

This page is a proposed NIP for music catalogs on Nostr: a track is a kind `36787` event and a release is a kind `34139` event carrying `["t", "album"]`. The event shapes are live: Wavlake publishes every track and release this way and reads them back from its relay. The NIP text itself is proposed and has not been submitted for adoption anywhere.

Both kinds already exist: `36787` and `34139` are the "Music Track" and "Music Playlist" kinds of the [Zaptrax NIP](https://github.com/derekross/zaptrax/blob/main/NIP.md), and the `t=album` convention is [Ditto's](https://gitlab.com/soapbox-pub/ditto/-/blob/main/NIP.md). This document restates them in one place and adds what a catalog needs on top: a release that owns its track list, references that survive edits, credits that need no key, an optional home group, and the tags that let a track say it costs money. Everything added is optional for readers: a track or release written to this NIP is a valid event under the base convention, and a client that knows only the base convention renders and plays it.

## At a glance

| Kind | What it is | Signed by | Status on Wavlake |
|------|------------|-----------|-------------------|
| `36787` | A track: one piece of music | the artist, with the key that uploaded the audio | live |
| `34139` with `["t", "album"]` | A release: an album, EP, single or compilation, owning its ordered track list | the artist | live |
| `34139` without `["t", "album"]` | A listener's playlist, never a release ([music lists](/protocol/lists/)) | the listener | live |
| `31234` | A private draft (NIP-37), encrypted to its author and unreadable by other clients ([drafts](#drafts-kind-31234)) | the artist | live |

**Where to read.** Wavlake's relay is `wss://relay.wavlake.com`. Today it accepts tracks and releases only from Wavlake's API, which checks that Wavlake hosts the audio and that the signer uploaded it ([which tracks are Wavlake's](#which-tracks-are-wavlakes)). Other relays may hold copies, and other apps' music.

The relay answers at most `limitation.max_limit` events per filter; read the number from its NIP-11 document. For an artist with many releases, or a whole catalog, page backwards with `until`, as [the relay page](/protocol/relay/#paging) says.

A release by its address (the `naddr` of a release decodes to these three values). Check `["t", "album"]` on the result: a listener's playlist is the same kind, and a playlist at that address is not a release.

```json filter=music-release-by-address
{ "kinds": [34139], "authors": ["<artist-pubkey>"], "#d": ["<release-d-tag>"] }
```

An artist's releases, one page at a time. Check `["t", "album"]` on every result as well: a relay may ignore the tag filter, and a playlist is the same kind.

```json filter=music-releases-by-artist
{ "kinds": [34139], "authors": ["<artist-pubkey>"], "#t": ["album"], "limit": 100 }
```

The tracks a release lists, by the d-tags in its `a` tags. Show them in the release's tag order, never in the order the relay returns them. Group the release's coordinates by the pubkey each one names and send one filter per pubkey: this NIP lets a release list a track signed by another key, though Wavlake's API refuses to publish one that does. Keep only results whose `(pubkey, d-tag)` is one of the coordinates.

```json filter=music-tracks-by-address
{ "kinds": [36787], "authors": ["<artist-pubkey>"], "#d": ["<first-track-d-tag>", "<second-track-d-tag>"] }
```

Tracks that point back at a release. The back-pointer is a hint: the release's own list wins.

```json filter=music-tracks-naming-release
{ "kinds": [36787], "#a": ["34139:<artist-pubkey>:<release-d-tag>"] }
```

Releases whose home is a channel (a NIP-29 group). For a channel page, read the channel's catalog set instead ([catalog set](/protocol/channels/#the-catalog-set)). The two can differ: a catalog set can list a release homed elsewhere, and `h` is the publisher's claim. The relay also holds older music that names no channel at all; it turns up under no channel, only by its author.

```json filter=music-releases-in-channel
{ "kinds": [34139], "#h": ["<channel-id>"], "#t": ["album"] }
```

**The tags a client needs.** A track: `d`, `title`, `artist`, `url` (what to play), `audio` (the full song), `["t", "music"]` and one `a` naming its release. A release: `d`, `title`, `["t", "album"]` and one `a` per track, in track order. The full tables are under [Kind 36787: track](#kind-36787-track) and [Kind 34139 with `t=album`: release](#kind-34139-with-talbum-release).

**A minimal track**, the first track of a three-track EP, free to play:

```json example=music/track-free
{
  "kind": 36787,
  "pubkey": "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798",
  "created_at": 1764547200,
  "tags": [
    ["d", "7d2a9c41-5e6f-4a1b-9c3d-2e4f6a8b0c1d"],
    ["title", "First Light"],
    ["duration", "187"],
    ["a", "34139:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:4b1e6f0a-2c3d-4e5f-8a9b-0c1d2e3f4a5b"],
    ["h", "9f2c41ab7d0e4c6180b35ea9c7d21f08"],
    ["access_mode", "free"],
    ["image", "https://cdn.example.com/art/midnight-drives.jpg"],
    ["url", "https://stream.wavlake.com/v1/audio/7d2a9c41-5e6f-4a1b-9c3d-2e4f6a8b0c1d"],
    ["audio", "https://stream.wavlake.com/v1/audio/7d2a9c41-5e6f-4a1b-9c3d-2e4f6a8b0c1d", "audio/mpeg"],
    ["format", "mp3"],
    ["t", "music"],
    ["t", "electronic"],
    ["t", "synthwave"],
    ["artist", "Synth Explorer"],
    ["alt", "Music track: First Light by Synth Explorer"],
    ["album", "Midnight Drives"],
    ["released", "2025-12-01"],
    ["i", "podcast:item:guid:0a4e996d-e8b3-5733-a446-4ec5f2750369"],
    ["k", "podcast:item:guid"],
    ["zap", "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798", "wss://relay.wavlake.com", "3"],
    ["zap", "c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5", "wss://relay.wavlake.com", "1"],
    ["client", "wavlake"]
  ],
  "content": "The sun comes up over an empty motorway."
}
```

The examples on this page are unsigned templates in the shape Wavlake's builders write: they carry no `id` or `sig`, so they do not verify as they stand. Their keys are well-known test points that belong to no one, and their titles, ids and URLs are made up. The same EP's [paid track](/protocol/examples/music/track-paid.json) and [release](/protocol/examples/music/release-album.json) are shown in full below.

## Common mistakes

**Splitting a coordinate on every colon.** A d-tag may contain `:`. Split on the first two colons only and keep the rest whole: `36787:<pubkey>:my:track:v2` has the d-tag `my:track:v2`.

```ts
const [kind, pubkey, ...rest] = coordinate.split(':');
const dTag = rest.join(':'); // "my:track:v2", never "my"
```

```go
parts := strings.SplitN(coordinate, ":", 3) // len(parts) must be 3
dTag := parts[2]                            // "my:track:v2", never "my"
```

The other mistakes clients make:

- **Reading every `34139` as a release.** Only a `34139` carrying `["t", "album"]` is a release; one without it is a playlist. Ask the relay for `#t: ["album"]` and check the tag on what comes back. A filter cannot ask for `album` and a genre in one `#t`, since NIP-01 matches any of the values: find genres on tracks, or filter releases yourself.
- **Sorting a release's tracks.** The order of the release's `a` tags is the track order. Do not sort by `track_number`, `created_at` or the relay's answer. Skip `a` tags that do not name a `36787`, and count a coordinate listed twice once, at its first place, as Wavlake's readers do.
- **Trusting the track over the release.** A track's `a` back-pointer is a hint. Where the release and the track disagree about membership, order or home, the release wins.
- **Playing `audio` without paying.** On a paid track `audio` answers an unpaid request with HTTP 402. Play `url`, which is then the free sample, or pay for the full song as [Paid Media](/protocol/paid-media/) describes.
- **Putting the full-playback URL in an `imeta` tag.** A reader may prefer `imeta`'s `url` over the `url` tag, and would then play the URL that answers 402.
- **Sending music straight to `wss://relay.wavlake.com`.** It is refused with `restricted:` and a link to the [Publishing music guide](/guides/publishing-music/). Music reaches Wavlake's relay only through Wavlake's API ([which tracks are Wavlake's](#which-tracks-are-wavlakes)).
- **Leaving out the audio, or pointing it at another track.** A track with no `audio` tag, like [this one](/protocol/examples/music/refused-track-without-audio.json), is not a track under this NIP; unfinished work belongs in a private draft. A track whose `audio` names another track's file, like [this one](/protocol/examples/music/refused-track-audio-of-another-track.json), is refused too. Wavlake's API refuses the second with `MUSIC_NOT_HOSTED`. The first can pass the API's checks, since its `url` names its own upload; the relay then refuses it, and the publish answer marks that track `refused` with `RELAY_REFUSED` ([which tracks are Wavlake's](#which-tracks-are-wavlakes)).
- **Ignoring deletions.** An artist who removes a track or release publishes a NIP-09 kind `5` naming its `a` coordinate (on Wavlake, taking a release down also needs the call in [which tracks are Wavlake's](#which-tracks-are-wavlakes)). A relay may still return the deleted event: drop any track or release a kind `5` from its own signer names.
- **Taking `h` as proof.** `h` is the publisher's own claim of a home channel. Wavlake's relay enforces it; another relay may not. A channel's catalog set is the authority for what the channel lists.
- **Reading prices as credits or cents.** `price` and `purchase` values are decimal US dollar strings: `"0.01"` is one cent, `"5.00"` is five dollars.
- **Rendering `duration` of `"0"`.** A writer omits `duration` when it does not know it. A reader that meets `"0"` should treat the length as unknown.

## Conventions

- Both kinds are **addressable** (NIP-01): an event's address is `(kind, pubkey, d-tag)`, and a newer event replaces an older one at the same address. **The d-tag names the work; the pubkey names who holds it now.** On Wavlake's relay a track or release d-tag is unique across publishers: Wavlake hands every one out and holds each to one key, so there "the release with d-tag X" is one release whoever signs it ([Wavlake notes](#which-tracks-are-wavlakes)). Elsewhere NIP-01 makes a d-tag unique only per pubkey, so on another relay a lookup by d-tag alone returns a set of claims, not an answer. The `i` GUID (below) is the id that survives a re-sign under another key.
- **Coordinates** are `<kind>:<pubkey>:<d-tag>` in `a` tags. Pubkeys are 64-character lowercase hex. **A d-tag MAY contain `:`**, so readers MUST split on the first two colons only and keep the rest as the d-tag (`36787:<pubkey>:my:track:v2` has the d-tag `my:track:v2`). Writers SHOULD NOT put `:` in a `36787` or `34139` d-tag: a reader that expects a coordinate to split into exactly three parts drops one that does not. Readers SHOULD ignore any element of an `a` tag after the relay hint.
- **Do not put the full-playback URL in an `imeta` tag.** A base-convention reader may prefer `imeta`'s `url` over the `url` tag, and would then play the 402-answering URL instead of the sample.
- **`t` tags** carry genres and topics, lower-cased. A track always carries `["t", "music"]`; a release always carries `["t", "album"]`. Readers match both markers exactly (`albums` is not `album`), and neither is a genre. There are no `genre` or `subgenre` tag names.
- **`h` names the home group** (NIP-29), as Wavlake runs it in [Wavlake's NIP-29 profile](/protocol/channels/). It is optional, at most one, and it is the only home tag: a music event carries no pointer to the group's definition and does not name the group's owner. A reader resolves the group from the id alone: the host relay's `39000` and `39001` for that `d` ([profile](/protocol/channels/#create-edit-read)). No `h` means the signer's own standalone music.
- **`content` is plain text**: lyrics and credits on a track, the description on a release. Tags are the contract; nothing is duplicated into JSON, and readers never parse `content` as JSON.
- `created_at` MAY be the scheduled release time rather than the signing time. A relay refuses an event dated too far ahead of its clock (NIP-11 `limitation.created_at_upper_limit`), so a writer that signs ahead holds the signed event and sends it at that time.
- Every event SHOULD carry an `alt` tag (NIP-31) for clients that do not know the kind.
- **Payment splits** are NIP-57 Appendix G `zap` tags: `["zap", <hex-pubkey>, <relay-hint>, <weight>]`, weights as positive integers, at most 20 recipients. A reader takes one event's own tags and inherits nothing; a publisher writes the release's split onto each track unless the track has its own. No `zap` tags means the signer. The tags carry no leg for a host or platform; a zap is a tip ([Paid Media](/protocol/paid-media/#buying-an-item)).

## Kind 36787: track

One piece of music, pointing at the release it belongs to.

- The base convention's required tags: `d`, `title`, `artist`, `url` and `["t", "music"]`.
- `audio`: the full-playback URL at the track's host. **There is no audio-less track on a public relay.** Unfinished work stays private.
- Exactly one release back-pointer `["a", "34139:<pubkey>:<release-d-tag>"]`. It is a hint; the release's own list is the source of truth.
- If the track has a home group, `h`, matching its release's. Absent means standalone. **Home is decided at the release.**
- Music only. Podcasts, video and articles use their own kinds (NIP-F4, NIP-71, NIP-23).

A paid track, the second track of the EP: `url` is the free sample, `audio` is the full song, and it is also for sale on its own.

```json example=music/track-paid
{
  "kind": 36787,
  "pubkey": "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798",
  "created_at": 1764547200,
  "tags": [
    ["d", "a3f8e2d1-0b4c-4d5e-a6f7-8091a2b3c4d5"],
    ["title", "Neon Skyline"],
    ["duration", "241"],
    ["a", "34139:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:4b1e6f0a-2c3d-4e5f-8a9b-0c1d2e3f4a5b"],
    ["h", "9f2c41ab7d0e4c6180b35ea9c7d21f08"],
    ["access_mode", "paywall"],
    ["price", "0.01", "USD", "play"],
    ["purchase", "1.00", "USD"],
    ["preview_duration", "40"],
    ["image", "https://cdn.example.com/art/midnight-drives.jpg"],
    ["url", "https://stream.wavlake.com/v1/audio/a3f8e2d1-0b4c-4d5e-a6f7-8091a2b3c4d5?preview=true"],
    ["audio", "https://stream.wavlake.com/v1/audio/a3f8e2d1-0b4c-4d5e-a6f7-8091a2b3c4d5", "audio/mpeg"],
    ["format", "mp3"],
    ["t", "music"],
    ["t", "electronic"],
    ["t", "synthwave"],
    ["artist", "Synth Explorer"],
    ["artist", "Ada Vector"],
    ["alt", "Music track: Neon Skyline by Synth Explorer. Full song: https://wavlake.com/track/naddr1qvzqqqy0kvpzq7d7vel0nh9m4326qc54e6rskpczn07dktww9rv4nu5ptvt0s9ucqythwumn8ghj7un9d3shjtnhv9mxccttv5hxxmmdqqjxzvmx8pjnyep395cxydrr956xgdt994snve3h95urqwf3vyexyvmrx3jr286yz8a"],
    ["album", "Midnight Drives"],
    ["released", "2025-12-01"],
    ["i", "podcast:item:guid:6317ea52-153d-5067-90e7-4208340d90d5"],
    ["k", "podcast:item:guid"],
    ["zap", "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798", "wss://relay.wavlake.com", "3"],
    ["zap", "c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5", "wss://relay.wavlake.com", "1"],
    ["client", "wavlake"]
  ],
  "content": "City lights from the last overpass before the coast.\n\nProduced by Ada Vector."
}
```

| Tag | Required | Description |
|-----|----------|-------------|
| `d` | yes | Track identifier: names the work. Unique within the pubkey (NIP-01); on Wavlake's relay unique across publishers, and Wavlake hands it out |
| `title` | yes | Track title |
| `artist` | yes (1..N) | A credit: a **display name**, never a pubkey. Repeatable for featured and additional credits. Put the primary artist first: a reader that shows one credit shows the first |
| `url` | yes | What any client plays. A free track: the full file. A paid track: the free sample, so a client that knows nothing of payment plays a sample instead of failing ([Paid Media](/protocol/paid-media/#the-url-tag)) |
| `audio` | yes | `["audio", <url>, <mime-type>, <bitrate-kbps>]`, the bitrate optional: the full-playback URL. MAY equal `url`. On a paid track it answers an unpaid request with HTTP 402 |
| `t` | yes | `["t", "music"]` plus genres and topics, lower-cased |
| `a` (`34139:` prefix) | yes (exactly 1) | Parent release coordinate. A hint; the release's list is authoritative |
| `duration` | SHOULD | Length in whole seconds. Omit it when unknown: a `"0"` renders as 0:00, and a reader that plays the sample against it shows the wrong length |
| `access_mode` | yes | `free`, `honor` or `paywall` ([Paid Media](/protocol/paid-media/)). Writers always set it; a reader that meets an event without it treats it as `free` |
| `price` | conditional | `["price", "<decimal>", "<ISO 4217 currency>", "play"]`, NIP-99's shape, on `honor` and `paywall` tracks with a price. A display hint; the host's 402 answer is authoritative |
| `preview_duration` | conditional | Seconds of free sample on an `honor` or `paywall` track |
| `purchase` | no (0..1) | `["purchase", "<decimal>", "<currency>"]` when the track is for sale on its own. More than one, or one that does not read as a positive decimal amount, is malformed |
| `h` | no (0..1) | Home group id; presence and value match the parent release's. The only home tag: no pointer to the group's definition |
| `p` + `artist` marker | no | `["p", <pubkey>, <relay-or-empty>, "artist"]`: an identity link for a credit, the role in the fourth position as in NIP-53. Anyone can write one, so readers SHOULD NOT render a link the credited person has not confirmed |
| `album` | conditional | The release's title, for readers of the base convention |
| `track_number` | no | 1-based position in the release, for readers of the base convention. The release's tag order is authoritative |
| `released` | no | Release date, `YYYY-MM-DD`, when the full date is known |
| `image` | no | Cover art URL |
| `format`, `bitrate` | no | File format (`mp3`, `flac`, `m4a`, `ogg`) and bitrate (`"256kbps"`), as the base convention writes them |
| `explicit` | conditional | `["explicit", "true"]` on explicit tracks, alongside NIP-36 `["content-warning", "explicit"]` |
| `language` | no | ISO 639-1 code |
| `video` | no | Music-video URL, `http(s)` only |
| `i`, `k` | yes on Wavlake | `["i", "podcast:item:guid:<guid>"]` with `["k", "podcast:item:guid"]` (NIP-73): the item GUID of the track in its RSS feed. Comments and likes made in podcast apps name that GUID (NIP-22 `I`), so a reader finds them by querying it; any event can claim a GUID, so it is a join key, not a proof. Exactly one such GUID. Wavlake's publish call requires the pair, keeps the first GUID a track goes out with, and refuses one another live track holds ([Wavlake notes](#which-tracks-are-wavlakes)) |
| `i`, `k` (ISRC) | no (0..1) | `["i", "isrc:<CODE>"]` with `["k", "isrc"]`, an identifier in NIP-73's style that NIP-73 does not yet list: the recording's International Standard Recording Code, beside the podcast item GUID pair. The code is 12 characters, upper case, no separators: two letters, three letters or digits, two digits, five digits (`USABC1234567`). The code is upper case as ISO 3901 writes it, and Wavlake's API refuses lower case, so a `#i` filter must ask for it in upper case. At most one per track, and never on a release or a playlist. A track can carry several `i`/`k` pairs, so a reader finds each type by its own prefix (`podcast:item:guid:`, `isrc:`) and never takes the first `i`. Wavlake's publish call refuses a code not in that form (`MUSIC_ISRC_INVALID`), a second one (`MUSIC_ISRC_DUPLICATE`) and one on a release (`MUSIC_ISRC_ON_RELEASE`) |
| `zap` | no (0..20) | Payment split (NIP-57 Appendix G) |
| `alt` | yes | NIP-31 description. On a paid track it SHOULD end with a URL where the full song can be played |

A track carries no `listing` tag; the unit that is cross-listed is the release.

## Kind 34139 with `t=album`: release

An album, EP, single or compilation. A release owns its ordered track list.

- `d`, `title`, `["t", "album"]` and `alt`.
- One `["a", "36787:<pubkey>:<track-d-tag>", "<relay-hint>"]` per track, **in track order. Tag order is the order.** There is no separate index; the relay hint is optional and MAY be empty. A release carries no other `a` tags; readers SHOULD still take only `a` tags whose coordinate kind is `36787` as track entries, and SHOULD count a coordinate listed twice once, at its first place.
- **The release is authoritative** for membership, order and home. A track's back-pointer is a hint; where they disagree, the release wins.
- **Singles are one-track releases.** Every published track belongs to exactly one release.
- Publishers SHOULD publish the release before its tracks, so a relay that checks a track's home against its release can resolve the parent. A track that fails after its release landed is retried on its own.
- A `34139` **without** `["t", "album"]` is a playlist under the base convention. A playlist never carries that tag.

The EP the two tracks above belong to. Its third track is listed but not shown.

```json example=music/release-album
{
  "kind": 34139,
  "pubkey": "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798",
  "created_at": 1764547200,
  "tags": [
    ["d", "4b1e6f0a-2c3d-4e5f-8a9b-0c1d2e3f4a5b"],
    ["title", "Midnight Drives"],
    ["t", "album"],
    ["alt", "Album: Midnight Drives by Synth Explorer"],
    ["h", "9f2c41ab7d0e4c6180b35ea9c7d21f08"],
    ["artist", "Synth Explorer"],
    ["a", "36787:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:7d2a9c41-5e6f-4a1b-9c3d-2e4f6a8b0c1d", ""],
    ["a", "36787:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:a3f8e2d1-0b4c-4d5e-a6f7-8091a2b3c4d5", ""],
    ["a", "36787:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:c5d6e7f8-1a2b-4c3d-b4e5-f60718293a4b", ""],
    ["released", "2025-12-01"],
    ["published_at", "1764547200"],
    ["image", "https://cdn.example.com/art/midnight-drives.jpg"],
    ["t", "electronic"],
    ["t", "synthwave"],
    ["purchase", "5.00", "USD"],
    ["total_tracks", "3"],
    ["release_type", "ep"],
    ["description", "Three late-night synth pieces."],
    ["i", "podcast:guid:6f4c6f37-bdd0-5181-8edf-ad1c06f75f38"],
    ["k", "podcast:guid"],
    ["zap", "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798", "wss://relay.wavlake.com", "3"],
    ["zap", "c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5", "wss://relay.wavlake.com", "1"],
    ["client", "wavlake"]
  ],
  "content": "Three late-night synth pieces."
}
```

| Tag | Required | Description |
|-----|----------|-------------|
| `d` | yes | Release identifier: names the work. Unique within the pubkey (NIP-01); on Wavlake's relay unique across publishers, and Wavlake hands it out |
| `title` | yes | Release title |
| `t` | yes | `["t", "album"]` for every release type, plus genres |
| `a` (`36787:` prefix) | yes | One per track, in track order |
| `release_type` | no | `single`, `ep`, `album` or `compilation` |
| `artist` | no (0..N) | Release-level credit: a name, never a pubkey |
| `p` + `artist` marker | no | As on a track |
| `h` | no (0..1) | Home group id, **authoritative for the release's tracks**. The only home tag: no pointer to the group's definition |
| `listing` | no (0..N) | `["listing", "<group-id>"]`: an offer to that group to list the release in its catalog. Publisher-initiated; not indexed. The group accepts by adding the release to its catalog set ([catalog set](/protocol/channels/#the-catalog-set)). A reader shows another signer's release in a group's catalog only while the release carries that group's `listing`, so removing the tag takes the release off that group at once |
| `p` + `listing` marker | no (0..N) | `["p", "<group owner's pubkey>", "", "listing"]`: a notice to the owner of a group the release offers itself to, the marker in the fourth position as on an identity link. `listing` cannot be asked of a relay, so the owner's client finds offers with a `#p` filter on releases. One per owner. Not an offer on its own: readers check `listing` only |
| `released` | no | Release date `YYYY-MM-DD`, or the year alone (`["released", "2025"]`) when only the year is known |
| `published_at` | no | Unix seconds: midnight UTC of a full `released` date, or 1 January of a year-only one by the signer's clock. On a release with no `released`, the moment it first went out, kept on every later edit. A reader takes the release date and the year from `released` only, since `published_at` can fall in the year before or say no date the artist gave |
| `image` | no | Cover art URL |
| `purchase` | no (0..1) | `["purchase", "<decimal>", "<currency>"]` when the release is for sale as a whole |
| `label`, `upc`, `catalog_number`, `description` | no | Catalog metadata. `description` duplicates `content` for readers that look for the tag |
| `total_tracks` | no | Track count |
| `i`, `k` | yes on Wavlake | `["i", "podcast:guid:<guid>"]` with `["k", "podcast:guid"]` (NIP-73): the GUID of the release's RSS feed, a join key for podcast-app comments and likes. Exactly one such GUID, kept and never shared, as on a track |
| `zap` | no (0..20) | Payment split, the default copied onto each track without its own |
| `alt` | yes | NIP-31 description |

## Orphans

A track whose release pointer does not resolve, or whose release does not list it, is an **orphan**. Curated surfaces (search, library, group pages) SHOULD leave orphans out. A direct `naddr` link SHOULD still resolve and play, since anyone can publish an orphan to an open relay. A publisher that drops a track from a release SHOULD delete the dropped track (NIP-09) once the edited release is out; until it does, or if the deletion fails, the dropped track is an orphan. A track with no release pointer at all is a standalone track under the base convention, not an orphan; whether to show it is the reader's policy. Wavlake's own policy is under [values Wavlake writes](#values-wavlake-writes).

## A minimal reader

1. Fetch releases: `{"kinds": [34139], "#t": ["album"]}`, narrowed by author, paged with `until`, and keep only results that carry `["t", "album"]` and that no kind `5` from their signer deletes. For a **group page**, read the group's catalog set instead ([catalog set](/protocol/channels/#the-catalog-set)): `h` is the publisher's own claim, and `#h` is a read path only on a relay that enforces it.
2. Take each release's `36787:` `a` tags **in tag order**, splitting each coordinate on its first two colons.
3. Resolve each coordinate to the newest `36787` at that address; read `title`, the `artist` tags, `image` and `url`. A coordinate that resolves to nothing, or to a deleted track, is skipped and the rest keep their order.
4. Play `url`. For a paid track that is the sample; the full song is the `audio` tag through [Paid Media](/protocol/paid-media/), or the link in `alt`.
5. To show a home group, ask the relay the release came from for the `39000` (and, for the owner, the `39001`) whose `d` is the `h` value, signed by that relay's NIP-11 `self` key ([profile](/protocol/channels/#create-edit-read)). On the group's host relay that is the answer; anywhere else it is a claim.

## Rationale

- **Why these kinds.** Several clients already read `36787` and `34139`; adopting them puts every release in front of those clients. The older audio-track kind `31337` carries mostly non-audio events on public relays, and both of its NIP proposals ([the first](https://github.com/nostr-protocol/nips/pull/1043), [the second](https://github.com/nostr-protocol/nips/pull/2442)) were closed.
- **Why coordinates instead of `e` references.** Every entity here is editable; id references would dangle after an edit.
- **Why the release owns the list.** Reordering an album touches one event instead of N, and two tracks cannot claim the same slot.
- **Why tag order and no index.** Readers of the base convention take tag order. An index that could disagree with it would show two different albums.
- **Why credits are names.** A label importing a back catalogue can credit thousands of artists without creating accounts, and a featured artist need not be on Nostr at all.
- **Why `url` is the sample on a paid track.** A client that knows nothing of payment still plays something. If `url` were the full file, an anonymous request would get 402 and the track would look broken everywhere but the host's own client.
- **No home pointer beside `h`.** A pointer to the group's definition would repeat what the host relay's `#d` read already answers, go stale whenever a group changes hands, and make readers that count every `a` tag on a `34139` as a track show one track too many.
- **NIP-99's fourth slot.** `["price", "0.01", "USD", "play"]` uses NIP-99's frequency slot, which that NIP describes for recurring payments; "play" is the noun NIP-99 asks for there.
- **NIP-31 `alt`** is kept although NIP-31 is unrecommended upstream: it costs one tag and carries the way to the full song.

## Wavlake notes

*Non-normative. How Wavlake fills the slots above, and the relay rules that are Wavlake's rather than the protocol's.*

### Which tracks are Wavlake's

Kind 36787 does not say who hosts the audio, so the kind alone does not mean Wavlake. Wavlake's own apps show **Wavlake-hosted music only**, read from `wss://relay.wavlake.com`. That relay takes a track or a release only from Wavlake's API; this rule is live. An app uploads the audio through Wavlake, signs the release and its tracks with the key that uploaded it, and sends them to `POST https://stream.wavlake.com/api/v1/music/publish` with NIP-98 authentication. The API checks every event before it writes any, then writes the release first and its tracks after it. The request, the checks and the answers are in the [Publishing music guide](/guides/publishing-music/). Playlists (`34139` without `["t", "album"]`), channel events and comments go to the relay directly. A deletion (kind `5`) that names a track, a release or a channel goes through `POST https://stream.wavlake.com/api/v1/music/delete` with the signed deletion as `{"event": …}`, NIP-98-signed by its signer. A deletion alone does not tell Wavlake: to take a release down, send a kind `5` for the release and its tracks through that call, then call `POST /api/v1/releases/unpublish` with the body `{"nostr_d_tag": "<release-d-tag>"}`, NIP-98-signed by the release's signer. Until that call, Wavlake still sells the release and serves its audio. The call answers `409` `RELEASE_STILL_ON_RELAY` while the relay still holds the release, and is safe to repeat. After it, the release and its tracks cannot be bought, and their audio answers 404 to everyone but the artist and people who already bought them. A release taken down this way can be published again through the publish call, with no new hosting charge. Other relays are unaffected, and another app's `36787` on another relay is still a valid track under this NIP, though Wavlake's apps do not show it.

A track or release sent straight to `wss://relay.wavlake.com` gets a NIP-01 OK message with `false` and words that say what to do instead:

```json
["OK", "<event-id>", false, "restricted: music on this relay is published through Wavlake. Upload at wavlake.com, or publish with Wavlake's API: https://dev.wavlake.com/guides/publishing-music/"]
```

The relay's NIP-11 document sets `limitation.restricted_writes` to `true` and points `posting_policy` at the same guide.

When the API refuses an event, its error code names the check that failed: `MUSIC_NOT_HOSTED` (Wavlake holds no such upload, or the audio is not that upload's own address), `MUSIC_NOT_UPLOADER` (signed by a key other than the one that uploaded it, or a release listing another key's track), `MUSIC_REMOVED` (the track was deleted, by its artist or by Wavlake, and it stays refused; a release its artist only took down can be published again), `RELEASE_ID_NOT_ISSUED` (a release d-tag Wavlake did not issue to the signer), `CHANNEL_ADDRESS_REQUIRED` (a release going out for the first time, or again after a take-down, from a channel that has no web address on Wavlake yet; a release Wavlake brought over from its old catalog is never refused this way), `ARTIST_NAME_RESERVED` (an `artist` credit held for a well-known artist), one of the podcast GUID codes below, or one of the ISRC codes in the track table (`MUSIC_ISRC_INVALID`, `MUSIC_ISRC_DUPLICATE`, `MUSIC_ISRC_ON_RELEASE`). The guide lists the rest.

Behind that gate the relay holds the music the API sends to these rules as well, all live. They are a second check: an app that sends music straight to the relay meets the gate's refusal above, and one that goes through the API meets the API's error code first, so a client normally never sees these words. The relay answers with them word for word:

| Rule | Refusal |
|------|---------|
| A track whose `audio` or `url` is on a Wavlake host, or that carries `["client", "wavlake"]`, carries `audio`, `url`, `["t", "music"]` and an `a` naming its `34139` release | `invalid: kind 36787 requires an audio tag (see https://dev.wavlake.com/guides/publishing-music/)`, naming every missing item |
| An `audio` or `url` on a Wavlake host is a plain `https://` address naming the track's own d-tag | `restricted: this track's audio belongs to another track`, or `invalid: this track's audio must be a plain https:// address` |
| A track whose audio is on a Wavlake host has it on `stream.wavlake.com`, and is signed by the key that uploaded that audio | `restricted: this track's audio belongs to another artist`, `restricted: no track holds this audio`, `restricted: this track's audio is not from this Wavlake environment`, or, when the owner cannot be checked, `error: could not check who owns this track's audio; try again` (retry) |
| An `h` names exactly one channel the relay knows | `restricted: content must name exactly one channel (h tag)`, `restricted: h tag must name a channel id`, `restricted: unknown channel` |
| The signer of homed music may publish in that channel | `restricted: not the publisher for this channel` |
| A track's `h` equals its release's, and both absent is a match | `restricted: track must carry the same channel (h) as its release` |

The last rule is checked only when the relay finds the track's release. When it cannot (the release is not on the relay yet, the address holds a playlist, or the lookup fails), it takes the track without comparing the two. A reader should still compare a track's `h` with its release's, and the release wins.

**A d-tag is handed out by Wavlake and held by one key.** A new track's d-tag is the id Wavlake's API gives its upload, a lowercase UUID, and its audio lives at that id. A release's d-tag is a UUID the API issues when the release is started. The API refuses a release at a d-tag it did not issue to the signer, and keeps one live release per d-tag, whoever signs it. Music moved from Wavlake's earlier site keeps that site's ids: a moved track's d-tag is its old track id, and a moved release's is its old album id. Only the move writes a release there, for the account that owned the album.

**The podcast GUID is the signer's own, fixed, and never shared.** Podcast apps name a Wavlake track or release by its `i` GUID, never by its address: their comments, likes and boosts hang off it. So the publish call refuses a track or release without the `i`/`k` pair, or with two GUIDs of its type (`MUSIC_GUID_REQUIRED`); keeps the first GUID each one goes out with, by its address (kind, pubkey, `d`), and refuses a later event at that address with another (`MUSIC_GUID_CHANGED`); refuses a GUID it cannot trace to the signer (`MUSIC_GUID_NOT_TRACED`); and refuses a GUID another live track or release holds, case aside (`MUSIC_GUID_TAKEN`). Live means it has been out and Wavlake has not taken it down, or a publish of it claimed the GUID within the last hour; a holder taken down, or whose publish never finished, gives its GUID up. A GUID is traced to the signer when it is the one worked out from the event's own coordinate (below); when it is the one the old Wavlake album or song had, for music moved from the earlier site by its owner; or when it is the one worked out from the same d-tag under a key that held the release before. An event already out keeps the GUID it holds, whatever it is, unless that GUID is traced to somebody else's music: that music then takes it. A track's GUID and a release's are kept apart, as an item GUID and a feed GUID are in a podcast app. Scheduled releases are held to the same rule when they go out. For new music, Wavlake writes the GUID as a version 5 UUID of the event's coordinate (`<kind>:<pubkey>:<d-tag>`) in the namespace `ead4c236-bf58-58c6-a2c6-a6b28d128cb6`; music moved from the earlier site keeps the GUID its old feed published, and an edit carries the live event's.

### Values Wavlake writes

- `audio` is `https://stream.wavlake.com/v1/audio/<d-tag>` with `audio/mpeg` and no bitrate, beside `["format", "mp3"]`. A d-tag with characters a URL path cannot hold is percent-escaped there. A track signed before Wavlake stopped writing the bitrate still carries `256` until its artist saves it again; that figure is not the encode, so a reader ignores it.
- The audio response's `Content-Type` names the file served: `audio/mpeg` for the MP3 Wavlake streams, whatever type the artist uploaded.
- `image` is the picture as the artist uploaded it: a JPEG, PNG or WebP of at most 10 MB. Music moved from Wavlake's earlier site may also carry a GIF or an AVIF. Most covers are square JPEGs. In a sample of 59 live ones, half were over 1 MB, the largest was 7.4 MB, and widths ran from 500 to 3,024 pixels. There is no smaller version to ask for, so an app that shows many covers resizes them and keeps its own copies. A script on any site may read the file, with `fetch` or from a canvas.
- Wavlake's apps write `access_mode` `free` or `paywall`; they do not write `honor` today, and they read an `honor` track as paid, as they read a `paywall` one. A free track's `url` is its `audio` URL.
- `url` on a paid track is `<audio-url>?preview=true`, the first 40 seconds, or the whole track when it is shorter. `preview_duration` is that number when Wavlake knows the track's length; a paid track whose length Wavlake does not know carries no `preview_duration`.
- `price` is `["price", "0.01", "USD", "play"]` on every paid track.
- `purchase` is a USD amount with exactly two decimal places (`"1.00"`, `"5.00"`), inside the bounds Wavlake sets for sales, and equal to the price the artist saved with Wavlake. Wavlake's readers also accept a whole amount or one decimal place. A single's `purchase` tag is on its track; a release carries one only when it has two or more tracks.
- The `alt` of a paid track ends with `Full song: ` and a link to the track's page on Wavlake's website, `/track/<naddr>`, the `naddr` carrying the relay hint `wss://relay.wavlake.com`. Older events may name an earlier address of the website, so a reader takes the path and the `naddr` from the link, not the host.
- A release's `a` entries carry an empty relay hint. Wavlake's apps publish at most 30 tracks in a release, and a new release names at least one genre. The event sets no limit, so a reader assumes none.
- A track that is taken down can keep its place in its release's list until the artist edits the release. Its audio then answers 404 to other listeners: a reader skips a listed track whose audio answers 404 and keeps the rest in order.
- Wavlake's apps list tracks through their releases, so a track with no release pointer is left out of lists, as an orphan is, and the artist's own studio shows both as needing attention. When an artist drops a track from a release, Wavlake's apps delete the dropped track (NIP-09) after the edited release is out.
- A scheduled release is signed ahead with `created_at` set to its go-live time and is sent at that time.
- Every release Wavlake's apps publish now names a channel in `h`, and its tracks carry the same `h`. Music published before that rule may have none, so readers handle both.
- When the artist gives no credit, the channel's name is the `artist`. Wavlake writes no `p` identity links, and no `track_number` or `video` tags; a track carries `language` when its artist named the release's language (one code for every track of the release), and none for a release with no words or no answer; a track carries its release's title in `album` and the release's full date, when it has one, in `released`.
- A track's `content` is its lyrics, or empty: Wavlake writes credits as `artist` tags, never into `content`. A release's `content` is its description.
- Every event carries `["client", "wavlake"]`, with no NIP-89 handler address.
- Zap tags carry no Wavlake leg: Wavlake's fee is taken where Wavlake settles money, never written into the event. For money Wavlake settles (plays, memberships, purchases), Wavlake's own split record is the source and the `zap` tags are its public copy. A collaborator invited without a key yet stays on the owner's weight until they claim. A zap sent from another app follows the tags. Wavlake's own tip does not read them: it pays the person who signed the track or release, at the Lightning address (`lud16`) on their own profile.

### Drafts (kind 31234)

Unfinished work, including audio-less tracks, is stored as NIP-37 draft envelopes, never as public events: `["d", <draft-id>]`, `["k", "<target-kind>"]` (36787 or 34139), `["a", "<target-kind>:<pubkey>:<draft-id>"]`, with `.content` NIP-44-encrypted to the author. **Divergence from NIP-37:** the encrypted payload is a Wavlake draft document (form state, upload references), not a serialised unsigned event, and no `expiration` is set. Other NIP-37 apps cannot render these drafts, by design.
