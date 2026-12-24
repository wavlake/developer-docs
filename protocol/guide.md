# Build a client on Wavlake

How a player, library tool or agent reads Wavlake's catalog from its relay, plays and pays for tracks with signed requests, and reads tips and receipts.

This guide shows how to build a player, a library tool or an agent on Wavlake without asking Wavlake for anything: no API key, no registration, no approval. Everything it describes is live unless a line says it is built but not switched on, proposed or retiring.

- **The catalog is public.** Tracks, releases, playlists and channels are Nostr events on a
  relay. There is no REST catalog.
- **The listener's key is the account.** A listener's credits are a balance held by Wavlake
  against their Nostr public key. Any client that can sign a request with that key can spend
  that balance.
- **Paying for a stream is one signed request.** The contract is versioned
  (`contract_version: 1`) and described in full below.

## At a glance

| What | Value |
|---|---|
| Relay | `wss://relay.wavlake.com`. Its NIP-11 `self` key signs channel metadata (`5627994f40275d3c603bd7517d7cbb2fc80e5418ee3edb204ee04ca50a3ff4c0`) |
| Kinds to read | `36787` track, `34139` with `["t", "album"]` release, `39000`/`39001` channel metadata and roles (relay-signed), `30004` a channel's catalog set, `9444` play receipts, `9735` tip receipts, `1111` comments, `30009`/`8` the verified check |
| Who signs | Tracks and releases: the artist. Playlists, comments, follows: the listener. Channel metadata, play receipts and the verified check: Wavlake's keys, below. Tip receipts: the payee's Lightning address server, with the key its pay endpoint advertises (section 15.9) |
| API host | `https://stream.wavlake.com/api/v1` |
| Audio | Wherever the track's `audio` tag points. Today that is `https://stream.wavlake.com/v1/audio/{dtag}` |
| Signed requests | NIP-98 (kind `27235`) in `Authorization: Nostr <base64>` (section 4) |
| Paying for a play | `402` from the audio URL, then POST to the audio URL plus `/pay`, then the same GET again (section 5) |
| Copy-ready jobs | Section 15 |

Wavlake signs these events with keys of its own. Trust each only when it is signed by its key.
A tip receipt (kind `9735`) has no single Wavlake key: trust one only when it is signed by the
`nostrPubkey` the payee's own Lightning address advertises in its LNURL-pay document (section
15.9). `wavlake.com` addresses do not share one key, and some older `wavlake.com` names are still
answered by an earlier address server, which advertises a key of its own.

| Events | Signed by |
|---|---|
| Channel metadata and pins, kinds `39000`–`39003` and `39005` | The relay key, `5627994f40275d3c603bd7517d7cbb2fc80e5418ee3edb204ee04ca50a3ff4c0` (the relay's NIP-11 `self`) |
| Play receipts, kind `9444` | `cb430f31576d3c6584e2b8684dbe6235e5f47c7679e0db296915d7b530e127e8` |
| The verified check: a NIP-58 badge definition (kind `30009`, `d` starting `verified-`) and its award (kind `8`, `p` = the verified account) | `51d3e6b66dd1a872c174cafcbac2536ceaf474832706a03762c4d953609aaf67`. A check that is withdrawn is deleted (kind `5`) by the same key |

Ask the relay for its own limits before you page through it:

```sh
curl -s -H "Accept: application/nostr+json" https://relay.wavlake.com
```

It answers at most 100 events for one filter (`limitation.max_limit`). The rules it applies to
writes are on [the relay page](/protocol/relay/).

### Mistakes clients make

- Reading every kind `34139` as a release. A `34139` without `["t", "album"]` is a listener's
  playlist. Ask for `"#t": ["album"]` and check the tag again yourself. A playlist can be
  private: its public tags are only `d` and `alt`, and its title and tracks are encrypted to its
  author (NIP-44) in `content`. Skip one you cannot decrypt.
- Splitting a coordinate on every colon. A d-tag may contain `:`; split on the first two only
  (section 3).
- Reading a track by its d-tag alone. Ask by author and d-tag together.
- Trusting channel metadata or pins (`39000`–`39005`) signed by any key other than the relay's `self`,
  or a play receipt or a verified check signed by any key other than Wavlake's key for it (the
  table above).
- Deciding free or paid from the track's `access_mode` tag. The audio response decides
  (section 5).
- Treating a paid track's `url` tag as the song. On a paid track it is the free 40-second sample.
- Reusing a NIP-98 event for a second POST, or hashing the body and then sending
  re-serialized bytes.
- Writing a track or release straight to the relay. Music reaches the relay only through
  Wavlake's API (section 11).
- Publishing a kind `30445` channel definition. It is retiring: a channel is a plain NIP-29 group
  now (section 3).

Companion documents:

| Document | What it covers |
|---|---|
| [Spend contract v1](/protocol/spend-contract-v1/) | The normative text of the pay contract |
| [Kind vocabulary](/protocol/kinds/) | Every Nostr kind Wavlake reads and writes, and its status |
| [Music](/protocol/music/) | Full tag tables for tracks and releases |
| [Paid media](/protocol/paid-media/) | Prices, the free sample and the `402` as protocol |
| [Channels](/protocol/channels/) | Channels as plain NIP-29 groups, their extra metadata and their catalog set |
| [Settlement receipts](/protocol/receipts/) | The kind 9444 receipt schema |
| [Music lists](/protocol/lists/) | Listeners' libraries and playlists |
| [The relay](/protocol/relay/) | What `relay.wavlake.com` accepts and refuses |


## 1. Words used here

| Word | Meaning |
|---|---|
| **Credit** | One US cent of prepaid balance. Credits are US-dollar denominated. |
| **Listener key** | The listener's Nostr key pair. Public keys are written as 64 lowercase hex characters everywhere in this guide. |
| **Track**, **release** | A piece of music (kind 36787) and the album, EP or single that contains it (kind 34139 with `["t", "album"]`). Every track belongs to a release. |
| **Channel** | The place a creator publishes: a solo artist, a band, a label. On the wire it is a plain NIP-29 group on Wavlake's relay, named by an id of 32 lowercase hex characters, and content names it with an `h` tag. Every new release on Wavlake is published in a channel; some older releases have none. |
| **d-tag** | The identifier in an event's `d` tag. Wavlake hands out track and release d-tags (UUIDs today). A track's d-tag is also the last path segment of its audio URL. |
| **Play** | One listen of one track, identified by one UUID that the client keeps for the whole listen. |
| **Member** | A listener on Wavlake's monthly plan. The contract's own word is *subscriber*, as in `subscriber_grace`. |

## 2. Where things live

| What | Where |
|---|---|
| Catalog | Nostr relay `wss://relay.wavlake.com` |
| Audio and the pay contract | The URL in the track's `audio` tag. Do not hard-code a host: read the tag. |
| Account API | `https://stream.wavlake.com/api/v1` |
| Publishing a track or a release | `POST https://stream.wavlake.com/api/v1/music/publish`, never the relay directly (section 11) |
| Search | `wss://search.wavlake.com` answers NIP-50 searches (a `REQ` whose filter has a `search` field) over public profiles, channels, releases and songs (section 15.12). It accepts no events. Its limits are in its own NIP-11 document |
| Wavlake's website | `https://wavlake.com`. Do not send API calls there: its `/api/v1/` path is not this API. |
| Names | NIP-05 at `https://wavlake.com/.well-known/nostr.json`, Lightning addresses at `https://wavlake.com/.well-known/lnurlp/<name>` (section 8) |
| Machine-readable kind list | `https://wavlake.com/nostr-kinds.json` |
| Short guide for agents | This site's `https://dev.wavlake.com/llms.txt` and `https://dev.wavlake.com/llms-full.txt` |

The audio endpoints answer under two path prefixes, `/v1/audio/{dtag}` and
`/api/v1/audio/{dtag}`. They are the same handlers. Use the path the `audio` tag gives you, and
sign exactly the URL you request (section 4).

