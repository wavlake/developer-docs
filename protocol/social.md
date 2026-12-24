# Profiles, tips and activity

How Wavlake uses profiles, names, follows, tips, the verified check and show dates, and which of them are live.

This page covers what a client can read about a person or a channel on Wavlake beyond their music: profiles and names, follows, tips, the verified check, show dates, what a person is playing and live streams. All of these are live, including Wavlake's own tip button and tips that name a track or a comment. Wavlake runs live streams only for hosts it invites; anyone signed in can chat and report a chat message.

## At a glance

| Kind | What it is | Signed by | Where it lives | Status |
|------|------------|-----------|----------------|--------|
| 0 | Profile (name, picture, bio, NIP-05 name, Lightning address) | the person | `wss://relay.wavlake.com` and other relays | live |
| 3 | Who a person follows (NIP-02) | the person | `wss://relay.wavlake.com` | live |
| 9734 | Tip request (NIP-57): signed, sent to the payee's pay endpoint, never published | the person, or a one-time key | not on a relay | live |
| 9735 | Tip receipt (NIP-57) | the payee's address server | the relays the request names | live |
| 30009 | Verified check: one badge definition per artist (NIP-58) | Wavlake's badge key | `wss://relay.wavlake.com` | live |
| 8 | Verified check: one award per grant of an artist's name or per staff verification (NIP-58) | Wavlake's badge key | `wss://relay.wavlake.com` | live |
| 31922 | A channel's show date (NIP-52) | the channel owner | `wss://relay.wavlake.com` | live |
| 30311, 1311, 31923, 30315 | Live streams, their chat, scheduled streams, a watching status | various | `wss://relay.wavlake.com` | live |
| 30315 | What a person is playing (NIP-38 `music` status), only when they turned it on | the person | `wss://relay.wavlake.com` | live |

HTTP endpoints on this page answer at `https://stream.wavlake.com/api/v1`, or at `https://wavlake.com/.well-known/` for names. Do not call `https://wavlake.com/api/v1/`: that path belongs to Wavlake's older site.

## Profiles (kind 0)

A profile is a standard NIP-01 kind 0 event: replaceable, its `content` a JSON object. Wavlake's apps always write it to `wss://relay.wavlake.com`. They read it from there, and may also read other public relays, taking the newest signed copy (on a tie of `created_at`, the lower event id).

### Fields Wavlake writes

