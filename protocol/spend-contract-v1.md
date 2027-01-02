# Spend contract v1

The HTTP calls a client makes to play a paid Wavlake track with the listener's own key: the 402, the signed debit, the full file, the free sample and the play confirm.

This page is version 1 of Wavlake's spend contract, the HTTP calls a client makes to play a paid Wavlake track with the listener's own key: the 402 answer, the signed debit, the full file, the free sample and the play confirm. It is live. The same flow written for any host is the [paid media](/protocol/paid-media/) proposal.

## 1. Overview

Paid Wavlake tracks cost a fixed **1 credit ($0.01 USD)** per stream. Credits are a
server-side, USD-denominated balance attached to the listener's Nostr public key; any client
that can produce a [NIP-98](https://github.com/nostr-protocol/nips/blob/master/98.md) HTTP-auth
event for the listener's key can spend that balance. There is no bearer token, no mint, and no
client-held proof state.

The flow is deliberately boring:

```text
1. GET the track's audio URL              → 402 + machine-readable payment terms
2. POST the endpoint the 402 names        → NIP-98-signed ledger debit → 200 + receipt
3. GET the track's audio URL again        → 200, full audio bytes
   with X-Stream-Session: <the session id it debited>
```

**Where the calls go.** A track's `audio` tag names its file, today
`https://stream.wavlake.com/v1/audio/<d-tag>`; the 402 names the debit as a path on that same
origin. The three audio routes answer under both `/v1/` and `/api/v1/`, so the calls are also
`GET /api/v1/audio/{dtag}`, `POST /api/v1/audio/{dtag}/pay` and `POST /api/v1/audio/{dtag}/confirm`.
The listener's balance and top-up routes (§4) answer only under `/api/v1/`. Use one form
consistently, because a NIP-98 signature names the exact URL requested. `{dtag}` is the track's `d`
tag value, percent-encoded as one path segment.

Two listener classes see different charge timing:

- **Pay-as-you-go**: *hit play, you paid.* The client debits 1 credit via `/pay`
  **before** requesting bytes (debit-then-serve). Skipping mid-track does not refund the
  debit. A free **explicit preview** is available instead (§6); clients should offer it only to
  non-subscribers.
- **Subscribers** (an active Wavlake monthly plan): the full track serves immediately with a
  **skip grace**. Skipping before 30 seconds of listened media time charges nothing; at 30 s of
  non-skip playback the client fires the same `/pay` debit, idempotent on the stream-session
  UUID the server issued at GET time.

Everything downstream of the debit (royalty split, platform fee, receipts) is identical for
both classes and out of scope for this contract.

A listener who **bought** the track is outside both classes: they are served the full file with
no charge and their play is recorded through `/confirm` (§5, "Owners"). This is one more serve
branch and one more `/pay` answer, not a new flow, so it does not bump the contract version (§2:
additive).

## 2. Versioning

- Every 402 payment body carries `"contract_version": 1` (integer). Every `/pay` request
  SHOULD echo the version it is speaking; a request without `contract_version` is treated
  as v1 while v1 is the only published version.
- **Additive** changes (new optional fields, new entries in `accepted_methods`) do not bump
  the version. Clients MUST ignore unknown fields and unknown methods.
- **Breaking** changes ship as a new integer version advertised in the same envelope; the
  server announces deprecation out-of-band. The server rejects a `contract_version` it no longer
  supports with `errorCode: UNSUPPORTED_CONTRACT_VERSION`.

## 3. The 402 challenge

A `GET /api/v1/audio/{dtag}` on a paywalled track that no branch of §5 entitles to the file returns
**402** with the standard Wavlake payment envelope, whose `payment` block is the v1 contract body:

```json
{
  "success": false,
  "error": "Payment required to access this content",
  "errorCode": "PAYMENT_REQUIRED",
  "payment": {
    "contract_version": 1,
    "reason": "paywall",
    "price_credits": 1,
    "currency": "usd",
    "accepted_methods": [
      {
        "method": "ledger_debit",
        "endpoint": "/v1/audio/{dtag}/pay",
        "auth": "nip98"
      }
    ]
  },
  "timestamp": "2026-09-01T10:30:00Z"
}
```

Field semantics:

| Field | Type | Meaning |
|---|---|---|
| `contract_version` | int | This document's version. v1 = `1`. |
| `reason` | string | `"paywall"` on this surface (the envelope is shared with other payment-required branches). |
| `price_credits` | int | Cost in credits. 1 credit = 1 US cent. Always `1` for music streams in v1. |
| `currency` | string | `"usd"`, lower case. The track's `price` tag writes the same currency in upper case, USD; compare case-insensitively. |
| `accepted_methods` | array | **Extensible.** Each entry names a `method`, its `endpoint`, and its `auth` scheme. Clients pick the first entry they support. |

- `endpoint` is a path on the audio origin (Wavlake sends `/v1/audio/{dtag}/pay`), or an absolute
  `http(s)` URL on that same origin. Refuse an absolute endpoint on any other origin rather than
  sign a payment for it. `{dtag}` is a literal
  placeholder: replace it with the track's d-tag, percent-encoded, before you sign or send the
  request.
- Today the one method is `ledger_debit`. No Wavlake 402 lists any other method, and a client
  must still ignore entries it does not know (§2).
- **Not every 402 is a price.** A track whose release is not out yet answers the GET (and `/pay`)
  with 402 `ARTIST_DEPOSIT_REQUIRED` and `"payment": {"reason": "artist_deposit"}`, with no price
  and no methods. Do not pay, and do not retry.

**Capped listeners never see a 402.** A listener past the $10 monthly spending cap, whose GET is
signed (§5, "Who is identified on a GET"), is served free by the GET path; the debit endpoint
independently enforces the cap as a race guard (§4, `CAP_REACHED`).

Other answers to the GET:

| Status | errorCode | Meaning / client action |
|---|---|---|
| 403 | `ACCOUNT_SUSPENDED` | Wavlake has put the signing key's account on hold. Every request from it is refused until the hold is lifted, so a signature that names it is never served as if signed out. Stop, and tell the person to contact support. |
| 404 | `CONTENT_NOT_FOUND` | Unknown d-tag, a track that is not out (its artist took it down or has not published it; served only to its signer and to accounts that already bought it), a track whose audio file is gone, or a paywalled track whose audio is not finished processing. The answer does not say which. `/pay` answers 404 `NOT_FOUND` for an unknown track, one that is not out, one whose audio is not finished, and audio Wavlake deleted because its release was never published, before anything is charged. A finished file later missing from storage is found only by the GET: `/pay` debits, and the GET then answers this 404. |
| 416 | `RANGE_NOT_SATISFIABLE` | The range starts at or past the end of the file, is malformed, or names more than one range. An end past the last byte is not refused: it is read as the last byte, on the full file and the preview (§6) alike. |
| 429 | `RATE_LIMITED` | Too many requests from this address in a minute. The limit is shared by the file, `/pay` and `/confirm`, and every Range request counts. No `Retry-After` is sent; back off for a minute. With `Retry-After`, it is the listener's key that is refused, after too many failed requests: stop until the time it gives has passed. Every audio answer carries `X-Correlation-ID`, the reference to quote in a report. |
| 500 | `STORAGE_ERROR` | Storage could not be read. Nothing useful was served; retry. (A file that is gone is the `404` above.) |
| 500 | `INTERNAL_ERROR` | The track could not be looked up. Retry. |
| 503 | `SERVICE_UNAVAILABLE` | The server could not check a paid session. Nothing is served; retry. |
| 503 | `PROCESSING_FAILED` | `?preview=true` on a track whose sample is not ready yet, or whose length Wavlake does not yet know; retry later. |

**Ranges on the full file.** One byte range, in any of its three forms: `bytes=<start>-<end>`,
`bytes=<start>-` (to the end) or the suffix `bytes=-<n>` (the last `n` bytes; a suffix longer than
the file is the whole file). An end beyond the file is read as its last byte. A multi-range header,
a malformed range or one starting at or beyond the end answers `416` with
`Content-Range: bytes */<length>`. The preview (§6) reads ranges the same way, against its own
length.

## 4. The debit — `POST /api/v1/audio/{dtag}/pay`

Authentication: **NIP-98** (`Authorization: Nostr <base64-event>`), kind 27235, signed by the
listener's key. The signing key IS the account — no registration call is required to spend a
balance that key holds. The auth event:

- names the exact URL requested in its `u` tag and POST in its `method` tag;
- carries a `payload` tag, the hex SHA-256 of the exact request body, which NIP-98 leaves optional
  and this endpoint requires;
- has a `created_at` within 60 seconds of the server's clock;
- is used once. A second request with the same auth event is refused with 401
  `NOSTR_EVENT_REPLAYED`, so sign each retry afresh (with the same `stream_session_id`).

What `/pay` answers when the auth event is wrong. A signature is optional on the audio routes, so
the server reads a bad event as no event, and `/pay`, which needs one, answers `AUTH_REQUIRED`. It
never answers the payload or clock codes that the listener routes use (`PAYLOAD_HASH_REQUIRED`,
`PAYLOAD_HASH_INVALID`, `PAYLOAD_HASH_MISMATCH`, `NOSTR_CLOCK_SKEW`):

| The auth event | `/pay` answers |
|---|---|
| Missing, not base64, not kind 27235, or its signature does not verify | 401 `AUTH_REQUIRED` |
| Its `u` or `method` tag does not match the request | 401 `AUTH_REQUIRED` |
| No `payload` tag, a malformed one, or one that does not match the body | 401 `AUTH_REQUIRED` |
| Its `created_at` is more than 60 seconds from the server's clock | 401 `AUTH_REQUIRED` |
| Already used for a write | 401 `NOSTR_EVENT_REPLAYED` |
| Its key sent more than 60 signed writes this minute | 429 `RATE_LIMITED`, with `Retry-After: 60` |
| The replay check could not be reached | 503 `SERVICE_UNAVAILABLE`, with `Retry-After: 5` |

On a 401 `AUTH_REQUIRED`, check the device clock, the exact URL and the body hash, then sign a
fresh event and retry with the same `stream_session_id`. The listener routes below (the balance
and the top-up) require a signature and answer each problem with its own code, as the
[developer guide](/protocol/guide/#9-responses-and-errors) lists.

Request body:

```json
{
  "contract_version": 1,
  "stream_session_id": "8b7f2c9e-4a1d-4e0b-9c3a-2f6d8e5b1a07",
  "client": "com.example.player/2.1"
}
```

| Field | Req | Meaning |
|---|---|---|
| `contract_version` | SHOULD | Version the client speaks (§2). |
| `stream_session_id` | MUST | A client-generated UUID for pay-as-you-go plays (any UUID is accepted; v4 is recommended); for subscriber skip-grace debits, the session UUID the serve response issued (`X-Stream-Session`, §5). **Idempotency key**: replaying the same `(pubkey, dtag, stream_session_id)` never double-debits — the replay returns 200 with the original receipt (or, when the creator has turned receipts off, the same unsigned `settlement`). |
| `client` | MAY | A reserved label for the client. Free-form string, at most 64 bytes in UTF-8 (non-ASCII characters reach the limit sooner), `name/version` convention. The server accepts it, stores it with the play, and acts on it in no way. |

Success — **200**:

```json
{
  "success": true,
  "data": {
    "receipt": { "kind": 9444, "...": "..." },
    "balance_credits": 42
  }
}
```

`receipt` is the signed Kind-9444 [settlement receipt](/protocol/receipts/),
the public, verifiable record of the split. It is normally the event Wavlake sends to the relay, and
a replay of the same play normally returns the same event with the same `id`. Two cases give a
replay a different signed event for the same play, with the same `leg` tag: the first answer had no
fee and net and a later one has them, or the listener registered an account in between and the later
one names them. Only the first is sent to the relay, so a reader deduplicates by `id` and then by
`leg` ([settlement receipts](/protocol/receipts/#kind-9444)).
Wavlake sends the receipt to the relay after it answers, on a best-effort basis, so the relay may not
hold it at once. `balance_credits` is the listener's remaining balance after the debit. `receipt`
may be `null`; a client MUST NOT require one.

**Receipts turned off.** When the track's creator has turned public receipts off, Wavlake
signs no receipt for the play: the relay gets none and `receipt` is `null`, on the debit and on
every replay. The answer carries `settlement` instead, the payer's own **unsigned** record of the
play:

```json
{
  "success": true,
  "data": {
    "receipt": null,
    "balance_credits": 42,
    "settlement": {
      "a": "36787:<artist-pubkey>:<d-tag>",
      "amount": 1,
      "unit": "cent",
      "settled_at": 1794991331,
      "fee_millicents": 100,
      "net_millicents": 900
    }
  }
}
```

| Field | Meaning |
|---|---|
| `a` | The track's coordinate; the d-tag is verbatim and may contain `:`. Split it on the first two colons only. |
| `amount`, `unit` | What the play cost; `unit` is `"cent"` (1 credit = 1 US cent). |
| `settled_at` | When the play was paid for, Unix seconds. |
| `fee_millicents`, `net_millicents` | The platform fee and the creator's net in millicents (1/1000 cent). Both absent while the split is not recorded yet. |

`settlement` is absent whenever `receipt` can be present. It attests nothing to anyone else:
it is not signed and it is not a receipt. This is an additive field (§2), so the contract stays
v1; a client that ignores it sees the `null` receipt it already handles.

**The `owned` answer.** When the signing key owns the track (§5 "Owners"), `/pay`
debits nothing and answers 200 with `"stream_type": "owned"` and a null receipt:

```json
{
  "success": true,
  "data": { "receipt": null, "balance_credits": 42, "stream_type": "owned" }
}
```

Nothing was charged and no paid stream was recorded. Re-request the audio (it serves with
`X-Stream-Type: owned`) and record the play through `/confirm` as in §5. `stream_type` is absent
on an ordinary debit; a client that does not know it would treat the answer as a debit and serve,
which plays correctly and only mislabels the play.

**The `ownership` object.** A listener's paid plays count toward the price of the music, and once
they reach it the music is the listener's. The `/pay` answer on which that happens carries:

```json
{
  "success": true,
  "data": {
    "receipt": { "kind": 9444, "...": "..." },
    "balance_credits": 42,
    "ownership": { "item": "36787:<artist-pubkey>:<d-tag>", "became_yours": true }
  }
}
```

| Field | Meaning |
|---|---|
| `item` | What became the listener's: the track's coordinate, or its release's (`34139:<artist-pubkey>:<d-tag>`) when the whole release did. The d-tag is verbatim and may contain `:`. |
| `became_yours` | `true`. |

It usually comes with an ordinary debit, that play being the last one paid. It can also come with the
`owned` answer above, when earlier plays had already reached the price: nothing was charged. From the
next play the key is an owner (§5). `ownership` is absent on every other play, and on a host that does
not offer this. It is an additive field (§2): a client that ignores it learns the same from the next
GET, which serves `owned`.

Other answers (standard envelope, `errorCode` values). Apart from the 500, none of them took a debit
on this request:

| Status | errorCode | Meaning / client action |
|---|---|---|
| 200 | | Also the answer to a replay of a session already debited for this track: no second charge. `receipt` may be `null`. |
| 402 | `INSUFFICIENT_BALANCE` | Balance below `price_credits`. Body repeats the v1 `payment` block plus `balance_credits`; client routes to top-up, or plays the §6 sample. |
| 402 | `ACCOUNT_PAUSED`, `ACCOUNT_FROZEN` | The account may not pay for plays, whatever its balance. Nothing debited. Show `error` as it is and play the §6 sample; adding credits does not help. Body repeats the v1 `payment` block. |
| 402 | `CAP_REACHED` | Listener crossed the $10 monthly cap between GET and debit. **Not a failure**: re-issue the GET, signed with NIP-98 — the serve path grants free-tier access to an identified listener only. |
| 402 | `ARTIST_DEPOSIT_REQUIRED` | The track's release is not out yet — the same answer the GET gives. Do not retry. |
| 400 | `INVALID_REQUEST` | Malformed body, missing or non-UUID `stream_session_id`, a `client` over 64 bytes, or a `stream_session_id` already used for another track. For the last, mint a fresh UUID: it is a new play. |
| 400 | `UNSUPPORTED_CONTRACT_VERSION` | §2. |
| 401 | `AUTH_REQUIRED` | Missing or invalid NIP-98 event, including one with no `payload` tag or one whose `created_at` is more than 60 seconds from the server's clock (the table above). |
| 401 | `NOSTR_EVENT_REPLAYED` | This NIP-98 event was already used. Sign a new one and retry with the same `stream_session_id`. |
| 403 | `ACCOUNT_SUSPENDED` | Wavlake has put the signing key's account on hold. Every request from it is refused until the hold is lifted, so a signature that names it is never served as if signed out. Stop, and tell the person to contact support. |
| 404 | `NOT_FOUND` | Unknown d-tag, track is not paywalled (free/honor tracks have nothing to debit — clients should not call `/pay` for them), not out (taken down, or never published), its audio is not finished processing, or its audio was deleted because its release was never published. A play already paid for is still answered 200 while a track's audio is not finished. |
| 409 | `CONFLICT` | This `stream_session_id` was already debited for a different amount. Treat it as a failed play. |
| 429 | `RATE_LIMITED` | Too many signed writes from this key, or requests from this address. Back off for a minute, then retry with the same `stream_session_id`. A `Retry-After` header is sent on the per-key limit (60 seconds), and a browser can read it; the per-address limit sends none. A much longer `Retry-After` (up to a day) means the key drew too many failed requests: stop until it has passed. |
| 500 | `INTERNAL_ERROR` | The debit may have been taken but the play was not registered. **Retry with the same `stream_session_id`**: the retry completes the play and never charges again. |
| 503 | `SERVICE_UNAVAILABLE` | Ledger or security check unavailable. **Fail-closed**: no debit occurred, no bytes will serve; retry with backoff and the same `stream_session_id`. |


### The listener's balance

`GET /api/v1/listener/balance`, NIP-98-signed by the listener's key, reads the balance the debit
spends. `POST /api/v1/listener/topup/lightning`, signed the same way (with a `payload` tag, as on
`/pay`), adds credits with a Lightning invoice. Both read the listener from the signature alone and
take no pubkey parameter. Both need no account: any key that signs can use them. They answer only
under `/api/v1/`. Card top-ups and the monthly plan are bought on https://wavlake.com.

The balance answers 200 for any key, with zeros for a key that has never been funded:

```json
{
  "success": true,
  "data": {
    "balance_credits": 42,
    "subscription_credits": 0,
    "payg_credits": 42,
    "currency": "usd"
  },
  "timestamp": "2026-09-01T10:30:00Z"
}
```

`balance_credits` is the total the debit can spend; the other two are its parts and are not spent
separately. The top-up body is `{"amount_credits": <credits>}`, a whole number of dollars in
credits from 100 ($1) to 10000 ($100); anything else is 400 `INVALID_REQUEST`. The answer is the
invoice to pay:

```jsonc
{
  "success": true,
  "data": {
    "topup_id": "<topup-id>",
    "charge_id": "<provider-charge-id>",
    "invoice": "lnbc...",                 // BOLT11
    "amount_sats": 11000,                 // illustrative: converted from the credits at the rate when issued
    "amount_credits": 1000,
    "expires_at": "2026-09-01T10:40:00Z"
  },
  "timestamp": "2026-09-01T10:30:00Z"
}
```

`amount_credits` is fixed when the invoice is issued; `amount_sats` is what the wallet is asked for.
The invoice is payable for about ten minutes, until `expires_at`; read that field rather than assume the length. The call adds nothing by itself: the
credits arrive when the invoice is paid, so poll the balance to see them. A key may ask for ten
top-ups a minute; above that the answer is 429 `RATE_LIMITED`.

## 5. Serve semantics after payment

**Pay-as-you-go (debit-then-serve).** After a 200 from `/pay`, the client retries
`GET /api/v1/audio/{dtag}` with NIP-98 auth and header `X-Stream-Session: <the-uuid-it-debited>`.
The server matches the paid grant `(pubkey, dtag, session)` and serves the **full file**
(206-range capable) with `X-Stream-Type: paid`. The grant belongs to one key and one session. It
lasts about the track's length plus ten minutes, at least fifteen minutes (an operating value that
may change), and every request inside it, each Range request a seek, re-buffer or reconnect makes
included, is served from it **only when it is signed afresh** (see "Who is identified on a GET"
below). A request that carries the session but no fresh signature is anonymous and gets the 402.
Playing the track again is a new play with a new UUID. Picking a play back up where it stopped
(after the page loads again, before the track could have ended) is the same play: present the
same session, and the grant serves it with no second debit.

**Subscribers (skip-grace).** A NIP-98-authenticated GET from a listener with an active
subscription, whose balance covers the price, serves the full file immediately — no 402, no
upfront debit. The response carries `X-Stream-Type: subscriber_grace` and
`X-Stream-Session: <uuid>` (the client's own, when it sent one, else one the server issued). The
client MUST fire `POST /api/v1/audio/{dtag}/pay` with that UUID when **30 seconds of listened media
time** elapse without a skip. Skip before 30 s → no call, no charge. The debit is idempotent on the
UUID (§4) — retries, reconnects, and duplicate timers are safe. One UUID is one play of one track:
presenting the same UUID for a *second* track is rejected `400` with no debit rather than silently
charging twice. A client that will not run the 30-second timer must not play a `subscriber_grace`
response. This part of the contract may change before it is final: a client must also handle the
ordinary 402 flow for a subscriber.

**The 30 s point is seconds HEARD.** It is media time the listener actually played, not the
playhead position and not wall-clock time. A pause adds nothing, and a seek adds nothing, so
seeking to 29 s and playing 1 s is 1 s heard. A track shorter than 30 s counts only on completion,
and only if it was played through. Seeking to the end and letting it finish does not count. The
same rule sets when every `/confirm` below fires.

Grace is given only while the subscriber's balance covers the price, and it is decided on each
request. When the 30 s debit answers 402 `INSUFFICIENT_BALANCE`, expect the pay-as-you-go 402 flow
(§3) on later requests until the balance covers the price again.

**Owners.** A GET from an identified listener whose key owns the track, by buying it or by paid
plays that reached its price (§4 `ownership`), serves the full file immediately — no 402, no debit, no grace — with `X-Stream-Type: owned` and
`X-Stream-Session: <the presented UUID, else a server-issued one>`. It is checked after the
monthly-cap grant and before subscriber grace, so an owner who subscribes is never charged at the
30 s mark. An anonymous GET never reaches it, and a refunded purchase falls through to the ordinary
flow (§3). The play is recorded at **30 seconds heard** by `POST /api/v1/audio/{dtag}/confirm` with
`streamType: "owned"` and the session, **signed with NIP-98** — the server accepts `owned` only from
a key that owns the track. An owner's play is a real play with no money in it: no debit, no
royalty, no receipt.

**The track's own signer** is served its own track free on a signed GET, with
`X-Stream-Type: free_access`, and confirms like a free play, but the confirm must be signed with
NIP-98 by that key (below). A client never calls `/pay` for the listener's own track: `/pay` does
not recognise the signer and debits it like anyone else.

**Who is identified on a GET.** A listener is identified by NIP-98 only: the
`Authorization: Nostr` header, or the same event, base64-encoded, as the `?auth=` query value for an
`<audio>` element. A `?auth=` event names GET in its `method` tag and, in its `u` tag, the URL
requested without the `auth` parameter; any other query parameters stay in it, URL-encoded and
sorted by name. Every identity branch above (the paid grant, the monthly cap, owners, subscriber
grace, the signer's free play) reads that identity and nothing else.

The identity is read from **each request**, and an event counts only while its `created_at` is
within 60 seconds of the server's clock. A GET's event may be reused inside that minute (only a
POST's event is single-use). After it, the same request is anonymous. An `<audio>` element keeps
sending the `?auth=` it was given, so its Range requests (every seek and re-buffer) turn anonymous
60 seconds after signing and get the 402: replace the `?auth=` value before then, or fetch the
bytes yourself with a fresh `Authorization` header on each request.

An `<audio>` element that cannot send `X-Stream-Session` sends `?d=<session>` instead. The paid
grant, subscriber grace and owners read `?d=`.

**Free / free-tier / honor** branches are untouched by this contract. They serve in full, with
`X-Stream-Type` set to `free_access`, `free_tier` (a capped listener's paid track) or
`honor_unpaid`, and an `X-Stream-Session`: the one the request sent in the header, else a new one.
These branches do not read `?d=`. A browser `<audio>` element cannot read response headers at all,
so such a client mints its own UUID for the play and confirms with that; `/confirm` accepts any
UUID not already used. The play is recorded at 30 s heard by `POST /api/v1/audio/{dtag}/confirm`
with a JSON body
`{"stream_session_id": "<the X-Stream-Session value>", "streamType": "<the X-Stream-Type value>"}`.
`/confirm` accepts `free_access`, `free_tier`, `honor_paid`, `honor_unpaid` and `owned`, and
rejects every paid stream type with 400: a paid play is recorded by `/pay`. A replay of a recorded
session answers 200 and writes nothing.

NIP-98 is optional on `/confirm` for a free or honor track. It is **required** for three types on
a paywalled track: `owned`, `free_tier` (the server must see the capped listener) and the signer's
own `free_access`. An unsigned confirm of the last two is refused with 400 `INVALID_REQUEST`
("Paid tracks must be confirmed via the payment endpoint"). The confirm is a POST with a body, so
its NIP-98 event carries a `payload` tag, as on `/pay`
([a confirm's auth event](/protocol/examples/guide/http-auth-confirm.json)); an event
without one is ignored and the confirm is treated as anonymous. Each signed confirm is accepted
once.

All of these headers are readable from a script in a browser (a `fetch`, not an `<audio>`
element): the API sends `Access-Control-Expose-Headers` for `X-Stream-Session`, `X-Stream-Type`,
`X-Preview-End-Byte`, `Content-Range` and `Accept-Ranges`, accepts `Authorization`, `Range` and
`X-Stream-Session` from any origin, and uses no cookies. It also exposes `X-Correlation-ID` and `Retry-After`.

## 6. Explicit preview (PAYG surface)

`GET /api/v1/audio/{dtag}?preview=true` (NIP-98 optional) serves the track's preview range —
up to the first 40 seconds (`min(40s, track length)`) — free, for any listener. No debit, no
recorded play, no session required. The value must be exactly `true`; any other value is ignored and
the request is an ordinary GET. A paid track's `url` tag is this address. On a free or honor track
the parameter is ignored and the full file serves.

The preview supports single byte-range requests for seeking (`Accept-Ranges: bytes`, `206`).
All range offsets and the `Content-Range` total refer to the preview, never the full paid file.
An end beyond the preview clamps to its boundary; an unsatisfiable range returns `416`.
`X-Preview-End-Byte` remains the total preview length even on a partial response. The preview
carries no `X-Stream-Type`: there is nothing to confirm.

UI rules (client-surface; the endpoint itself does not discriminate):

- **Automatic sample when the listener cannot pay.** When the paid path is refused — `/pay` answers
  `INSUFFICIENT_BALANCE`, or the listener is signed out — a client may play the preview instead of
  blocking, label it as a sample, stop at its end without auto-advancing, and then offer the ways to
  pay. It must never call `/pay` or `/confirm` for the preview, and must not sample a track whose
  length is ≤ 40 s (the preview would be the whole track). A listener who *can* pay is unaffected:
  debit-then-serve or skip-grace (§5).
- **Explicit preview action.** Shown to **non-subscribers only** — subscribers already get the full
  track with skip grace, so a preview button is noise for them.


## 10. Conformance checklist (for client authors)

- Treat any 402 with `payment.contract_version > 1` (only) as unsupported; surface a
  "client update required" state rather than guessing.
- Offer to pay only a 402 whose `payment.reason` is `paywall`.
- Generate a fresh UUID (v4 recommended) per pay-as-you-go play; reuse the server's
  `X-Stream-Session` for subscriber debits. Never reuse a session UUID across tracks or plays, and always retry a debit
  with the same UUID.
- Sign each request afresh, every Range request included: an event older than 60 seconds
  identifies no one. Put a `payload` tag on `/pay`, `/confirm` and the top-up.
- Ignore unknown fields and unknown `accepted_methods` entries.
- On `CAP_REACHED`, re-GET, signed, instead of surfacing an error.
- On `X-Stream-Type: owned` (or `/pay`'s `"stream_type": "owned"`), play with no payment
  prompt and no preview, then confirm `owned` at 30 s heard, signed.
- On `X-Stream-Type: subscriber_grace`, debit at 30 s heard, or do not play the response.
- Identify the listener on a GET with NIP-98 (the header, or `?auth=` for an `<audio>`
  element).
- On 503 or 500 from `/pay`, back off and retry with the same `stream_session_id`; never assume a
  debit happened without a 200, and never mint a new UUID to retry.
- Never call `/pay` for a track the listener signed: it is served free and `/pay` would charge it.
- Never require a receipt.
- Send a stable `client` label if you like. Wavlake stores it and changes nothing because of it.