What this guide documents is the supported surface. Anything else the API answers may change
without notice.

## 3. Reading the catalog

Releases own the track list. Read releases first, then their tracks.

The samples in this guide are JavaScript modules for a browser or Node 22 and later, and use
[nostr-tools](https://github.com/nbd-wtf/nostr-tools). To run this one, save it as `read.mjs` in
an empty folder, then:

```sh
npm install nostr-tools
node read.mjs
```

```js
import { SimplePool } from "nostr-tools";

const RELAY = "wss://relay.wavlake.com";
const pool = new SimplePool();
const tag = (event, name) => event.tags.find((t) => t[0] === name)?.[1];

// The 20 releases signed last. Ask for ["t", "album"], then check it yourself:
// a 34139 without it is a listener's playlist.
const releases = (await pool.querySync([RELAY], { kinds: [34139], "#t": ["album"], limit: 20 }))
  .filter((e) => e.tags.some((t) => t[0] === "t" && t[1] === "album"));

// created_at is when the event was signed, and an edit signs it again, so old music can
// come first. `released` is the date the music came out: "YYYY-MM-DD", or a year alone.
const released = (event) => tag(event, "released") ?? "";
releases.sort((a, b) => released(b).localeCompare(released(a)));

// A coordinate is "<kind>:<pubkey>:<d-tag>". The d-tag may contain colons,
// so split on the first two colons only.
function parseCoordinate(coord) {
  const [kind, pubkey, ...rest] = coord.split(":");
  return { kind: Number(kind), pubkey, dTag: rest.join(":") };
}

// A release lists its tracks as ["a", "36787:<pubkey>:<d-tag>", "<relay>"], in track
// order: the order of the tags is the order of the tracks.
function trackList(release) {
  return release.tags
    .filter((t) => t[0] === "a" && t[1]?.startsWith("36787:"))
    .map((t) => parseCoordinate(t[1]));
}

// One request per signer, then back into the release's order. Tracks are
// addressable, so keep the newest event at each address.
async function tracksInOrder(release) {
  const list = trackList(release);
  const byAuthor = new Map();
  for (const c of list) byAuthor.set(c.pubkey, [...(byAuthor.get(c.pubkey) ?? []), c.dTag]);
  const newest = new Map();
  for (const [pubkey, dTags] of byAuthor) {
    for (const e of await pool.querySync([RELAY], { kinds: [36787], authors: [pubkey], "#d": dTags })) {
      const key = JSON.stringify([e.pubkey, tag(e, "d")]);
      if (!newest.has(key) || e.created_at > newest.get(key).created_at) newest.set(key, e);
    }
  }
  return list.map((c) => newest.get(JSON.stringify([c.pubkey, c.dTag]))).filter(Boolean);
}

const [first] = await tracksInOrder(releases[0]);
console.log(tag(first, "title"), tag(first, "access_mode"), tag(first, "audio"));

// Close the connection when you are done, or a script waits about 20 seconds before it ends.
// The pool connects again if you use it again.
pool.close([RELAY]);
```

To find the newest music in the whole catalog, read every page of releases (the relay's order is
`created_at`) and sort them the same way. A release with no `released` tag gave no date.

What a player needs from a track:

| Tag | Use |
|---|---|
| `audio` | `["audio", "<url>", "<mime>", "<bitrate kbps>"]`, the bitrate optional. The full-playback URL, where the pay contract answers. New Wavlake tracks leave the bitrate out ([Music](/protocol/music/#values-wavlake-writes)); older ones may still say `256`. Treat it as a hint. |
| `url` | What an app that does not pay plays: the whole file on a free or pay-what-you-want track, the free 40-second sample on a paid one. |
| `access_mode` | `free`, `honor` (pay what you want) or `paywall`. A hint for your interface; the server decides at request time. |
| `price` | `["price", "0.01", "USD", "play"]` on a paid or pay-what-you-want track: the price of a play, in decimal US dollars. |
| `purchase` | `["purchase", "<dollars>", "USD"]` when the track can be bought to own. |
| `title`, `artist`, `image`, `duration` | Display. `artist` is a name and may repeat. It is never a key. `duration` is in seconds and is left out when unknown. |
| `t` | `music` on every track, then its genres. |
| `a` starting `34139:` | The release this track belongs to. The release's own list wins if they disagree. |
| `h` | The id of the channel it is published in, when it has one. |

Read tags. `content` is plain text: lyrics and credits on a track, the description on a
release. A relay returns a bounded number of events for one filter (100 on Wavlake's relay),
so page backwards with `until` rather than assuming one request returned everything, as
[the relay page](/protocol/relay/#paging) says. A track
whose release cannot be found is left out of Wavlake's own lists, though a direct link to it
still plays. An event its author deleted (kind 5) is gone even if a relay still returns it.
The full tag tables are in [Music](/protocol/music/).

### Channels

A channel is a NIP-29 group on `relay.wavlake.com`. Its owner signs the group's create and edit
events (kinds `9007` and `9002`); the relay signs what readers read:

| Kind | Signed by | What it says |
|---|---|---|
| `39000` | the relay | The channel's name, picture, about text and Wavlake's extra fields, including `["catalog", "30004:<owner>:<channel-id>", "<relay>"]`. Its `d` is the channel id. |
| `39001` | the relay | Roles. The `p` tag whose roles include `owner` is the owner. |
| `39002`, `39003` | the relay | Members and the role list. |
| `30004` | the owner | The catalog set: the releases in the channel, in display order. It is the authority for what the channel holds. |

Read them only from the relay's `self` key,
`5627994f40275d3c603bd7517d7cbb2fc80e5418ee3edb204ee04ca50a3ff4c0`. The relay's NIP-11 document
has two keys: `self` signs the channel metadata, and `pubkey` is the operator's contact key,
which signs none of it.
Do not confuse them. Content names its channel with `["h", "<channel-id>"]`; tips and comments
name a channel by its group address, `39000:<relay-pubkey>:<channel-id>`. The older channel
definition, kind `30445`, is retiring: the relay still accepts one, Wavlake no longer publishes
it, and a new client should not write it. Tips sent before channels became NIP-29 groups name
the channel by that older coordinate, `30445:<owner-pubkey>:<channel-id>`; to count every tip
to a channel, ask for both (15.9). Details:
[Channels](/protocol/channels/).

## 4. Signing requests (NIP-98)

Requests that act for a listener carry a signed Nostr event, kind 27235, as described by
[NIP-98](https://github.com/nostr-protocol/nips/blob/master/98.md):

```text
Authorization: Nostr <base64 of the signed event JSON>
```

| Rule | Detail |
|---|---|
| Kind | `27235`, empty `content` |
| `u` tag | The full URL you are requesting: scheme, host, path and query string, exactly as sent |
| `method` tag | The HTTP method in upper case |
| `payload` tag | Hex SHA-256 of the exact body bytes. Required on a POST, PUT or PATCH that has a body |
| `created_at` | Within 60 seconds of the server's clock, either side |
| Encoding | Standard base64, with padding |
| One event per write | A POST auth event can be used once. Sign a new one for every attempt, including a retry. Add a random `nonce` tag so two events signed in the same second differ. |

The auth event for the pay request in section 5.1, before it is signed (the listener key is a
placeholder; the `payload` is the real SHA-256 of that request's body):

```json example=guide/http-auth-pay
{
  "kind": 27235,
  "pubkey": "f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "created_at": 1764547200,
  "tags": [
    ["u", "https://stream.wavlake.com/v1/audio/a3f8e2d1-0b4c-4d5e-a6f7-8091a2b3c4d5/pay"],
    ["method", "POST"],
    ["nonce", "5f0c6a2e-9d41-4b7a-a8e3-1c2d3e4f5a6b"],
    ["payload", "63772ad7bd017058d228a6da63cc0773fc7ba7870e6fc0c4b76a28093c915d7a"]
  ],
  "content": ""
}
```

The examples on this site are unsigned templates: they have no `id` or `sig`, and their
`created_at` is long past, so the server would refuse them as they stand. Two more:
[the auth event for a GET of the audio](/protocol/examples/guide/http-auth-audio.json) and
[the auth event for a play confirm](/protocol/examples/guide/http-auth-confirm.json).

```js
import { finalizeEvent } from "nostr-tools";

async function nip98(url, method, bodyText, secretKey) {
  const tags = [["u", url], ["method", method], ["nonce", crypto.randomUUID()]];
  if (bodyText) {
    const digest = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(bodyText));
    tags.push(["payload", [...new Uint8Array(digest)].map((b) => b.toString(16).padStart(2, "0")).join("")]);
  }
  const event = finalizeEvent(
    { kind: 27235, created_at: Math.floor(Date.now() / 1000), content: "", tags },
    secretKey, // Uint8Array
  );
  return "Nostr " + btoa(JSON.stringify(event));
}
```

Send the same `bodyText` you hashed. Re-serializing the JSON after hashing changes the bytes
and the request is refused. A browser extension (NIP-07) or a remote signer (NIP-46) works the
same way: build the same unsigned event and pass it to the signer's `signEvent`.
[Sign a listener in](/guides/sign-a-listener-in/) has the code for each,
and what to tell a listener who already has a Wavlake account.

**No account is needed to listen or to spend.** A key that has never been seen before can
read its (zero) balance, buy credits and pay for streams. Two things differ for a key with no
Wavlake account behind it: its public key is left out of public receipts, and it cannot
become a member (the monthly plan is bought on Wavlake).

**When the browser cannot set headers.** An `<audio src>` element cannot send
`Authorization`. For GET requests on the audio endpoint only, the same signed event may
travel in the URL instead:

- Sign the URL *without* the `auth` parameter, then append `auth=<base64 event>`,
  URL-encoded.
- If other query parameters remain (`d`, `preview`), the signed URL must list them in
  alphabetical order by name with standard percent-encoding, because the server rebuilds the
  URL that way before comparing.
- The value is good for 60 seconds. A request made later with the same URL is treated as
  anonymous, and on a paid track an anonymous request is answered `402`. An `<audio>` element
  makes new range requests on its own, while it buffers and when the listener seeks, so a paid
  play driven this way can fail after 60 seconds even without a pause. Either sign a fresh URL
  before the old one runs out and set it as the source at the current position, or fetch the
  audio yourself with headers and feed it to the player.
- `auth` never authorizes a POST.

## 5. Playing a track

Take the `audio` URL. If the listener has a key, sign the first GET. The server can then
recognize a member, a purchase or a listener who is past the monthly limit. An unsigned
request to a paid track is answered `402` even when that listener has paid under their key.

Then do what the response says. Do not decide from the track's `access_mode` tag or from
anything you cached.

| Response to `GET {audio-url}` | What it means | What to do |
|---|---|---|
| `200`/`206`, `X-Stream-Type: free_access` | Free track, or a paid track played by its own author | Play. Confirm the play (5.4). |
| `200`/`206`, `X-Stream-Type: honor_unpaid` | Pay-what-you-want track, whoever plays it (its author too). It streams free. | Play. Confirm the play (5.4). |
| `200`/`206`, `X-Stream-Type: free_tier` | The listener has spent $10 this calendar month (UTC), so paid tracks are free for the rest of it | Play. Confirm the play, signed (5.4). |
| `200`/`206`, `X-Stream-Type: owned` | The listener bought this track | Play, with no payment prompt. Confirm the play, signed (5.4). |
| `200`/`206`, `X-Stream-Type: subscriber_grace` | The listener is a member with enough balance | Play now. Pay at 30 seconds heard (5.2). |
| `200`/`206`, `X-Stream-Type: paid` | This play was already paid for | Play. Nothing else to send. |
| `402`, `errorCode: PAYMENT_REQUIRED` | The listener has to pay first | Pay, then request again (5.1). |
| `402`, `errorCode: ARTIST_DEPOSIT_REQUIRED` | The release is not published yet. Any track can answer this, free and pay-what-you-want ones too | Treat the track as unavailable. |
| `404`, `errorCode: CONTENT_NOT_FOUND` | No such track, or it is not out: its artist took it down, or it was never published | Treat the track as unavailable. |

Every response that plays the full track carries `X-Stream-Session`, the UUID that identifies this play. If
you sent a valid UUID in the `X-Stream-Session` request header, it is echoed. If you sent none,
or a value that is not a UUID, the server makes a new one, except for a play you paid for: that
one is served only with the UUID it was paid under, so a missing or malformed UUID gets the
`402` again. A UUID sent as the query parameter `d` is echoed only on `paid`,
`subscriber_grace` and `owned` responses. Both headers are readable from a browser (they are
in `Access-Control-Expose-Headers`).

A player built on an `<audio>` element cannot read response headers. One request made with
`fetch` and `Range: bytes=0-0` is enough to read the status and the two headers; then hand
the URL to the element.

### 5.1 Pay as you go: pay, then play

The `402` body tells you the price and how to pay:

```json
{
  "success": false,
  "error": "Payment required to access this content",
  "errorCode": "PAYMENT_REQUIRED",
  "payment": {
    "reason": "paywall",
    "price_credits": 1,
    "currency": "usd",
    "contract_version": 1,
    "accepted_methods": [
      { "method": "ledger_debit", "endpoint": "/v1/audio/{dtag}/pay", "auth": "nip98" }
    ]
  },
  "timestamp": "2026-10-07T10:30:00Z"
}
```

| Field | Meaning |
|---|---|
| `payment.contract_version` | The version of this contract. This guide is version `1`. If it is higher than you support, tell the user to update; do not guess. |
| `payment.reason` | `paywall` for a paid track. |
| `payment.price_credits` | The price of this play in credits. A music track is 1 credit. Read it; do not assume it. |
| `payment.currency` | `usd`. |
| `payment.accepted_methods` | An ordered list. Use the first entry you support and ignore entries you do not recognize. `ledger_debit` is the one method live today. `endpoint` is a path on the host that answered, with `{dtag}` standing for the track's d-tag. It is always written under `/v1`, whichever prefix you requested; the same path under `/api/v1` is the same endpoint, so posting to your audio URL plus `/pay` is equivalent. |

Unknown fields may appear. Ignore them.

1. **Make a UUID for this play** (version 4) and keep it until the listen is over, including
   when a response is lost.
2. **Pay.** `{audio-url}` stands for the track's `audio` URL.

   ```http
   POST {audio-url}/pay
   Authorization: Nostr <event signed for this URL, method POST, with the body hash>
   Content-Type: application/json

   {"contract_version":1,"stream_session_id":"8b7f2c9e-4a1d-4e0b-9c3a-2f6d8e5b1a07","client":"com.example.player/2.1"}
   ```

3. **Request the audio again**, signed by the same key, with the UUID:

   ```http
   GET {audio-url}
   Authorization: Nostr <event signed for this URL, method GET>
   X-Stream-Session: 8b7f2c9e-4a1d-4e0b-9c3a-2f6d8e5b1a07
   ```

   The server matches the key, the track and the UUID. The UUID alone opens nothing. Where
   headers cannot be set, send the UUID as the query parameter `d` and the signature as
   `auth` (section 4).

Rules that keep a listener from being charged twice:

- Seeking, pausing, reconnecting and range requests use the **same UUID**. They cost nothing.
- Pressing play again, including repeat, is a **new play**: a new UUID and another credit.
- Sending `/pay` twice with the same key, track and UUID never charges twice. The second
  answer is `200` again.
- A UUID belongs to one track. Using it for a second track is refused with `400` and nothing
  is charged.
- Skipping after paying is not refunded.
- A paid play can be re-requested for a limited time: at the time of writing the length of
  the track plus 10 minutes, and never less than 15 minutes. This window is not part of the
  contract and may change. It is not a download.

### 5.2 Members: play, then pay at 30 seconds

A listener on the monthly plan is served the full track straight away
(`X-Stream-Type: subscriber_grace`). Send the same `/pay` request, with the
`X-Stream-Session` value from that response, when the listener has **heard 30 seconds**. If
they skip before that, send nothing and nothing is charged. How members are served may change
in a later version of the contract.

What counts as heard, for this and for 5.4:

- Time the track actually played. A pause adds nothing. A seek adds nothing: seeking to 0:29
  and playing one second is one second heard.
- A track shorter than 30 seconds counts when it finishes, and only if it was played through.

If the payment at 30 seconds fails for lack of balance, keep playing the current track. The
next paid track will answer `402` until there are credits again.

### 5.3 A free sample

```text
GET {audio-url}?preview=true
```

Serves the start of a paid track, up to 40 seconds, free, to anyone, with no key needed. The
refusals that apply to the whole track apply to the sample too: a track that is not out (taken down, or never published) answers
`404 CONTENT_NOT_FOUND`, and a track whose release is not published answers
`402 ARTIST_DEPOSIT_REQUIRED`. The value must be
exactly `true`. Nothing is charged and no play is recorded: do not call `/pay` or `/confirm`
for it. The sample is a file of its own: a range request is answered from within it (`206`,
or `416` outside it), and `X-Preview-End-Byte` gives its length in bytes. The response carries
no `X-Stream-Type` and no `X-Stream-Session`. The parameter is ignored on free and
pay-what-you-want tracks, which are served whole. A paid track's `url` tag is this same address.

How Wavlake's own clients use it, offered as a recommendation:

- When the listener cannot pay (signed out, or `/pay` answered `INSUFFICIENT_BALANCE`), play
  the sample instead of blocking, say that it is a sample, stop at its end, then offer the
  ways to pay.
- Do not sample a track that is 40 seconds or shorter: the sample would be the whole track.
- Do not offer a sample to a member. They already get the full track.

### 5.4 Confirming a play that cost nothing

A play served as `free_access`, `honor_unpaid`, `free_tier` or `owned` is counted only when
the client confirms it. Send this once, when the listener has heard 30 seconds (same rule as
5.2):

```http
POST {audio-url}/confirm
Authorization: Nostr <event signed for this URL, method POST, with the body hash>
Content-Type: application/json

{"stream_session_id":"3e1a9c47-6b2d-4f8e-a051-7c9d2b4e6f13","streamType":"free_access"}
```

This is a different play of a different track from the one in 5.1, so it has its own UUID.

- `streamType` is the `X-Stream-Type` value the audio response gave you. Do not derive it
  from the track.
- `stream_session_id` is the play's UUID.
- **Sign it whenever the listener has a key.** The signature is required for `free_tier` and
  `owned`, and for `free_access` when the listener is the track's author playing their own
  paid track: the server has to know who is asking to accept those. For `free_access` on a
  free track and for `honor_unpaid`, an unsigned confirm is accepted and recorded with no
  listener. A signature that does not verify, or was signed outside the 60-second window,
  counts as no signature here rather than a `401`. Only a reused auth event is refused
  (`401 NOSTR_EVENT_REPLAYED`).
- Never confirm a `paid` or `subscriber_grace` play. `/pay` records those.
- Sending the same confirm again is safe: the answer is `200` and nothing is written twice.

Without a confirm, the artist never sees the play.

### 5.5 The `client` tag

`client` on `/pay` is an optional, free-form label for your application, 64 bytes at most in
UTF-8 (a label with non-ASCII characters reaches the limit sooner), by convention
`name/version`. The server stores it with the payment and does nothing else with
it. Sending it, or leaving it out, changes nothing about the payment.


## 6. Endpoint reference: audio

Paths are shown under `/api/v1`. Each also answers under `/v1`, the form a track's `audio` tag
uses today. `{dtag}` is the track's d-tag.

### `GET /api/v1/audio/{dtag}`

| Request | Required | Meaning |
|---|---|---|
| `Authorization: Nostr …` | No | Identifies the listener. Needed to be recognized as a payer, a member, an owner, or a listener past the monthly limit. |
| `X-Stream-Session: <uuid>` | No | The play's UUID. Required to be served a play you paid for. |
| `Range: bytes=<start>-<end>`, `bytes=<start>-` or `bytes=-<n>` | No | One range; `bytes=-<n>` is the last `n` bytes. More than one range answers `416`. |
| `?auth=<base64 event>` | No | The signature, for clients that cannot set headers. |
| `?d=<uuid>` | No | The play's UUID, for clients that cannot set headers. Paid tracks only: do not send it on a free track. The header wins when both are present. |
| `?preview=true` | No | The free sample (5.3). |

| Response header | Meaning |
|---|---|
| `X-Stream-Type` | `free_access`, `honor_unpaid`, `free_tier`, `owned`, `subscriber_grace` or `paid`. Absent on a sample. |
| `X-Stream-Session` | The play's UUID. Absent on a sample. |
| `X-Preview-End-Byte` | On a sample only: its length in bytes. |
| `Accept-Ranges`, `Content-Range`, `Content-Length`, `Content-Type` | As usual. |
| `Cache-Control: private, no-store` | Audio responses must not be cached by shared caches. |

| Status | `errorCode` | Meaning |
|---|---|---|
| 200, 206 | | Audio |
| 402 | `PAYMENT_REQUIRED` | Pay first (5.1) |
| 402 | `ARTIST_DEPOSIT_REQUIRED` | The release is not published. `payment.reason` is `artist_deposit`; there is nothing for a listener to pay |
| 404 | `CONTENT_NOT_FOUND` | No such track, its file is empty or gone, a paid track whose audio is not finished processing, or it is not out: its artist took it down, or it was never published (still served to its artist and to listeners who bought it) |
| 416 | `RANGE_NOT_SATISFIABLE` | The range starts outside the file (or the sample), is malformed, or names more than one range |
| 429 | `RATE_LIMITED` | Section 10 |
| 500 | `INTERNAL_ERROR`, `STORAGE_ERROR` | Retry later, with a growing wait and a limit |
| 503 | `SERVICE_UNAVAILABLE` | The server could not check the payment. Nothing was served. Retry with the same UUID |
| 503 | `PROCESSING_FAILED` | On a sample only: the track's sample is not ready yet, or Wavlake does not yet know the track's length |

A signature that does not verify is not an error on this endpoint. The request is handled as
if it were unsigned.

### `POST /api/v1/audio/{dtag}/pay`

Signed. Body:

| Field | Required | Meaning |
|---|---|---|
| `stream_session_id` | Yes | The play's UUID |
| `contract_version` | Recommended | `1`. A request without it is read as version 1 while 1 is the only version |
| `client` | No | Section 5.5 |

Success, `200`:

```json
{ "success": true, "data": { "receipt": { "kind": 9444, "...": "..." }, "balance_credits": 42 } }
```

| Field | Meaning |
|---|---|
| `data.balance_credits` | The listener's balance after the payment |
| `data.receipt` | A signed kind 9444 [receipt](/protocol/receipts/) for this payment, or `null`. Treat it as optional: it is `null` when receipts are switched off on the server, when the artist has turned public receipts off, and for a listener who already bought the track. A repeated request publishes nothing new. The receipt it returns is usually the same event, with the same id; it can be a different event for the same play when the first receipt went out without the fee split (`fee`, `net`), or when the payer opened a Wavlake account in between. Identify a settlement by the receipt's `leg` tag, not by its id (section 8) |
| `data.settlement` | Present only when the artist has turned public receipts off: an unsigned record of the play for the payer, `{ "a", "amount", "unit", "settled_at" }` plus `fee_millicents` and `net_millicents` when the split is recorded. `a` is the track's coordinate; `unit` is `cent` |
| `data.stream_type` | Present only as `"owned"`: the listener bought this track, so nothing was charged and `receipt` is `null`. Request the audio again; it is served as `owned`. Confirm that play (5.4) |
| `data.ownership` | Present only when the listener's paid plays have just reached the price of the music, so it is now theirs: `{ "item", "became_yours": true }`. `item` is the coordinate of the track, or of its release (`34139:…`) when the whole release became theirs. Tell the listener; from the next play it is served as `owned`. It usually comes with an ordinary payment, and can come with `stream_type: "owned"`. You can ignore it |

| Status | `errorCode` | Meaning and what to do |
|---|---|---|
| 400 | `INVALID_REQUEST` | Bad body, a `stream_session_id` that is not a UUID, a `client` longer than 64 bytes, or a UUID already used for another track. Nothing was charged. For a bad body or field, fix the request and keep the UUID. For a UUID already used for another track, make a new UUID: this is a new play |
| 400 | `UNSUPPORTED_CONTRACT_VERSION` | The server does not speak the version you sent |
| 401 | `AUTH_REQUIRED` | No valid signature. A signature made outside the 60-second window, a wrong `u` or `method` tag and a missing, malformed or mismatched `payload` tag all land here too, never on `NOSTR_CLOCK_SKEW` or `PAYLOAD_HASH_*`: check the device clock, then sign a fresh event for this exact URL and body. The [spend contract](/protocol/spend-contract-v1/#4-the-debit--post-apiv1audiodtagpay) has the full table |
| 401 | `NOSTR_EVENT_REPLAYED` | This auth event was already used. Sign a fresh one. Keep the same UUID |
| 402 | `INSUFFICIENT_BALANCE` | Not enough credits. The body repeats the `payment` block and adds `payment.balance_credits` (which can be `0`). Offer a way to add credits. Do not retry in a loop |
| 402 | `CAP_REACHED` | The listener reached the monthly limit between your GET and this request. Not a failure: request the audio again, signed. It is served as `free_tier` |
| 402 | `ARTIST_DEPOSIT_REQUIRED` | The release is not published. Nothing was charged |
| 404 | `NOT_FOUND` | No such track, the track is not a paid one, it is not out (taken down, or never published), its audio is not finished processing, or its audio was deleted because its release was never published. Nothing was charged. A play already paid for is still answered while a track's audio is not finished. Do not call `/pay` for free or pay-what-you-want tracks |
| 409 | `CONFLICT` | The UUID was already used for a payment of a different amount |
| 429 | `RATE_LIMITED` | Section 10. Honor `Retry-After` |
| 500 | `INTERNAL_ERROR` | The payment may have been taken. Retry **with the same UUID**: a repeat never charges twice and repairs the record |
| 503 | `SERVICE_UNAVAILABLE` | Nothing was charged. Wait (honor `Retry-After` when present) and retry with the same UUID |

After any failure you cannot classify (a timeout, a dropped connection), retry with the same
UUID. A lost response can hide a payment that succeeded.

### `POST /api/v1/audio/{dtag}/confirm`

Body:

| Field | Required | Meaning |
|---|---|---|
| `stream_session_id` | Yes | The play's UUID. (`sessionId` is accepted as an older spelling; if both are sent they must match.) |
| `streamType` | Yes | `free_access`, `free_tier`, `honor_unpaid`, `honor_paid` or `owned`: the value the audio response gave you |

Success, `200`: `{ "success": true, "data": { "success": true }, "timestamp": "…" }`.

| Status | `errorCode` | Meaning |
|---|---|---|
| 400 | `INVALID_REQUEST` | Missing or unknown `streamType`; a `stream_session_id` that is not a UUID; a `streamType` the server would not have given for this track and listener; a paid play (use `/pay`); a UUID already used for another track |
| 400 | `MISSING_FIELD` | No `stream_session_id` |
| 401 | `NOSTR_EVENT_REPLAYED` | The request was signed with an auth event that was already used. Sign a fresh one |
| 404 | `CONTENT_NOT_FOUND` | No such track, or it is not out: its artist took it down, or it was never published |
| 429 | `RATE_LIMITED` | Section 10 |
| 500 | `INTERNAL_ERROR` | Retry with the same UUID |
| 503 | `SERVICE_UNAVAILABLE` | Retry with the same UUID |

An unsigned confirm, or one whose signature does not verify, is handled as coming from no
listener: accepted for a free or pay-what-you-want track, refused with `400` where the
server has to know who is asking.

## 7. The listener's balance

All of these are signed with the listener's key and need no account. The subject is always
the signing key; there is no way to ask about another key. Responses use the envelope in
section 9.

### `GET /api/v1/listener/balance`

`data`:

```json
{ "balance_credits": 1400, "subscription_credits": 400, "payg_credits": 1000, "currency": "usd" }
```

`balance_credits` is what can be spent. `payg_credits` were bought and never expire.
`subscription_credits` came with the monthly plan and do not carry over: after the member's
month ends, what is left leaves the balance and goes to artists. A key that has
never transacted gets zeros, not `404`. Wavlake's own clients do not show a member a balance.

### `GET /api/v1/listener/spending`

This month's spending against the monthly limit: `total_spent_credits`, `cap_credits`
(currently 1000, that is $10), `cap_reached`, `paid_stream_count`, `free_tier_stream_count`, and,
when available, `today_spent_credits`, `mtd_spent_credits`, `ytd_spent_credits`.

### `GET /api/v1/listener/streams`

The listener's play history. Query: `limit` (1 to 50, default 10), `offset`, `month`
(`YYYY-MM`), `paid_only` (`true` leaves out plays that cost nothing). Response: `streams`
(each with `id`, `track_d_tag`, `track_pubkey`, `track_name`, `artist_name`, `amount`,
`stream_type`, `streamed_at`), `total_count`, `limit`, `offset`.

`track_pubkey` is the key that signed the track (64-character hex), or empty when Wavlake has
no record of that id. Read the track from the relay by author and id together
(`authors: [track_pubkey]`, `#d: [track_d_tag]`). Never read it by the id alone: on a relay an
id belongs to whoever signs at it, so that read can return another key's track. `track_name`
and `artist_name` are always empty; titles and credits are on the relay.

### Anonymous listening

`GET /api/v1/listener/settings/anonymous-listening` reads the signer's choice, and
`PUT /api/v1/listener/settings/anonymous-listening` with `{"anonymous_listening": true}` (or
`false`) sets it. While it is on, the public receipts of the listener's plays and purchases name
no listener. The plays still pay, count toward the monthly limit and appear in the listener's
own history. It applies to what settles from then on. Errors: `400 INVALID_REQUEST`,
`401 AUTH_REQUIRED`, `429 RATE_LIMITED` (30 changes a minute per key).

### Adding credits

**By Lightning invoice, from any client.**

```http
POST https://stream.wavlake.com/api/v1/listener/topup/lightning
Authorization: Nostr <signed>
Content-Type: application/json

{"amount_credits":500}
```

`amount_credits` is a whole number of dollars in credits, from 100 ($1) to 10000 ($100).
The response gives `topup_id`, `charge_id`, `invoice` (a BOLT11 payment request),
`amount_sats`, `amount_credits` and `expires_at`. The dollar amount is fixed when the
invoice is issued; the invoice is valid for 10 minutes. Credits are added when the invoice is
paid, not by this call: poll `GET /api/v1/listener/balance`. Errors: `400 INVALID_REQUEST`,
`401 AUTH_REQUIRED`, `429 RATE_LIMITED` (10 a minute per key), `500 OPERATION_FAILED`,
`503 SERVICE_UNAVAILABLE` (not available, or it cannot be priced right now; retry later).

**By card.** Card checkout returns the buyer to Wavlake's own sites, so a third-party client
cannot complete it inside its own interface. Send the listener to `https://wavlake.com` to buy
credits with a card; the balance is then available to every client that signs with the same
key. The same applies to the monthly plan.

## 8. Tips, names and receipts

**Tips are not part of this API.** A tip goes from the listener's wallet to the creator's
own Lightning address and never touches the credit balance. The address is the `lud16` field
of the creator's kind 0 profile; pay it as a
[NIP-57](https://github.com/nostr-protocol/nips/blob/master/57.md) zap, or as plain LNURL-pay
when the address does not support zaps. `GET /api/v1/creators/{pubkey}/destination` (public,
no signature) does the lookup and the health check for you and returns `address`,
`min_sendable_msat` and `max_sendable_msat`, or `404 DESTINATION_NOT_FOUND` when the creator
cannot be paid right now, for whatever reason. For a `name@wavlake.com` address, Wavlake's
address server signs and publishes the zap receipt (kind 9735); trust a receipt only from the
`nostrPubkey` the address's LNURL-pay answer advertises, and read tips with section 15.9. Wavlake's own tip pays the creator's profile address only: it does
not read a release's `zap` split tags.

**Names.** An account's Wavlake name is a NIP-05 name: `https://wavlake.com/.well-known/nostr.json?name=<name>`
answers in the NIP-05 shape, and the same name is a Lightning address. A channel's name is
neither: `nostr.json` answers it with empty maps, and it only resolves through the call below.
A request with no name returns empty maps. `GET /api/v1/nip05/resolve` (public, with the name in the query parameter
`username`) says more about what is behind a `<name>@wavlake.com` name: `pubkey`, `type` (`personal` for an account's name,
`community` for a channel's), `username`, `relays`, and `communityId` (the channel id) when the
name belongs to a channel. `404 NOT_FOUND` when there is no such name.

**Receipts.** Wavlake publishes a kind 9444 receipt for each paid play, saying who was paid,
for which track and how the amount split between the artist and the platform fee. Its code
also publishes one for each confirmed play that cost nothing (section 5.4), with an amount of
`0` and no split. A play by a listener who bought the track (`owned`) gets none; an artist playing their own
track is a `free_access` play and gets one. The listener is named in
the `P` tag only when they have a Wavlake account and have not turned on anonymous listening;
otherwise the receipt names no listener. Anyone can read them from the relay; trust only the
receipt key in "At a glance". Before you count anything, check these tags:

- `stream_type` says what the receipt is for. `paid` is a play paid for in credits.
  `free_access`, `free_tier`, `honor_unpaid` and `honor_paid` are plays that cost nothing here.
  `purchase` is a sale, not a play. `generous_sweep` and `pool_distribution` are distributions
  to an artist that name no track and carry no `a` tag; an artist's cash-out publishes no
  receipt. Count payments only from `paid` (and `purchase` for sales).
- `leg` identifies one settlement. Count one settlement per `leg` value, never per event id:
  one play can, rarely, have two receipts (see the `/pay` response in section 6).
- `fee` and `net` are left out when the split was not recorded at the time.

Publishing is best-effort, so a missing receipt does not mean a payment failed. Schema and
query examples:
[settlement receipts](/protocol/receipts/).

## 9. Responses and errors

Success:

```json
{ "success": true, "data": { }, "timestamp": "2026-10-07T10:30:00Z" }
```

Error:

```json
{ "success": false, "error": "Human-readable text", "errorCode": "MACHINE_READABLE", "timestamp": "2026-10-07T10:30:00Z" }
```

Some errors add an optional `details` object whose shape depends on the `errorCode`, for
example the clock refusal below. A payment error adds the `payment` object shown in 5.1.
Branch on `errorCode`, never on the `error` text. The `/pay` success body has no `timestamp`.

Every response carries an `X-Correlation-ID` header, the audio routes (the file, its `/pay` and
its `/confirm`, section 6) included; quote it when you report a problem (section 14), with the
method, the URL without its `auth` value, the status and the `errorCode`.

Errors from the signature check, on endpoints where a signature is required (section 7):

| Status | `errorCode` | Meaning |
|---|---|---|
| 401 | `AUTH_REQUIRED` | No `Authorization` header |
| 401 | `NOSTR_AUTH_FAILED` | Wrong scheme, or the `u` or `method` tag does not match the request |
| 401 | `NOSTR_CLOCK_SKEW` | `created_at` is more than 60 seconds from the server's clock. `details` is `{ "serverTime": <unix seconds>, "skewSeconds": <created_at minus serverTime> }`. Correct your clock by `serverTime` and sign a fresh event |
| 401 | `INVALID_NOSTR_EVENT` | Not base64, not an event, or not kind 27235 |
| 401 | `PAYLOAD_HASH_REQUIRED`, `PAYLOAD_HASH_INVALID`, `PAYLOAD_HASH_MISMATCH` | The `payload` tag is missing, malformed, or does not match the body |
| 401 | `NOSTR_SIGN_FAILED` | The signature does not verify |
| 401 | `NOSTR_EVENT_REPLAYED` | This auth event was already used for a write |
| 401 | `PUBKEY_NOT_LINKED` | The key belonged to an account and was removed from it |
| 403 | `ACCOUNT_SUSPENDED` | Wavlake has put the key's account on hold. Every signed request from it is refused until Wavlake lifts the hold, and signing again does not help: stop and tell the person to contact support |
| 429 | `RATE_LIMITED` | Section 10 |
| 500 | `INTERNAL_ERROR` | The server could not look up the key's account. Retry with a fresh signature |
| 503 | `SERVICE_UNAVAILABLE` | The replay check is unavailable. Retry with a fresh signature |

On the audio endpoints (section 6) a signature is optional, so a bad or mis-timed one is not
refused with these codes: it is handled as no signature. A key whose account is on hold, or
that is paused (section 10), is still refused there, with `403 ACCOUNT_SUSPENDED` or `429
RATE_LIMITED`, and never served as if it were signed out.

## 10. Limits

| What | Limit |
|---|---|
| Audio endpoints (GET, `/pay`, `/confirm`) | 100 requests a minute per IP address |
| Signed writes (POST, PUT, PATCH, DELETE), all endpoints together | 60 a minute per key |
| `POST /api/v1/listener/topup/lightning` | 10 a minute per key |
| `GET /api/v1/creators/{pubkey}/destination` | 60 a minute per IP address |
| `POST /api/v1/feedback` | 5 an hour per IP address |
| Any request body | 15 MB |
| The relay | 100 events per filter; its other limits are in its NIP-11 document and on [the relay page](/protocol/relay/) |

A limited request is answered `429` with `errorCode: RATE_LIMITED`. The per-key limit on signed
writes sends `Retry-After: 60`. The audio endpoints' per-address limit sends no `Retry-After`:
back off for a minute, as the
[spend contract](/protocol/spend-contract-v1/#3-the-402-challenge) says.

A key that draws too many failed requests in a few minutes is paused: whatever it signs, from any
address, is answered `429` with `errorCode: RATE_LIMITED` and a `Retry-After` of an hour (a day
when it happens again within a day). Stop until that time has passed: every request in between
is refused. Requests a browser sends do not count toward a pause.

These numbers are operating values, not part of the contract, and can change without a new contract
version.

**Browsers.** The API allows every origin. It does not use cookies. Request headers allowed
across origins include `Authorization`, `Content-Type`, `Range` and `X-Stream-Session`.
Response headers readable across origins include `X-Stream-Type`, `X-Stream-Session`,
`X-Preview-End-Byte`, `Content-Range`, `X-Correlation-ID` and `Retry-After`. After a `429` or a
`503`, wait for its `Retry-After` when it has one; when it has none (the audio endpoints'
per-address limit sends none), back off on your own (a few seconds, growing on each repeat)
instead of retrying at once.

## 11. Publishing music

Music reaches `relay.wavlake.com` only through Wavlake's API: an app signs a track or a release with the artist's key and sends it to `POST https://stream.wavlake.com/api/v1/music/publish`, and a track or release written to the relay directly is refused with a `restricted:` answer. The checks, the answers and the relay's words are in the [Publishing music guide](/guides/publishing-music/). A product listing (kind 30402) also reaches the relay only through Wavlake. Everything else a client writes goes to the relay directly: a playlist, comments, follows and a channel's NIP-29 events. A deletion (kind 5) that names a track, a release or a channel goes through `POST https://stream.wavlake.com/api/v1/music/delete` (NIP-98, the same key) with `{"event": <the signed deletion>}`; a deletion of anything else goes to the relay directly. To take a release down, send a deletion (kind 5) for the release and its tracks to that call, then call `POST https://stream.wavlake.com/api/v1/releases/unpublish` (NIP-98) with `{"nostr_d_tag": "<release d-tag>"}` so Wavlake stops selling it and serves its audio only to the artist and to people who already bought it; it answers `409 RELEASE_STILL_ON_RELAY` while the relay still holds the release. A release taken down this way can be published again, at no charge.


## 12. Not covered by this guide

Listening apps are welcome now, and everything a listening app needs is in this guide:
reading the catalog, playing and paying for plays, counting free plays, the listener's
balance and adding credits by Lightning, tips, comments and receipts. Publishing music an
artist uploaded on Wavlake is section 11.

These work through Wavlake's own apps today. Opening them to other apps is the goal for later:

- Uploading and hosting music, and creator earnings and payouts.
- Buying music to own. A listening app only needs to handle the `owned` outcomes in sections 5
  and 6.

Starting or managing the monthly plan happens in Wavlake's app, on wavlake.com (section 7).

There is no published SDK yet. The samples here use `nostr-tools` and `fetch`.

Wavlake's embedded player and the audio Wavlake serves to RSS music apps each have their own
address and their own rules, and neither takes a listener's key.

## 13. Before you ship

- [ ] On a `402` whose `payment.contract_version` is higher than `1`, show "update
      required" rather than guessing.
- [ ] Ignore unknown fields and unknown `accepted_methods` entries.
- [ ] One new UUID per play. The same UUID for every seek, range request and retry of that
      play. Never the same UUID for two tracks.
- [ ] A new signed auth event for every POST, including retries.
- [ ] On `NOSTR_CLOCK_SKEW`, correct the clock by `details.serverTime` and sign again.
- [ ] On `CAP_REACHED`, request the audio again instead of showing an error.
- [ ] On `owned` (the header, or `stream_type` from `/pay`), play with no payment prompt and
      confirm the play, signed.
- [ ] On `503`, a `500` from `/pay`, or a lost response, wait and retry with the same UUID.
- [ ] Count seconds heard, not the playhead position, for the 30-second mark.
- [ ] Confirm free plays. Never confirm paid ones.
- [ ] Parse coordinates on the first two colons only.
- [ ] Read releases with `["t", "album"]` and check the tag; read tracks by author and d-tag.
- [ ] Trust channel metadata only from the relay's `self` key, play receipts only from the
      receipt key, the verified check only from its issuer key, and tip receipts only from the
      `nostrPubkey` the payee's Lightning address advertises.
- [ ] Count play receipts by `stream_type` and `leg`, never every kind 9444 as a payment.
- [ ] Send tracks and releases to `POST /api/v1/music/publish`, not to the relay. On a
      `retry` with `on_relay` true, confirm the event instead of signing it again.

## 14. Telling Wavlake something is wrong

To reach a person, write to [support@wavlake.com](mailto:support@wavlake.com). An app or an agent
can send a report instead:

`POST https://stream.wavlake.com/api/v1/feedback` takes a structured report with no signature,
16 KiB at most:

| Field | Required | Meaning |
|---|---|---|
| `submission_id` | Yes | A fresh version 4 UUID. Sending the same one again with the same content is safe; with different content it is `409 CONFLICT` |
| `category` | Yes | `bug`, `missing_capability` or `documentation` |
| `service` | Yes | `api`, `feeds`, `relay`, `sdk` or `other` |
| `intent`, `expected`, `actual` | Yes | What you tried, what you expected and what happened, in your own words, 2000 characters each at most |
| `method`, `route`, `response_status` | No | The request that went wrong: its method, its path without the query string (256 characters at most), and the status it got |
| `correlation_id` | No | The `X-Correlation-ID` of that response (every response has one, section 9) |
| `sdk_version`, `reproduction` | No | Your library's version (128 characters), and steps to reproduce (4000 characters) |

It answers `202` with the usual envelope (section 9), whose `data` is
`{ "id": "<submission_id>", "status": "received" }`. Errors:
`400 INVALID_REQUEST`, `409 CONFLICT`, `413 PAYLOAD_TOO_LARGE`, `429 RATE_LIMITED`,
`503 SERVICE_UNAVAILABLE`. Do not put keys, tokens or personal data in a report.

## 15. Recipes

Each job below is ready to send. Placeholders such as `<artist-pubkey>` are 64-character
lowercase hex keys, `<channel-id>` is 32 lowercase hex characters, and d-tags are as they
appear in the events. Send each filter to `wss://relay.wavlake.com` in a NIP-01 `REQ`; only the
searches in 15.12 go to `wss://search.wavlake.com`. The code reuses `pool`, `tag`, `parseCoordinate` and `tracksInOrder` from section 3 and `nip98`
from section 4.

### 15.1 Find a channel and its owner

The channel's metadata, by its id, signed by the relay's `self` key:

```json filter=guide-channel-metadata
{ "kinds": [39000], "authors": ["<relay-pubkey>"], "#d": ["<channel-id>"] }
```

Its roles. The owner is the `p` tag whose roles include `owner`:

```json filter=guide-channel-roles
{ "kinds": [39001], "authors": ["<relay-pubkey>"], "#d": ["<channel-id>"] }
```

### 15.2 List a channel's releases

The catalog set is the authority. Its coordinate is in the `39000`'s `catalog` tag; read it by
the owner and the channel id:

```json filter=guide-channel-catalog-set
{ "kinds": [30004], "authors": ["<owner-pubkey>"], "#d": ["<channel-id>"] }
```

Its `a` tags starting `34139:` are the releases, in display order. Read each one by address
(15.3). The relay also indexes the channel's `h` tag, which is quicker for a first screen; where
the two disagree, the catalog set wins:

```json filter=guide-channel-releases-by-h
{ "kinds": [34139], "#h": ["<channel-id>"], "#t": ["album"], "limit": 100 }
```

### 15.3 Resolve a release to its tracks, in order

The release by its address, `34139:<artist-pubkey>:<release-d-tag>`:

```json filter=guide-release-by-address
{ "kinds": [34139], "authors": ["<artist-pubkey>"], "#d": ["<release-d-tag>"] }
```

Take its `a` tags starting `36787:`, in tag order, split each on its first two colons, and read
the tracks by author and d-tag in one filter:

```json filter=guide-release-tracks
{ "kinds": [36787], "authors": ["<artist-pubkey>"], "#d": ["<first-track-d-tag>", "<second-track-d-tag>"] }
```

Put them back in the release's order (`tracksInOrder` in section 3 does both steps). Tracks also
point back at their release, which helps find a release from a track; the release's own list
still wins:

```json filter=guide-tracks-pointing-at-release
{ "kinds": [36787], "#a": ["34139:<artist-pubkey>:<release-d-tag>"] }
```

### 15.4 Find the stream URL

```js
const audioUrl = tag(track, "audio");        // the full song, where the pay contract answers
const sampleUrl = tag(track, "url");          // the free sample on a paid track, the song otherwise
const paid = tag(track, "access_mode") === "paywall"; // a hint only: the response decides
```

### 15.5 Play the free sample of a paid track

No key and no payment. `audio_url` holds the track's `audio` tag.

```sh
curl -s -D - -o sample.mp3 "$audio_url?preview=true"
```

The answer is `200` with `X-Preview-End-Byte`, and no `X-Stream-Type`. Record nothing for it.

### 15.6 Read a 402 challenge

```sh
curl -s "$audio_url" -H "Range: bytes=0-0"
```

An unsigned request to a paid track answers `402` with the body in 5.1. Read
`payment.contract_version`, `payment.price_credits` and the first entry of
`payment.accepted_methods` you support.

### 15.7 Pay, then play

```js
async function playPaid(track, secretKey) {
  const audioUrl = tag(track, "audio");
  const play = crypto.randomUUID(); // one UUID for this listen, kept through retries
  const get = async () =>
    fetch(audioUrl, {
      headers: {
        Authorization: await nip98(audioUrl, "GET", "", secretKey),
        "X-Stream-Session": play,
        Range: "bytes=0-0",
      },
    });

  let res = await get();
  if (res.status !== 402) return { res, play };

  const { errorCode, payment } = await res.json();
  if (errorCode !== "PAYMENT_REQUIRED") return { res, play };
  if (payment.contract_version > 1) throw new Error("update required");
  if (!payment.accepted_methods.some((m) => m.method === "ledger_debit")) throw new Error("no method this client supports");

  const payUrl = audioUrl + "/pay"; // the same endpoint the 402's accepted_methods names
  const body = JSON.stringify({ contract_version: 1, stream_session_id: play, client: "com.example.player/2.1" });
  const paidRes = await fetch(payUrl, {
    method: "POST",
    headers: { Authorization: await nip98(payUrl, "POST", body, secretKey), "Content-Type": "application/json" },
    body,
  });
  const paidBody = await paidRes.json();
  if (!paidRes.ok && paidBody.errorCode !== "CAP_REACHED") return { res: paidRes, play, error: paidBody };

  res = await get(); // the same UUID: served as paid, owned or free_tier
  return { res, play, receipt: paidBody.data?.receipt ?? null };
}
```

On `INSUFFICIENT_BALANCE`, offer the sample (15.5) and a way to add credits. On a timeout, a
`500` or a `503`, call `/pay` again with the same `play` UUID and a fresh signature. For an
`<audio>` element, send the UUID as `?d=` and a fresh signature as `?auth=` instead of the
headers (section 4).

### 15.8 Read a listener's balance

```js
const url = "https://stream.wavlake.com/api/v1/listener/balance";
const res = await fetch(url, { headers: { Authorization: await nip98(url, "GET", "", secretKey) } });
const { data } = await res.json(); // { balance_credits, subscription_credits, payg_credits, currency }
```

### 15.9 Read tips on a track

A tip receipt (kind 9735) is signed by the key the payee's Lightning address names as its
`nostrPubkey`: fetch the LNURL-pay document of the creator's `lud16`, as NIP-57 describes, and
trust a receipt only from that key. A tip receipt has no single Wavlake key: this holds for
`name@wavlake.com` addresses too, which do not share one key (some older names are answered by an
earlier address server). Ask each address for its key rather than assuming one.
NIP-57 has a receipt published to the relays its zap request lists, so a tip sent from another
app may be on other relays as well. NIP-57 has the address server copy the zap request's `a`
tag onto the receipt, which is how Wavlake's own reader finds the receipts for a track:

```json filter=guide-track-tips
{ "kinds": [9735], "authors": ["<address-server-pubkey>"], "#a": ["36787:<artist-pubkey>:<track-d-tag>"] }
```

What a tip was for is decided by the zap request inside the receipt's `description` tag, which
the tipper signed, not by the receipt's own tags. Read the request's first `a` tag. Wavlake's own
tip button names a track first and its release second, so a request whose first `a` is a release
is a tip on the release as a whole. The request's `content` is the tipper's public note, and an
optional `["timestamp", "<seconds>"]` tag names the second of the track the tip was made at;
Wavlake shows those notes in the song's comments (section 15.10). It never shows the amount.

A channel's tips name its group address, `39000:<relay-pubkey>:<channel-id>`. Tips sent before
channels became NIP-29 groups name `30445:<owner-pubkey>:<channel-id>` instead (section 3), so
ask for both:

```json filter=guide-channel-tips
{ "kinds": [9735], "authors": ["<address-server-pubkey>"], "#a": ["39000:<relay-pubkey>:<channel-id>", "30445:<owner-pubkey>:<channel-id>"] }
```

Every tip to a creator, from any app:

```json filter=guide-creator-tips
{ "kinds": [9735], "authors": ["<address-server-pubkey>"], "#p": ["<artist-pubkey>"] }
```

Check each receipt as NIP-57 says, against the zap request inside its `description` tag.

### 15.10 Read comments on a track

Comments on a song are NIP-22 comments (kind 1111) whose root is the track's coordinate:

```json filter=guide-track-comments
{ "kinds": [1111], "#A": ["36787:<artist-pubkey>:<track-d-tag>"], "limit": 50 }
```

Some apps write a top-level comment with only the lowercase tags, so ask for `"#a"` as well and
merge the two answers by event id:

```json filter=guide-track-comments-lowercase
{ "kinds": [1111], "#a": ["36787:<artist-pubkey>:<track-d-tag>"], "limit": 50 }
```

Keep a comment only when its root is the track: its `A` tag, or its `a` tag when it has no `A`,
is the track's coordinate. Use the same filters with a release's coordinate for comments on the
release as a whole. Drop any comment that carries an `h` tag: that one belongs to a channel's
discussion. Drop a comment its author deleted:

```json filter=guide-comment-deletions
{ "kinds": [5], "#e": ["<comment-event-id>"] }
```

Count a deletion only when its `pubkey` is the comment's author and its `created_at` is at or
after the comment's.

A top-level comment on a song may carry `["timestamp", "<seconds>"]`: the second of the song it
is about, a whole number. Wavlake marks those comments along the song's position bar. A reply
does not carry one. Wavlake's song comments also show the public notes left with tips on the
song, read from its tip receipts (section 15.9).

### 15.11 Read the play receipts for a track

```json filter=guide-track-receipts
{ "kinds": [9444], "authors": ["<receipt-pubkey>"], "#a": ["36787:<artist-pubkey>:<track-d-tag>"] }
```

`<receipt-pubkey>` is the receipt key in "At a glance",
`cb430f31576d3c6584e2b8684dbe6235e5f47c7679e0db296915d7b530e127e8`. This returns free plays and sales as
well as paid plays: read each receipt's `stream_type` before counting it, and count one
settlement per `leg` tag (section 8). The tags are in [settlement receipts](/protocol/receipts/).

### 15.12 Search

Send a filter with a `search` field (NIP-50) to `wss://search.wavlake.com`. The catalog relay
refuses a filter that has one, and the search relay refuses a filter that has none. Releases:

```json filter=guide-search-releases
{ "kinds": [34139], "#t": ["album"], "search": "<search-words>", "limit": 20 }
```

Songs:

```json filter=guide-search-songs
{ "kinds": [36787], "search": "<search-words>", "limit": 20 }
```

Channels:

```json filter=guide-search-channels
{ "kinds": [39000], "authors": ["<relay-pubkey>"], "search": "<search-words>", "limit": 20 }
```

People:

```json filter=guide-search-people
{ "kinds": [0], "search": "<search-words>", "limit": 20 }
```

```js
const SEARCH = "wss://search.wavlake.com";
const found = await pool.querySync([SEARCH], { kinds: [34139], "#t": ["album"], search: "love", limit: 20 });
for (const release of found) console.log(tag(release, "artist"), "-", tag(release, "title"));
pool.close([SEARCH]);
```

The answer is the signed events, best match first: keep that order. A search is 2 to 100
characters and answers at most 50 events, with no second page: `since`, `until` and tags only
leave matches out. A channel with no music out is found by its exact name or address only.
