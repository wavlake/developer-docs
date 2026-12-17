# Paid media

How a Nostr event says its media file costs money, how any client plays the free sample, and how a client pays the host for the full file.

This proposed NIP describes how an event that names a media file says the file costs money, how any client plays the part that is free, and how a client pays the file's host for the rest. On Wavlake the tags, the free sample and the `ledger_debit` payment method are live.

## At a glance

A non-normative summary for a client author. The normative text starts at [Terms](#terms).

- **Kinds.** Music tracks, kind `36787` ([Music](/protocol/music/)). Any kind whose event names a media file in a `url` tag or an `imeta` entry (NIP-92) MAY use the same tags.
- **Who signs.** The item's author. On Wavlake the artist signs every track, and Wavlake's API writes it to Wavlake's relay; the relay takes music from no one else.
- **Where to read.** Any relay that holds the event. Wavlake's is `wss://relay.wavlake.com`. A relay cannot filter on `access_mode` or `price` (NIP-01 indexes single-letter tags only), so fetch the tracks and read their tags.
- **Where to pay.** The origin of the track's `audio` URL. On Wavlake that is `https://stream.wavlake.com`, and the HTTP calls are [spend contract v1](/protocol/spend-contract-v1/).

One track by its address:

```json filter=paid-media-track-by-address
{"kinds": [36787], "authors": ["<artist-pubkey>"], "#d": ["<track-d-tag>"]}
```

An artist's tracks, to read each one's `access_mode`:

```json filter=paid-media-artist-tracks
{"kinds": [36787], "authors": ["<artist-pubkey>"], "limit": 100}
```

### A minimal paid track

A minimal paid track in the shape Wavlake's builder writes. `url` is the free 40-second sample, `audio` is the full file behind the 402, and `price` is a display hint. A real Wavlake track usually carries more: `image` (the cover), `released` when its release has a full date, and `zap` tags when the release has a split.

```json example=paid-media/track-paid
{
  "kind": 36787,
  "pubkey": "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798",
  "created_at": 1764547200,
  "tags": [
    ["d", "3f2b8c1e-6a4d-4f9e-b7c2-9d1e5a0f8b34"],
    ["title", "Glass Harbor"],
    ["duration", "198"],
    ["a", "34139:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:e1a7c5b9-3d2f-4a6e-8b1c-7f9d0e2a4c63"],
    ["h", "9f2c41ab7d0e4c6180b35ea9c7d21f08"],
    ["access_mode", "paywall"],
    ["price", "0.01", "USD", "play"],
    ["preview_duration", "40"],
    ["url", "https://stream.wavlake.com/v1/audio/3f2b8c1e-6a4d-4f9e-b7c2-9d1e5a0f8b34?preview=true"],
    ["audio", "https://stream.wavlake.com/v1/audio/3f2b8c1e-6a4d-4f9e-b7c2-9d1e5a0f8b34", "audio/mpeg"],
    ["format", "mp3"],
    ["t", "music"],
    ["artist", "Synth Explorer"],
    ["alt", "Music track: Glass Harbor by Synth Explorer. Full song: https://wavlake.com/track/naddr1qvzqqqy0kvpzq7d7vel0nh9m4326qc54e6rskpczn07dktww9rv4nu5ptvt0s9ucqythwumn8ghj7un9d3shjtnhv9mxccttv5hxxmmdqqjrxe3jvguxxvt995mxzdry956xvwt9943rwcej95ukgvt9x4snqe3cvgengsyjsmq"],
    ["album", "Glass Harbor"],
    ["i", "podcast:item:guid:50298a90-1045-51cb-a56e-7a0ea6dc82e4"],
    ["k", "podcast:item:guid"],
    ["client", "wavlake"]
  ],
  "content": ""
}
```

It is an unsigned template with a placeholder key: it has no `id` and no `sig`, so nothing in it verifies, and its addresses answer nothing. Sign it with your own key to test a parser. The release its `a` tag names is not among the examples; a curated view leaves out a track its release does not list ([orphans](/protocol/music/#orphans)), while a direct link to it still plays. Compare it with [a free track](/protocol/examples/music/track-free.json), whose `url` is the full file, and [a paid track that is also for sale](/protocol/examples/music/track-paid.json), which adds a `purchase` price and a payment split.

## Mistakes clients make

- **Pointing a bare `<audio>` element at a paid item's `audio` URL.** Every such load is a 402. Play `url` (the sample), or sign the request and pay as below.
- **Playing the sample as the song.** On a `paywall` item `url` is the sample. Label it as a sample, stop at its end, and do not auto-advance into the next item as if the song had finished.
- **Calling the debit for a `free` or `honor` item.** There is nothing to pay. Wavlake answers 404.
- **Minting a new session id to retry a debit.** The debit is idempotent on the session id: retry a failed or timed-out debit with the **same** id, or the listener may pay twice. Mint a new id only for a new play.
- **Reusing a session id for another play or another item.** One id is one play of one item. Wavlake refuses an id already spent on another track with 400 `INVALID_REQUEST`.
- **Leaving the `payload` tag off the debit's NIP-98 event, or reusing a NIP-98 event.** The debit has a body, so its auth event MUST carry the body's SHA-256. Each signed write is accepted once: a second use is refused (`NOSTR_EVENT_REPLAYED` on Wavlake).
- **Signing a different URL from the one requested.** The NIP-98 `u` tag is the exact URL, scheme, host, path and query included. Substitute `{dtag}` in the advertised endpoint first, then sign the result.
- **Signing a play once.** A host reads the listener's key from the request in hand, every time. A seek or a re-buffer is a new Range request and needs a signature the host still accepts as fresh (on Wavlake, `created_at` within 60 seconds of the server's clock). A session id alone entitles nothing: without a fresh signature the request is anonymous and gets the 402, even after the debit.
- **Treating every 402 as a price.** Only a 402 whose `payment.reason` is `paywall` is a play to pay for. Wavlake also answers 402 `ARTIST_DEPOSIT_REQUIRED` (with `payment.reason` `artist_deposit`) for a track whose release is not out yet: do not pay and do not retry.
- **Treating `CAP_REACHED` as a failure.** It means the listener has reached the host's spending cap. Request the file again, signed by the listener's key: it now plays free. An unsigned request gets the 402 again.
- **Requiring a receipt.** The debit's answer MAY carry one. A client MUST play without it.
- **Trusting the `price` tag over the host.** The tag is a display hint signed by the author. The host's 402 is what is charged.
- **Comparing currency codes by case.** The `price` tag says USD in upper case; Wavlake's 402 says `usd`. Compare case-insensitively.

## Terms

- **Host.** The HTTP origin that serves the full media file, named by the event's `audio` tag. The host sets the price, takes the payment, serves the file and, if it publishes receipts, signs them. A host is not a relay. An event may be on any relay, and one host may serve files for events signed by many keys.
- **Listener key.** The Nostr key of the person playing.
- **Play.** One listen of one item, identified by one session id the client keeps for the whole listen.
- **Credential.** A NIP-98 signature by the listener's key. A request that carries none is anonymous. A play's session id is not a credential on its own: on the `ledger_debit` path it travels with the listener's signature, and a session id with no signature entitles nothing.

## Tags on the media event

| Tag | Required | Values | Meaning |
|---|---|---|---|
| `access_mode` | optional | `free`, `honor` or `paywall` | `free`: plays in full, nothing to pay. `honor`: plays in full, payment invited. `paywall`: a full play is paid. Absent means `free` |
| `price` | on `paywall` and `honor` items | `["price", "<decimal>", "<currency>", "play"]` | The price of one full play, in NIP-99's shape: a decimal string and an ISO 4217 code. A display hint; the host's 402 answer is authoritative |
| `preview_duration` | optional, on `paywall` items | `["preview_duration", "<seconds>"]` | Length of the free sample, in whole seconds |
| `purchase` | optional, on a track or a release | `["purchase", "<decimal>", "<currency>"]` | The buy-to-own price, in NIP-99's shape. Present only when the item is for sale; bought at the host ([Buying an item](#buying-an-item)) |
| `url` | required | `["url", "<url>"]` | What any client plays ([below](#the-url-tag)) |
| `audio` | required | `["audio", "<url>", "<mime>", "<bitrate>"]`, the bitrate optional | The full-playback URL at the host. Answers an unpaid request with HTTP 402 when `access_mode` is `paywall` |
| `zap` | optional, on a track or a release | `["zap", "<pubkey>", "<relay>", "<weight>"]` | The tip split (NIP-57 Appendix G). It carries no leg for the host |
| `alt` | required on a `paywall` item | `["alt", "<text>"]` | NIP-31 text. On a `paywall` item it SHOULD end with a URL where the full file can be played |

### The `url` tag

- **`free` and `honor` items:** `url` is the full file.
- **`paywall` items:** `url` is the free sample. It plays the first `preview_duration` seconds to anyone, with no sign-in. Nothing is charged and nothing is recorded. An item no longer than its sample is its own sample.

A client that knows nothing of this NIP plays `url` and gets the sample. If `url` were the full file, an anonymous request would get 402 and the item would look broken in every client but the host's. Clients SHOULD label a sample as a sample and SHOULD NOT auto-advance at its end.

### Honor items

An `honor` item plays in full and is never answered with a price to pay. (A host may still refuse an item that is not released yet; on Wavlake that is the 402 `ARTIST_DEPOSIT_REQUIRED` in [Mistakes clients make](#mistakes-clients-make), which no client pays.) A client that wants to pay for it zaps the item's `zap` split, or the author's Lightning address when the item has none. That is a tip, recorded as a kind `9735`; it buys nothing and needs nothing from the host.

## Playing the full file

A client requests the `audio` URL. On a `paywall` item a request that no credential entitles to the file is answered **402 Payment Required**, with a JSON body whose `payment` member lists the ways to pay:

```http
HTTP/1.1 402 Payment Required
Content-Type: application/json
```

```json
{
  "payment": {
    "contract_version": 1,
    "reason": "paywall",
    "price_credits": 1,
    "currency": "usd",
    "accepted_methods": [
      { "method": "ledger_debit", "endpoint": "/v1/audio/{dtag}/pay", "auth": "nip98" }
    ]
  }
}
```

| Field | Meaning |
|---|---|
| `contract_version` | Integer. The version of the host's pay contract. Additive changes never bump it; a client MUST ignore fields and methods it does not know |
| `reason` | `"paywall"` on this surface. A host MAY use the same envelope for other payment-required answers, and a client MUST NOT offer to pay any other `reason` |
| `price_credits`, `currency` | The price of one play as an integer count of the host's credit, and the ISO 4217 currency that credit is denominated in, compared case-insensitively. A host SHOULD make one credit the minor unit of `currency`. Present when `ledger_debit` is offered |
| `accepted_methods` | The methods the host takes, in the host's order of preference. Each entry names a `method`, its `endpoint` and its `auth` scheme, plus any method-specific fields. A client uses the first entry it supports |

An `endpoint` is a path on the origin of the `audio` URL, or an absolute `http` or `https` URL on that same origin. A client MUST NOT sign or send a payment to an absolute `endpoint` on any other origin; it treats the method as one it cannot use. It MAY contain the literal text `{dtag}`, which the client replaces with the item's `d` tag value, percent-encoded as one path segment, before it requests or signs the URL.

Other members of the body (an error message, a status flag) are the host's own.

Clients MUST NOT point a bare media element at `audio` without a credential: every such load is a 402.

One method is defined, `ledger_debit`, and it is live on Wavlake.


### `ledger_debit`: a balance the host holds

The host holds a prepaid balance for the listener's **pubkey**. Any client that can produce a NIP-98 event for that key can spend it, so the balance follows the listener from client to client.

```text
GET  <audio>      Authorization: Nostr …  → 402, `ledger_debit` offered
POST <endpoint>   Authorization: Nostr …  → 200, the debit is made
GET  <audio>      Authorization: Nostr …  → 200, the full file
                  X-Stream-Session: <id>
```

- The debit request is signed with NIP-98 (kind `27235`) by the listener's key, and the event MUST carry NIP-98's `payload` tag, the SHA-256 of the body, which NIP-98 itself leaves optional. The body is JSON: `contract_version`, a `stream_session_id` the client mints (a UUID, one per play) and the optional label in [Attribution](#attribution). [A debit's auth event](/protocol/examples/guide/http-auth-pay.json) shows the shape (an unsigned template, like every example).
- The debit is **idempotent on the session**: repeating it never charges twice.
- On success the host answers `200`. The body MAY carry a signed [settlement receipt](/protocol/receipts/) and the remaining balance.
- The client then repeats the GET, signed with NIP-98 and carrying the session id in the `X-Stream-Session` header. The host serves the full file to that key for that session while its grant lasts. Every later request for the file, each Range request a seek, re-buffer or reconnect makes included, carries the same session id **and a fresh signature**: the host identifies the listener from each request, so a request whose signature it no longer accepts is anonymous and gets the 402.
- The debit's answers a client MUST handle, each with a top-level `errorCode`:

| Status | `errorCode` | Meaning, and what the client does |
|---|---|---|
| 200 | | Debited. `data.receipt` MAY carry the signed receipt (it MAY be `null`), `data.balance_credits` the remaining balance. `data.stream_type` of `owned` means the key already owns the item: nothing was charged, play it |
| 402 | `INSUFFICIENT_BALANCE` | The balance is below the price; the same `payment` block is repeated. Play the sample, or offer a way to add funds |
| 402 | `CAP_REACHED` | The listener reached the host's spending cap between the two requests. Not a failure: repeat the GET, signed, and it now serves free |
| 400 | `INVALID_REQUEST` | The body is malformed, the session id is not a UUID, the `client` label is too long, or the session id was already spent on another item. For the last, mint a fresh id: this is a new play. Do not resend the same id |
| 400 | `UNSUPPORTED_CONTRACT_VERSION` | The host no longer speaks this version. Tell the listener to update |
| 401 | `AUTH_REQUIRED` | The NIP-98 event is missing or invalid |
| 401 | `NOSTR_EVENT_REPLAYED` | This NIP-98 event was already used. Sign a new one and retry with the same session id |
| 404 | `NOT_FOUND` | Unknown item, or nothing to debit (a free item). Never call the debit for a `free` or `honor` item |
| 409 | `CONFLICT` | The session id was already debited for a different amount. Treat it as a failed play |
| 429 | `RATE_LIMITED` | Too many requests. Back off, then retry with the same session id |
| 500 | `INTERNAL_ERROR` | The debit may have been taken without the play being registered. Retry with the **same** session id: the retry completes the play and never charges again |
| 503 | `SERVICE_UNAVAILABLE` | Fail closed: nothing was debited and nothing will serve. Retry with backoff, with the same session id |

A host MAY define further codes. A client treats an unknown 4xx code as a failure of that play, and retries an unknown 5xx code with the same session id, never a new one: an unknown 5xx does not say whether the debit was taken. Wavlake's further codes are in [spend contract v1](/protocol/spend-contract-v1/).

### Serve-then-debit

A host MAY serve a paid file to a listener it trusts, such as a member of a monthly plan, before the debit. It then answers the signed GET with `200`, `X-Stream-Type: subscriber_grace` and `X-Stream-Session: <id>`. The client MUST send the debit with that session once the host's play threshold has been heard: 30 seconds of media time, or the whole file when it is shorter and played through, unless the host's contract says otherwise; a pause or a seek adds nothing. Skipping before the threshold charges nothing. A client that will not run that timer MUST NOT play a `subscriber_grace` response. The debit is idempotent on the session, so retries and duplicate timers are safe.

What a host does beyond this is the host's contract and is discovered from its documentation, never assumed: it MAY grant free plays after a spending cap, serve an item the key has bought without a charge, or define query-string carriers for the NIP-98 event and the session id so that a bare `<audio>` element can play. How a listener funds a balance is the host's business too.

Before the full file plays, a play takes three NIP-98 request signatures (kind `27235`): the probe, the debit and the full GET. It takes two under serve-then-debit, where the probe already serves the file, and it can take two at a host that accepts a GET's event again within its freshness window, as Wavlake does, because the probe and the full GET name the same URL. Later Range requests for the same file need a signature the host still accepts as fresh, so a long play or a seek adds more. The probe is signed so the host can recognise an owner, a member or a capped listener. A signer that asks on every signature asks several times per play. Clients SHOULD offer the listener a one-time approval of NIP-98 signatures for the host.


### Attribution

The debit body MAY carry a label for the client that made it:

| Field | Meaning |
|---|---|
| `client` | A free-form label, at most 64 bytes in UTF-8, `name/version` by convention. A host MUST accept it and MAY ignore it. Nothing is paid on it |


### Auto-pay

A client MAY pay without asking each time **only after the listener turns it on**, with a limit the listener chose. A client MUST show the price before the first paid play and SHOULD show what has been spent.

## Buying an item

An item with a `purchase` tag is bought **at the host**, through the host's own checkout. A client that does not implement that checkout sends the listener there ([below](#clients-that-take-no-payment)). Once bought, the item plays wherever the buyer's key goes: the host serves the owner's full file on a NIP-98-signed GET with no 402 and no charge, and SHOULD publish a purchase [receipt](/protocol/receipts/).

Zaps on an item are **tips**. They follow the item's `zap` split, carry no leg for the host, and buy nothing.

## Clients that take no payment

- **NIP-89.** The host MAY publish a handler (kind `31990`) for the kinds it serves, so clients that support NIP-89 can offer to open the item in the host's app.
- **`alt`.** A `paywall` item's `alt` ends with the link to the full file.

## Relationship to other NIPs

- **Exclusive content** ([an open draft NIP](https://github.com/nostr-protocol/nips/pull/2156)) gates who may *read an event* at a relay. This NIP gates the *file* behind a public event. They do not overlap; a supporter-only release could use both.
- **NIP-57** zaps and Appendix G splits carry tips to an item's recipients. A zap buys nothing.
- **NIP-98** signs the balance debit. **NIP-99**'s `price` shape is reused for prices.
- **NIP-89** advertises the host's client to clients that take no payment.


---

## Wavlake as a host

*Non-normative. How Wavlake fills the slots above, and what is Wavlake policy rather than protocol. The HTTP contract in full is [spend contract v1](/protocol/spend-contract-v1/).*

| Slot | Wavlake's value |
|---|---|
| Host | The origin of the track's `audio` tag: today `https://stream.wavlake.com`, with each file at `/v1/audio/<d-tag>`. Read the tag; do not hard-code it |
| Kinds and modes | Music tracks, kind `36787`. Wavlake's own app publishes `free` and `paywall` tracks; it does not publish `honor` tracks today, though its server plays one in full |
| Ledger unit | 1 credit = US$0.01. Every paid music track costs 1 credit a play: its `price` tag is `["price", "0.01", "USD", "play"]` and the 402's `price_credits` is `1`, `currency` `"usd"` |
| `ledger_debit` endpoint | `/v1/audio/{dtag}/pay` on the audio origin, as the 402 names it. The three audio routes (the file, the debit and the play confirm) also answer under `/api/v1/`, for example `POST https://stream.wavlake.com/api/v1/audio/{dtag}/pay`. Sign the URL you actually request |
| Who can pay | Any key. A key needs no account to spend a balance it holds. A key linked to a closed Wavlake account is treated as anonymous |
| Freshness | A NIP-98 event identifies the listener only while its `created_at` is within 60 seconds of the server's clock. A GET's event may be reused inside that minute; a POST's event is accepted once |
| Session carriers | The `X-Stream-Session` header, or `?d=<session>` for a bare `<audio>` element. On a GET only, the NIP-98 event can travel as `?auth=<base64 event>`; its `u` tag is then the requested URL without the `auth` parameter. An `<audio>` element keeps sending the `?auth=` it was given, so its Range requests turn anonymous 60 seconds after signing; replace the value before then, or fetch the bytes with a fresh header per request |
| Serve-then-debit | A member of Wavlake's monthly plan whose balance covers the price is served at once, and the same debit fires at 30 seconds heard; skipping earlier charges nothing. The 402 never advertises a membership |
| Spending cap | After US$10 of paid plays in a calendar month (UTC), the key streams free for the rest of it; a capped listener whose request is signed never sees a 402 |
| Owners | A key that bought the track, and the track's own signer, are served the full file on a signed GET with no 402 and no debit. The debit endpoint answers `owned` to a buyer and charges nothing. It does not recognise the signer: a signer that calls the debit for its own track is charged like anyone else, so a client never calls it for the listener's own track |
| The sample | `url` is `<audio-url>?preview=true`: the first `min(40, duration)` seconds, free, never recorded. When the duration is known, the track carries `preview_duration` with `min(40, duration)`; a track whose duration is unknown carries neither `duration` nor `preview_duration` |
| `alt` | A paid track's `alt` ends with `Full song: ` and a link to the track's page on Wavlake. The host in that link has changed before and may change again, so read it as a link and never match on it |
| Receipts | A paid play and a purchase each publish a signed kind `9444` [receipt](/protocol/receipts/) to `wss://relay.wavlake.com`, and so does each confirmed free, capped or honor play, with an amount of 0; the track's own signer playing it is one of those free plays. A buyer's play publishes none. No receipt is published when the artist has turned public receipts off. Publishing is best-effort: a paid play's receipt goes to the relay after the debit answers, so the relay may not hold it at once, and a failed publish is not retried by the request |
| Buying | An artist-set price per track or per release, bought at Wavlake's checkout on `https://wavlake.com` with credits, a card or Lightning. The `purchase` tag is the price before tax: a card purchase can add sales tax at checkout. A purchase is held by the buyer's pubkey and plays free wherever that key signs |
| Funding a balance | `GET https://stream.wavlake.com/api/v1/listener/balance` reads it and `POST https://stream.wavlake.com/api/v1/listener/topup/lightning` adds to it with a Lightning invoice, both NIP-98-signed and needing no account; both answer only under `/api/v1/`. Card top-ups and the monthly plan are bought on `https://wavlake.com` |
| `client` label | Stored with the play. Wavlake acts on it in no way |
| Zaps | Tips. Wavlake's own tip pays only the signer's profile Lightning address (`lud16`) and never follows `zap` split tags; a tip from another app may follow them. Wavlake takes no part of a tip, and a tip buys nothing |

### Status

| Piece | Status on Wavlake |
|---|---|
| `access_mode`, `price`, `preview_duration`, `purchase` and `alt` tags | live |
| `url` is the free sample on a paid track | live |
| `ledger_debit` | live |
| Serve-then-debit for members | live |
| Owners play free | live |
| The monthly spending cap | live |
| Buying a track or a release | live |
| Receipts for plays and purchases | live |