| Field | Meaning on Wavlake |
|-------|--------------------|
| `name` | The name shown. Wavlake writes the same value to `display_name`. Wavlake's apps cut a name past 128 characters when they show it. |
| `display_name` | Same as `name` when Wavlake wrote it. Profiles other apps wrote may carry two different values: Wavlake's apps show `name`, and fall back to `display_name` only when `name` is missing or blank. |
| `about` | The bio. Wavlake's apps cut it past 512 characters when they show it. |
| `picture`, `banner` | Image URLs. |
| `website` | A link. |
| `nip05` | The person's name, as `<name>@wavlake.com` when it is a Wavlake name (see [Names](#names)). |
| `lud16` | The Lightning address tips go to (see [Tips](#tips-nip-57)). |

Wavlake keeps every other key and every tag already on the profile (for example NIP-39 identity tags another app wrote). A field the person clears is removed from the object, never written as an empty string. A profile with no fields written over one that has some is refused by Wavlake's apps.

### Example

A synthetic artist profile. The `nip05` and `lud16` values use `example.com`; on Wavlake they would read `<name>@wavlake.com`:

```json example=lists-and-social/profile
{
  "kind": 0,
  "pubkey": "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798",
  "created_at": 1764547200,
  "tags": [],
  "content": "{\"name\":\"Synth Explorer\",\"display_name\":\"Synth Explorer\",\"about\":\"Synthwave from a small studio by the sea.\",\"picture\":\"https://media.example.com/synth-explorer.jpg\",\"banner\":\"https://media.example.com/synth-explorer-banner.jpg\",\"website\":\"https://synthexplorer.example.com\",\"nip05\":\"synthexplorer@example.com\",\"lud16\":\"synthexplorer@example.com\"}"
}
```

Every example on this site is an unsigned template: it has no `id` or `sig`, so nothing about it verifies until you sign it with your own key.

### Reading a profile

```json filter=social-profile
{ "kinds": [0], "authors": ["<person-pubkey>"] }
```

Take the newest event. A read that failed, timed out or was refused is not "no profile". Wavlake's web app has a page for a person at `https://wavlake.com/profile/` followed by their hex key, `npub` or `nprofile` (the form Wavlake's own Share link uses, with the Wavlake relay as its hint), but it opens only for a visitor who is signed in to Wavlake, so it is not a link to hand to everyone.

### Writing a profile

A kind 0 replaces the whole profile, so a write that names only the changed field deletes all the others. Read the newest profile first (and wait until the relay has finished answering), change only the fields the person changed, keep every other key and tag, and publish the whole object. Include `wss://relay.wavlake.com` among the relays you send it to: Wavlake reads a person's tip address there first.

## Names

A Wavlake name is a short lowercase handle: 1 to 40 characters from `a-z`, `0-9`, `_` and `-`, starting and ending with a letter or digit. The same string is the person's NIP-05 name, a page address (`https://wavlake.com/` followed by the name) and a Lightning address. Names can be renamed and given up, and a name that is given up can later be taken by someone else. A person's page address keeps opening their channel when they rename. Wavlake refuses a new name that starts like one of its own, such as `wavlake`, `staff`, `support` or `admin`, also when it is spelled with separators (`wav-lake`); a channel's new web address meets the same refusal as `409 NAME_RESERVED_PREFIX`.

When a person takes a Wavlake name, Wavlake's apps put `<name>@wavlake.com` in their profile's `nip05`, unless the profile already shows a name from somewhere else; that one stays until the person replaces it.

### NIP-05 at wavlake.com

Ask the standard NIP-05 address, `https://wavlake.com/.well-known/nostr.json?name=<name>`, with a GET. The answer is the standard NIP-05 document:

```jsonc
{
  "names": { "<name>": "<64-hex pubkey>" },
  "relays": { "<64-hex pubkey>": ["wss://relay.wavlake.com"] }
}
```

- The name is matched in lowercase, and the key in `names` is the lowercase name: asking for `Synth` answers under `synth`. Lowercase the local part before you ask and before you compare.
- A name nobody holds answers `200` with empty `names` and `relays`. So does a request with no `name`: the directory is never listed.
- A channel's name answers with empty maps too. A channel has no key of its own and no NIP-05; read a channel from the relay instead.
- A lookup that failed on Wavlake's side also answers with empty maps, almost always with `200` (rarely `500`). Treat empty as "not confirmed", never as proof that the name is free.
- `relays` lists relays for the key; read it rather than assuming its contents. It can be empty.
- `_` (`_@wavlake.com`, shown as plain `wavlake.com`) is Wavlake's official public account; it answers with the production relay, `wss://relay.wavlake.com`, in `relays`. `_` does not follow the name pattern above, so it answers from a fixed map, never the API.
- Two names carried over from Wavlake's older site (`music` and `tickets`) still answer, with an empty `relays`.

### Resolving a name with the API

```http
GET https://stream.wavlake.com/api/v1/nip05/resolve
```

Pass the name as the query parameter `username`. This tells a client what a name points at, including channels:

```jsonc
{
  "success": true,
  "data": {
    "pubkey": "<64-hex pubkey>",
    "type": "personal",            // "personal", "community" (a channel), or "artist" (older names)
    "communityId": "<32-hex id>",  // only when type is "community": the channel id
    "pointsToCommunityId": "<32-hex id>", // optional: this person's page opens that channel
    "canonicalAccountName": "<name>",     // optional, channels only: the owner's name this channel's address redirects to
    "redirectedFrom": "<old-name>",       // only when the name asked for was a channel's old name
    "username": "<name>",          // the name this answer belongs to
    "relays": []
  },
  "timestamp": "<RFC 3339 time>"
}
```

- `404` with `NOT_FOUND`: no such name.
- `400` with `INVALID_REQUEST`: no `username` given. `400` with `INVALID_VALUE`: not a valid name.
- `500` with `DATABASE_ERROR`: the lookup failed on Wavlake's side. Retry later; it says nothing about the name.
- For a channel, `pubkey` is a registration record, not proof of ownership. Read who owns the channel from the relay (the relay-signed member list): see [where to read a channel](/protocol/channels/#where-to-read-a-channel).

### Lightning addresses

`<name>@wavlake.com` is a standard LUD-16 Lightning address, so its pay endpoint is `https://wavlake.com/.well-known/lnurlp/<name>`, asked with a GET. Whether it can be paid depends on its holder. An address that cannot be paid answers `200` with an LNURL error body (`{"status":"ERROR","reason":"..."}`), as LUD-06 says. For tips, read `allowsNostr` and `nostrPubkey` from this answer as NIP-57 describes.

## Following people (kind 3)

Follows are a standard NIP-02 contact list: one `["p", "<pubkey>", "<relay-hint>"]` tag per person followed. Wavlake's apps read and write it on `wss://relay.wavlake.com` only. Every app a person uses shares this one event, so Wavlake writes it as a merge over a finished read: it adds or removes one `p` tag, keeps every other tag (relay hints and petnames from other apps included) and keeps `content` as it was. A new entry carries the hint `wss://relay.wavlake.com`; an existing entry is never rewritten.

```json filter=social-follows
{ "kinds": [3], "authors": ["<person-pubkey>"] }
```

[A follow list](/protocol/examples/lists-and-social/follow-list.json) with two entries. Following a channel is a different event (kind 10009): see [joining, following and leaving](/protocol/channels/#joining-following-and-leaving).

## Tips (NIP-57)

A tip on Wavlake is an ordinary NIP-57 zap. There is nothing Wavlake-specific to the payment: any NIP-57 client can tip a Wavlake artist, and Wavlake takes no part of a tip.

### Who gets paid

The tip goes to the `lud16` on the newest kind 0 profile signed by the **signer**: the key that signed the release or track; for a channel, the channel's owner; for a comment, its author. Never take a Lightning address from anywhere else (a channel's description, a copy kept by an app, a credit on a track). Wavlake keeps no record of tip addresses: it reads the address from the signed profile. Wavlake's tip sheet reads it fresh each time it opens; the endpoint below may answer from a cache a few minutes old.

To ask Wavlake whether someone can be tipped right now:

```http
GET https://stream.wavlake.com/api/v1/creators/{pubkey}/destination
```

`{pubkey}` is 64 lowercase hex. A payable person answers `200`:

```jsonc
{
  "success": true,
  "data": {
    "address": "<name>@wavlake.com",  // the lud16 on the person's newest profile
    "min_sendable_msat": 1000,        // the address's own advertised range;
    "max_sendable_msat": 100000000    // Wavlake adds no limits of its own
  },
  "timestamp": "<RFC 3339 time>"
}
```

Every reason a person cannot be tipped (no profile, no address, an address that does not answer, a malformed key) answers `404` with `DESTINATION_NOT_FOUND`. The endpoint is rate limited per caller address and answers `429` with `RATE_LIMITED` past the limit. It answers whether to show a tip button; build the invoice from a fresh read of the profile and the pay endpoint, never from this answer.

### The tip request (kind 9734)

The request is signed and sent to the payee's pay endpoint callback, as NIP-57 says. It is never published to a relay.

| Tag | Required | Value | Meaning |
|-----|----------|-------|---------|
| `relays` | required | Relay URLs | Where the receipt is published. Wavlake's apps put `wss://relay.wavlake.com` first, then the tipper's own write relays (only `wss://relay.wavlake.com` for an anonymous tip). |
| `amount` | recommended; Wavlake always writes it | Millisats, as a string | The amount. When present, it must match the invoice. A reader must accept a request without it, as NIP-57 allows. |
| `lnurl` | recommended; Wavlake always writes it | The payee's bech32 `lnurl` | The pay endpoint. |
| `p` | required, exactly one | The payee's hex key | Who is tipped. |
| `a` | optional | A release: `34139:<pubkey>:<d-tag>`. A channel: `39000:<relay-pubkey>:<channel-id>`. A track: the track's `36787:<pubkey>:<d-tag>` first, then its release's when known. | What the tip is for. |
| `e`, `k` | optional, together | `e`: a comment's event id. `k`: `1111`. | A tip on a comment, paid to the comment's author. A request with no `a` and no `e` is a tip to the person. |
| `anon` | optional | No value | An anonymous tip. Wavlake signs one with a fresh one-time key. |
| `timestamp` | optional | Whole seconds into the track, 0 to 21600 | The moment of the track the tip was made at (track tips only). |

`content` is the tipper's optional public note, as in any NIP-57 request. Wavlake's apps show the notes left with tips on a song among that song's comments, with no amount, and a note with a `timestamp` also at that moment on the player's timeline. A tip is never for a playlist: Wavlake's apps read an `a` naming a kind 34139 as a release. In a channel's address, `<relay-pubkey>` is the relay's own key, which its NIP-11 document gives as `self`: see [the relay information document](/protocol/relay/#the-relay-information-document).

A tip for a release, with a note, as any NIP-57 app may send it:

```json example=lists-and-social/tip-request-release
{
  "kind": 9734,
  "pubkey": "f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "created_at": 1764547200,
  "tags": [
    ["relays", "wss://relay.wavlake.com", "wss://relay.example.com"],
    ["amount", "21000"],
    ["lnurl", "lnurl1dp68gurn8ghj7etcv9khqmr99e3k7mf09emk2mrv944kummhdchkcmn4wfk8qtmn09h8g6r90pcxcmmjv4eqw4v6c8"],
    ["p", "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798"],
    ["a", "34139:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:1e2d3c4b-5a69-4788-9a6b-5c4d3e2f1a10"]
  ],
  "content": "Love this record."
}
```

Two more: [a tip for a track](/protocol/examples/lists-and-social/tip-request-track.json), which names the track and then its release and carries a `timestamp`, and [an anonymous tip for a channel](/protocol/examples/lists-and-social/tip-request-channel.json). The anonymous example uses a placeholder key; a real anonymous request is signed by a key made for that one request and then forgotten.

### Receipts (kind 9735)

The payee's address server publishes the receipt. For `<name>@wavlake.com` addresses that is one of Wavlake's own servers, so Wavlake can see those tips. A receipt is not guaranteed: an address server may publish none, or publish it late or to other relays, so "no 9735" never means "no tip". Count a receipt as a tip only when all of these hold:

- it is signed, validly, by the `nostrPubkey` the payee's pay endpoint advertises (anyone can publish a receipt);
- it has exactly one `p`, the payee;
- its `description` is a valid signed kind 9734 whose one `p` is the same payee;
- its `bolt11` invoice's description hash is the SHA-256 of that `description`, and its amount equals the request's `amount` when one is given;
- its `P`, when present, is the request's author.

What the tip was for, the note and the `timestamp` come from the request inside `description`, which the tipper signed, never from the receipt's own tags. Take an `a` only when it names one of the payee's own releases or tracks, or a channel the payee owns, and an `e` only when it names a comment the payee wrote. Tips sent to a channel before channels became plain NIP-29 groups name it `30445:<owner-pubkey>:<channel-id>` instead of its group address: read both forms as that channel.

Every tip to a person. `<address-server-pubkey>` is the `nostrPubkey` from the payee's pay endpoint:

```json filter=social-tips-received
{ "kinds": [9735], "authors": ["<address-server-pubkey>"], "#p": ["<payee-pubkey>"], "limit": 100 }
```

The relay answers at most 100 events per filter (the `max_limit` in [the relay information document](/protocol/relay/#the-relay-information-document)), so page backwards with `until`, as [the relay page](/protocol/relay/#paging) says.

Receipts whose own tags name a release or a track. An address server may copy only the request's first `a` into the receipt, and a track tip names the track first, so a release's filter finds tips for the release itself but can miss the tips for its tracks. Ask for each track's coordinate too, or read every tip to the person and sort them by the request inside `description`:

```json filter=social-tips-for-release
{ "kinds": [9735], "authors": ["<address-server-pubkey>"], "#a": ["34139:<artist-pubkey>:<release-d-tag>"] }
```

```json filter=social-tips-for-track
{ "kinds": [9735], "authors": ["<address-server-pubkey>"], "#a": ["36787:<artist-pubkey>:<track-d-tag>"] }
```

Wavlake's apps show who tipped and, for a song, the note, never how much. That is Wavlake's choice for its own screens, not part of the protocol. A tip receipt (9735) is not a play receipt: plays settle as kind 9444, on [settlement receipts](/protocol/receipts/).

## The verified check (NIP-58)

Wavlake shows a verified check beside the account that holds a well-known artist's name, or that Wavlake staff verified by hand as an artist. It is a standard NIP-58 badge, published on `wss://relay.wavlake.com` only by Wavlake's badge key, `51d3e6b66dd1a872c174cafcbac2536ceaf474832706a03762c4d953609aaf67` (hex). A check means Wavlake confirmed the account is run by that artist or their team; it is not an endorsement. Wavlake's apps draw it only beside a name that is the verified one (the definition's `name` or one of its `variant` tags), so an account that renames itself loses the check on screen.

- **Definition (kind 30009):** one per artist. `d` is `verified-` followed by a UUID for an artist on Wavlake's reserved list, or `verified-account-` followed by the account's hex key for an artist staff verified by hand; `name` is the artist's name; `description` says what the check means; `alt` is NIP-31 text. Three tags are not always there: `image` (the check image, `1024x1024`); `variant` (Wavlake's own tag, any number), another name of the same artist that the check may also show beside; and `handle` (Wavlake's own tag), the account name a reserved artist's name was released as, which the check no longer uses. See [a definition](/protocol/examples/lists-and-social/verified-badge-definition.json).
- **Award (kind 8):** one per grant of an artist's name, or per verification staff gave, so an account that holds two artists' names has two awards. Exactly one `a`, naming the definition, and one `p`, the account, each with the relay hint `wss://relay.wavlake.com`. See [an award](/protocol/examples/lists-and-social/verified-badge-award.json).
- **Removal:** Wavlake deletes the award with a NIP-09 kind 5 that names it by `e` (never the definition's `a`) and carries `["k", "8"]`. A deleted award means no check. A deleted award cannot come back: if the same grant is owed a check again, Wavlake publishes a new award with a new id.
- Wavlake never publishes a person's profile badges list (kind 10008). Other apps show the check only if the person adds it there.

```json filter=social-verified-awards
{ "kinds": [8], "authors": ["<wavlake-badge-issuer-pubkey>"], "#p": ["<person-pubkey>"] }
```

Trust an award, a definition and a removal only when Wavlake's badge key above signed it, and an award only when its `a` names a definition the same key signed. The relay accepts badges from any key, so a badge from any other key is not Wavlake's check. Show the check only beside a name of the awarded account (its profile name, or the name of a channel it owns) that matches the definition's `name` or one of its `variant`s, each reduced the same way: accents and other marks dropped, lowercase, `&` read as `and`, only letters and digits kept. Nothing closer than an exact match counts, and a channel's web address plays no part.

## Show dates (kind 31922)

A channel's upcoming shows are NIP-52 date-based calendar events, signed by the channel's owner and homed on the channel with an `h` tag. Wavlake's channel editor writes them and keeps at most 50 per channel.

| Tag | Required | Value | Meaning |
|-----|----------|-------|---------|
| `d` | required | Wavlake writes `show-` then the date and a slug of the venue; a show whose date or venue is still to come gets `tbd` there and a random four-character suffix; a new show that would land on an existing id gets `-2`, `-3` and so on | The show's id. Kept on every edit. Treat it as opaque: never parse a date or venue out of it. |
| `start` | required | `YYYY-MM-DD`, or `9999-12-31` for a date still to come | The date. |
| `title` | required | Plain text, for example the channel's name "at" the venue; ends `(TBD)` when the date is still to come | The show's title. |
| `alt` | optional | `Live show: <title>` | NIP-31 fallback text. |
| `location` | optional | `<venue>, <city>`; a city alone is written `, <city>` | Where. Split on the first comma. |
| `r` | optional | An `https` URL | Where to buy tickets. |
| `t` | optional | `tbd` | Present when the date is still to come. |
| `h` | required on Wavlake | The channel id (32 lowercase hex) | The channel the show belongs to. |

`content` is optional detail text (500 characters at most in Wavlake's editor).

```json example=lists-and-social/show
{
  "kind": 31922,
  "pubkey": "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798",
  "created_at": 1764547200,
  "tags": [
    ["d", "show-2026-03-14-the-blue-room"],
    ["start", "2026-03-14"],
    ["title", "Synth Explorer at The Blue Room"],
    ["alt", "Live show: Synth Explorer at The Blue Room"],
    ["location", "The Blue Room, Springfield"],
    ["r", "https://tickets.example.com/synth-explorer-blue-room"],
    ["h", "a1b2c3d4e5f60718293a4b5c6d7e8f90"]
  ],
  "content": "Doors at eight. All ages."
}
```

See also [a show whose date is still to come](/protocol/examples/lists-and-social/show-date-to-come.json).

Read a channel's shows by its owner **and** its id. The relay does not check who signs a show that carries an `h`, so a filter without `authors` can return anyone's:

```json filter=social-channel-shows
{ "kinds": [31922], "authors": ["<channel-owner-pubkey>"], "#h": ["<channel-id>"] }
```

Take the newest event per `d` tag, check each one's `h` and author again, and drop shows the owner deleted (a kind 5 naming `31922:<owner-pubkey>:<d-tag>`). Read who owns the channel from the relay first: see [where to read a channel](/protocol/channels/#where-to-read-a-channel).

## Now playing (kind 30315)

A person can turn on "Share what you're playing" in their settings. It is off unless they do. While it is on and a song plays, Wavlake publishes their NIP-38 status in the `music` slot:

```json
{
  "kind": 30315,
  "content": "Intergalactic - Ana Beat",
  "tags": [
    ["d", "music"],
    ["r", "https://wavlake.com/<song address>"],
    ["a", "36787:<artist-pubkey>:<song d-tag>", "wss://relay.wavlake.com"],
    ["expiration", "<unix time the song ends>"]
  ]
}
```

`a` names the song event and `r` its page. `expiration` (NIP-40) is when the song would end, so a status nobody cleared stops showing by itself. A pause, a stop or the setting turned off publishes the same address with empty `content`, which NIP-38 reads as no status. A song whose length is unknown is said for ten minutes at a time. Watching a live stream uses the same slot (below), so check `r` before you show a song. Wavlake does not publish listening history (scrobbles).

## Live streams, chat and statuses

Live streaming is on in Wavlake's apps. Wavlake runs streams only for hosts it invites; anyone signed in can chat and report a chat message. A stream is a NIP-53 live event (kind 30311) signed by Wavlake's live service, and its chat is kind 1311. A stream scheduled ahead has a NIP-52 time-based calendar event (kind 31923) signed by its host, and a host who goes live now may post a kind 1 note quoting the stream by its address. People hidden in a chat are a NIP-51 kind mute set (30007): a host's list hides them for everyone in that chat, a viewer's only for that viewer. Reports of chat messages are NIP-56 (1984). A NIP-75 tip goal (9041) made in another app can be attached by the host through `PUT /api/v1/live/streams/{id}/goal`, and the live event then carries it as a `goal` tag; Wavlake's apps neither write nor show one.

A person who turned on sharing what they play also says which stream they watch, with a NIP-38 status (kind 30315) in the `["d", "music"]` slot, an `r` tag naming the stream and an `expiration` ten minutes ahead, renewed while they watch. A client that reads that slot as "now playing" should check `r` before it shows a song.

## Mistakes clients make

- **Writing part of a profile.** A kind 0 with only the changed field erases the rest, payment address included. Merge onto the newest copy.
- **Treating a failed read as empty.** A timeout or a refusal is not "no profile", "no follows" or "no shows". Never write over data you could not read.
- **Taking a tip address from the wrong place.** Only the signer's own newest kind 0 names where their tips go.
- **Counting unchecked receipts.** Validate every 9735 against the payee's advertised `nostrPubkey`, the embedded request and the invoice.
- **Trusting a receipt's own `a`, or its absence.** The request inside `description` says what the tip was for, and a missing receipt does not mean no tip was paid.
- **Reading one page and stopping.** The relay returns at most 100 events per filter; page with `until`.
- **Treating empty NIP-05 maps as "name is free".** They also mean the lookup failed.
- **Comparing NIP-05 names case-sensitively.** Wavlake answers under the lowercase name.
- **Taking a name's `pubkey` as a channel's owner.** Read the owner from the relay-signed channel state.
- **Reading shows without the owner's key.** Anyone can sign a 31922 with a channel's `h`.
- **Showing a verified check from any key.** Only Wavlake's badge key counts, and only beside a name that matches the definition's `name` or a `variant`.
- **Calling `wavlake.com/api/v1/`.** Wavlake's API answers at `https://stream.wavlake.com/api/v1/`.
