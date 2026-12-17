# Settlement receipts

Kind 9444 is a host-signed public receipt for a play, a purchase or a distribution: who signs it, every tag, how to query it, and what it does not prove.

This page is a proposed NIP for kind `9444` settlement receipts, and the record of how Wavlake writes them. Wavlake's receipts are live: Wavlake signs one for each play, purchase and distribution listed below and publishes it to its relay. The periodic signed summary at the end is proposed.

Kind `9444` is a placeholder number. It is not registered in the NIP kind registry, and any key can publish events of this kind, on Wavlake's relay too, so a reader always filters by the signing key and verifies the signature.

## Quick start

This section is a non-normative summary for Wavlake's relay. The draft's normative text starts at [When a receipt is published](#when-a-receipt-is-published).

| What | Value |
|------|-------|
| Kind | `9444`, a regular event (not replaceable, no `d` tag), `content` empty |
| Signed by | Wavlake's receipt service key, `cb430f31576d3c6584e2b8684dbe6235e5f47c7679e0db296915d7b530e127e8` (hex). Never the artist, never the listener |
| Where | `wss://relay.wavlake.com`, the only relay Wavlake publishes receipts to |
| Queryable tags | `a` (the track), `p` (the artist), `P` (the listener whose play or purchase it is, when named, on free plays too), `k` (the kind in `a`) |
| Filtered client-side | `stream_type`, `amount`, `fee`, `net`, `leg` |

Every receipt for one track:

```json filter=receipts-for-a-track
{
  "kinds": [9444],
  "authors": ["cb430f31576d3c6584e2b8684dbe6235e5f47c7679e0db296915d7b530e127e8"],
  "#a": ["36787:<artist-pubkey>:<track-d-tag>"],
  "limit": 100
}
```

Every receipt naming an artist as the recipient:

```json filter=receipts-for-an-artist
{
  "kinds": [9444],
  "authors": ["cb430f31576d3c6584e2b8684dbe6235e5f47c7679e0db296915d7b530e127e8"],
  "#p": ["<artist-pubkey>"],
  "limit": 100
}
```

Every receipt naming one listener (their paid and free plays, and their purchases):

```json filter=receipts-by-a-listener
{
  "kinds": [9444],
  "authors": ["cb430f31576d3c6584e2b8684dbe6235e5f47c7679e0db296915d7b530e127e8"],
  "#P": ["<listener-pubkey>"],
  "limit": 100
}
```

The newest receipts on the relay:

```json filter=receipts-latest
{
  "kinds": [9444],
  "authors": ["cb430f31576d3c6584e2b8684dbe6235e5f47c7679e0db296915d7b530e127e8"],
  "limit": 20
}
```

Wavlake's relay returns at most `limitation.max_limit` events for one filter (100 today; read it from the relay's NIP-11 document). To read more, page backwards with `until`, as [the relay page](/protocol/relay/#paging) says.

Take the service key from this page. Never learn it from a receipt found on a relay, because any key can publish kind `9444`.

A paid play of a track, as Wavlake writes it, in Wavlake's tag order:

```json example=receipts/receipt-paid-play
{
  "kind": 9444,
  "pubkey": "e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd13",
  "created_at": 1764547200,
  "tags": [
    ["a", "36787:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:3f6c1a2e-8b4d-4e7a-9c15-2d0b7e9f4a61", "wss://relay.wavlake.com"],
    ["p", "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798"],
    ["amount", "1", "cent"],
    ["k", "36787"],
    ["stream_type", "paid"],
    ["alt", "Wavlake receipt: a listener paid credits to play this track"],
    ["fee", "100", "millicent"],
    ["net", "900", "millicent"],
    ["P", "f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9"],
    ["leg", "285f882459fd41ec270ea9fc6426778a"]
  ],
  "content": ""
}
```

The examples on this page are unsigned templates. They have no `id` and no `sig`, so nothing in them verifies, and their keys are placeholder keys that belong to no one: the `pubkey` stands in for Wavlake's service key, which a real receipt carries instead. The track d-tag is a UUID, the form Wavlake gives every track it hosts.

### Mistakes clients make

- **Trusting any kind 9444.** Any key can publish this kind, and Wavlake's relay accepts it from anyone with no check of its own. Put Wavlake's service key in `authors`, and verify the signature, before counting anything.
- **Accepting a receipt whose `p` or `k` disagrees with `a`.** On every play and purchase Wavlake writes `p` equal to the pubkey inside `a`, and `k` equal to the kind inside `a`. Reject a receipt where they differ.
- **Reading `created_at` as the moment money moved.** Only a paid play is dated at its settlement second. Other receipts are dated when Wavlake signed them, which can be later ([Wavlake notes](#wavlake-notes)).
- **Reading a missing receipt as a missing payment.** Publishing is best-effort, and an artist can switch receipts off. Totals built from receipts are lower bounds: say "publicly attested", never "everything that was paid".
- **Reading `net` as the artist's own share.** When a track's earnings are split, `net` covers every recipient of the split, and the receipt still names only the track's signer in `p`.
- **Counting purchases and distributions as plays.** `purchase`, `generous_sweep` and `pool_distribution` are not plays.
- **Mixing units.** `amount` is in cents; `fee` and `net` are in thousandths of a cent. On a current Wavlake receipt, a 1-cent play is `fee` 100 plus `net` 900.
- **Splitting `a` on every colon.** The d-tag is everything after the second colon ([Coordinates](#coordinates)).
- **Parsing `alt` or `leg`.** Both are opaque. `alt` is wording for people and changes.
- **Expecting a refund to remove a receipt.** It never does. A sum of `purchase` receipts is gross sales, not what an artist kept.
- **Counting one play twice.** The copy a payer gets back from the pay request and the relay copy are the same event. Deduplicate by `id`, then by `leg` ([Kind 9444](#kind-9444)).
- **Publishing a listener's history.** A `#P` query lists one listener's plays, free and paid, and their purchases. Ask that listener before you show it to anyone else ([Privacy](#privacy)).
- **Building supporter lists from distributions.** Wavlake's `generous_sweep` and `pool_distribution` receipts name no listener, so they say nothing about who supported an artist.

## Overview

This NIP defines kind `9444`: a public attestation, signed by a **host**, that a play, a purchase or a distribution settled through a rail NIP-57 cannot describe, such as prepaid credits or a monthly plan, where no payer-signed zap request exists.

NIP-57 (kind `9735`) attests to a payment by carrying the payment itself: a `bolt11` invoice and its zap request. A host that settles playback through prepaid credits or a plan has neither. There is no per-play invoice and no payer-signed zap request; the money has already moved through a rail that receipt cannot describe. A settlement receipt fills that gap. It says *that* a settlement happened and *how it broke down*: the item, the recipient, the gross amount, the settlement class and, when the host computed one, the exact fee split. Any client can then build what a payment path normally hides behind a private API: creator earnings views, per-item royalty checks, a listener's own spend history, supporter lists.

A receipt is an **attestation, not a payment and not a ledger** ([Semantics](#semantics)). It moves no money, and its absence does not mean money failed to move.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be read as in RFC 2119.

## When a receipt is published

A host emits one receipt after each of these settlements:

- **A paid play**, after the listener's balance is debited for a priced item, whether before the file is served or at the host's play threshold ([Paid media](/protocol/paid-media/)).
- **A free, free-tier or honor play**, after the client confirms a listen crossed the host's minimum (a genuine listen, not a skip). Free-tier covers a listener past a spending cap who now streams free; honor covers pay-what-you-want items.
- **A purchase**, one receipt per track bought, whether alone or as part of a release.
- **A plan distribution**, when a plan's unspent credits are paid out to the creators a listener played, or a pool of unclaimed credits is distributed: one receipt per distribution leg, and a run pays a creator one leg per track of theirs that earned a share.

No receipt is published for a play of an item the listener owns (the purchase has its own receipt), for a sample, or for a tip (a tip is a zap, and its record is the `9735`).

No receipt is published for a refund or a chargeback, and a published receipt is never changed or withdrawn because of one. A receipt says a settlement happened, so a sum of `purchase` receipts is gross sales, not what a creator kept, and a supporter list built from them still includes a buyer who was refunded.

Publishing is best-effort. A failure to reach a relay MUST NOT block media delivery or reverse the settlement.

## Kind 9444

A kind `9444` event is a **regular** event: immutable, not replaceable, no `d` tag. Its `content` is the empty string; everything lives in tags. Its `pubkey` is the host's dedicated **service key** ([Publisher verification](#publisher-verification)), never the creator's and never the payer's. Its `created_at` SHOULD be the time of the settlement; a host that signs later, for example when it completes a settlement on a retry, MAY use the time it signed. Readers SHOULD read `created_at` as no earlier than the settlement, not as its exact time.

**One receipt per settlement.** A host SHOULD sign one event per settlement, and every copy it hands out (the relay copy, a copy returned in a pay response, a copy returned on a replay) SHOULD be byte-identical, so all share one id. When a host signs more than one event for one settlement, every one of them MUST carry the same `leg` and the same `a`, and the host SHOULD send only one of them to relays. Readers MUST treat two receipts with one `id` as one, and SHOULD treat two receipts from one service key that carry the same `leg` and the same `a` as one settlement. A host SHOULD NOT hand a payer a signed receipt the recipient has suppressed ([Semantics](#semantics)); an unsigned summary serves the payer's own record.

A receipt names one recipient: the item's owner. When a host splits a settlement among several recipients, the receipt still names the owner, and its `amount`, `fee` and `net` cover the whole settlement; readers MUST NOT read `net` as the owner's own share. This draft defines no per-recipient receipt; a later revision may add one with its own shape.

A paid play is the example in [Quick start](#quick-start). A free play of a track by a listener the host does not name (zero amount, no `P`, no split):

```json example=receipts/receipt-free-play
{
  "kind": 9444,
  "pubkey": "e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd13",
  "created_at": 1764547200,
  "tags": [
    ["a", "36787:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:3f6c1a2e-8b4d-4e7a-9c15-2d0b7e9f4a61", "wss://relay.wavlake.com"],
    ["p", "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798"],
    ["amount", "0", "cent"],
    ["k", "36787"],
    ["stream_type", "free_access"],
    ["alt", "Wavlake receipt: a free play (this track has no price)"],
    ["leg", "763faeb4fb2a3d214541e17f83baf46b"]
  ],
  "content": ""
}
```

One leg of a creator's share of a pool distribution (names the account and the leg, no item):

```json example=receipts/receipt-pool-distribution
{
  "kind": 9444,
  "pubkey": "e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd13",
  "created_at": 1764547200,
  "tags": [
    ["p", "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798"],
    ["amount", "250", "cent"],
    ["stream_type", "pool_distribution"],
    ["alt", "Wavlake receipt: a quarterly shared-pool payout to this artist — not a play"],
    ["fee", "25000", "millicent"],
    ["net", "225000", "millicent"],
    ["leg", "1042"]
  ],
  "content": ""
}
```

Two more: [one track of a purchase](/protocol/examples/receipts/receipt-purchase.json) and [one leg of a plan's unspent credits](/protocol/examples/receipts/receipt-generous-sweep.json).

| Tag | Required | Values | Meaning |
|-----|----------|--------|---------|
| `a` | conditional | `<kind>:<creator-pubkey>:<d-tag>`, then an optional relay hint | The settled item. Required on plays and purchases. MUST be absent on a distribution |
| `p` | yes | 64-character lowercase hex pubkey | The recipient (the creator). Lowercase `p` is the recipient, as in NIP-57 |
| `amount` | yes | `["amount", "<integer>", "<unit>"]` | The gross settled amount in the smallest unit ([Units](#units)) |
| `k` | conditional | The kind in `a`, as a decimal string | Required with `a`. MUST be absent on a distribution |
| `stream_type` | yes | One class from [Settlement classes](#settlement-classes) | What kind of settlement this was |
| `alt` | yes | Free text | NIP-31 description for clients that do not know this kind. Its wording may change; do not parse it |
| `fee`, `net` | no, both or neither | `["fee", "<integer>", "millicent"]`, `["net", "<integer>", "millicent"]` | The exact fee split, in thousandths of the smallest unit ([Fee and net](#fee-and-net)) |
| `P` | no | 64-character lowercase hex pubkey | The listener whose play or purchase it is, including a free play where nothing was paid. Uppercase `P` is the sender, as in NIP-57 ([Privacy](#privacy)) |
| `leg` | conditional | Opaque string | Makes one settlement's receipt unique. MUST be present on `generous_sweep` and `pool_distribution` (one per distribution leg). SHOULD be present on every other receipt, so that two settlements otherwise identical within one second (one payer, one item, two devices) are two distinct events. It names no item; do not parse it |

All pubkeys, in `pubkey`, `p`, `P` and inside `a`, are 64-character lowercase hex. On a receipt that carries `a`, `p` MUST equal the pubkey inside `a` and `k` MUST equal the kind inside `a`; readers SHOULD reject a receipt where either differs. Publishers SHOULD include a relay hint on `a`; readers MUST tolerate its absence. Readers MUST ignore tags they do not know. Tag order carries no meaning.

### Coordinates

The `a` value is a NIP-01 coordinate. The d-tag is everything after the **second** colon and MAY contain colons (`36787:<pubkey>:my:track:v2` has the d-tag `my:track:v2`). Parsers MUST split on the first two colons only.

A play and a purchase both name the **track**. Distributions settle an account's share, not an item: they carry `p`, `stream_type`, `amount` and `leg`, and MUST NOT carry `a` or `k`. A run divides each creator's share among their tracks by plays and pays each track as its own leg, so one run can publish several receipts to one creator; sum them for the creator's share of the run.

### Units

| Unit | Meaning |
|------|---------|
| `cent` | US cents, 1 `cent` = $0.01, for credit- and USD-denominated settlements. The bare word stays USD; a new unit MUST name its currency (`eur_cent`) |
| `sat` | Satoshis |

A host MAY define further unit strings for other currencies, in the smallest unit of each. Readers MUST NOT add amounts across units.

### Settlement classes

| `stream_type` | Meaning | `amount` |
|------|-------------|--------|
| `paid` | The listener's balance was debited for the play | `> 0` |
| `free_tier` | The listener passed the host's spending cap; the play was served free | `0` |
| `free_access` | The item has no paywall, or the listener is its own author | `0` |
| `honor_unpaid` | A pay-what-you-want item, played without payment | `0` |
| `honor_paid` | A pay-what-you-want item; see below | `0` |
| `purchase` | One track of a buy-to-own purchase. Names the track and MAY name the buyer. Not a play | `> 0` |
| `generous_sweep` | One leg (one per track) of a creator's share of one listener's unspent plan credits. Names the account and the `leg`, no item. Not a play | `> 0` |
| `pool_distribution` | One leg (one per track) of a creator's share of one pool distribution. Names the account and the `leg`, no item. Not a play | `> 0` |

A host MAY define further classes; readers MUST ignore receipts whose class they do not know when counting.

**`honor_paid` and `honor_unpaid`** both carry `amount` `0`: a listener who supports a pay-what-you-want item does so with a tip, which these receipts do not record. Readers MUST NOT read either class as evidence about whether money changed hands.

Counting plays: `paid`, `free_tier`, `free_access`, `honor_unpaid` and `honor_paid` are plays. `purchase` and the distributions are not.

The zero-amount classes are **client-reported**: the host signs what a client confirmed, often with no listener key behind it. Hosts SHOULD rate-limit confirmations, and readers SHOULD present play counts built from them as attested, not verified.

### Fee and net

Settlements the host ran through its fee engine (paid plays, purchases, distributions) MAY carry the exact split of the gross `amount` in **thousandths of the smallest unit** (`millicent` for `cent`, `msat` for `sat`; the examples use `millicent`):

```text
["fee", "<n>", "millicent"]
["net", "<n>", "millicent"]
```

- **Both or neither.** A reader MUST NOT accept one without the other.
- **Reconciliation.** `fee + net` MUST equal `amount × 1000`. A receipt whose split does not reconcile is malformed and MUST be rejected as a breakdown source.
- **A real zero.** A present `fee` of `0` with `net` equal to `amount × 1000` means "processed, fee genuinely zero", which is distinct from an omitted split.

The split is omitted when there is none: zero-amount classes, and settlements whose fee processing had not completed when the receipt was signed. When it is absent, readers MUST treat only the gross `amount` as known and MUST NOT infer a fee.

## Semantics

Receipts are **best-effort public attestations**, not an authoritative ledger.

- **Publishing is best-effort.** A settlement that succeeds on the money path but whose receipt never reaches a relay is still a completed settlement. The absence of a receipt proves nothing.
- **Recipients can suppress their receipts.** A creator can switch public earnings off; a host reads that from the creator's group metadata (`["show_earnings", "false"]` on the NIP-29 group, as in [Wavlake's channel profile](/protocol/channels/)) or its own settings, and withholds the relay copy.
- **Readers MUST NOT treat the absence of a receipt as the absence of a payment.** Totals built from receipts are lower bounds. Present them as "publicly attested", never as "everything that was paid".

## Privacy

- `P` is **optional**. On plays, free or paid, and on purchases it is present only when the listener signed the request **and** the key belongs to an account at the host. A key with no account at the host can pay and play with no `P`, even if the host has seen it before. Anonymous plays carry no `P`.
- On a `generous_sweep`, `P` MAY name the listener whose unspent credits funded the distribution, and only when that listener opted into public attribution. A `pool_distribution` never carries `P`.
- A payer's history is queryable by `#P`. Clients that surface listener identity, for example in a supporter list, SHOULD obtain that listener's consent first.
- A receipt carries no position, device, IP or session data.
- Hosts SHOULD give a listener a way to withhold `P` on their plays and purchases.

## Publisher verification

Every receipt from a host is signed by **one dedicated service key**. It is not the creator's key and not the payer's: a creator receiving money does not sign the receipt attesting it.

Readers MUST verify a receipt's `pubkey` against the host's **published service key** before trusting any total built from it. Without that check, any key could publish kind `9444` events naming an arbitrary recipient and inflate a creator's apparent earnings or a listener's apparent spend. Hosts SHOULD publish the key through a stable channel (a `.well-known` document, their developer documentation) so clients can pin it. A client can also learn it from a receipt the host returns over TLS in a pay response. A host that replaces its service key SHOULD keep listing the old key, marked as no longer signing, so that receipts it signed stay verifiable.

## Querying

Only single-letter tags are indexable in NIP-01 filters, so `a`, `p`, `P` and `k` are queryable; `stream_type`, `amount`, `fee` and `net` are filtered client-side.

```jsonc
// A listener's plays and purchases
{ "kinds": [9444], "authors": ["<service-pubkey>"], "#P": ["<listener-pubkey>"] }

// Every receipt for one track
{ "kinds": [9444], "authors": ["<service-pubkey>"], "#a": ["36787:<creator-pubkey>:<track-d-tag>"] }

// Every receipt naming a creator as recipient
{ "kinds": [9444], "authors": ["<service-pubkey>"], "#p": ["<creator-pubkey>"] }

// A creator's receipts in a window
{ "kinds": [9444], "authors": ["<service-pubkey>"], "#p": ["<creator-pubkey>"], "since": 1706313600, "until": 1706400000 }
```

Always filter by the service key in `authors`. Page backwards with `until`, overlapping the boundary second so receipts sharing a timestamp are not skipped, and deduplicate by `id`; on Wavlake's relay follow [its paging rule](/protocol/relay/#paging). A supporter list is built by querying `#a` for an item, grouping by `P` and summing `amount` per payer, under the consent note above. Wavlake's ready-to-send filters are in [Quick start](#quick-start).

## Completeness: the periodic signed summary

> **Proposed.** Wavlake has not built it. It is described here so that the schema's known gap is stated next to the schema.

Receipts are best-effort, so a missing receipt is invisible: nobody outside the host can tell "no play happened" from "a play happened and its receipt was never published". The proposal: the same service key periodically publishes a signed roll-up, one event per creator and period, carrying the creator (`p`), the period, and per settlement class the count and gross amount, plus total fee and net. A reader sums the receipts it can see for that creator and period and compares. A shortfall stops being invisible and becomes a number. The summary claims that the totals are what the host's records say; it does not claim every receipt was published. It would be a new kind, since a summary is not a settlement; a corrected summary replaces the earlier one; a creator who switched public earnings off gets none; it never names a listener.

## Rationale

- **Why not `9735`.** A zap receipt is structurally a Lightning receipt: it requires a `bolt11` and is produced for a payer-signed `9734`. A credit debit has none of that, so under NIP-57 the settlement could not be attested at all. The `p`/`P` convention is reused so zap-aware clients can read the identities without new logic.
- **Coexistence.** Where a real invoice and its zap request exist, the record is a `9735`. A client building an earnings view reads both, each authoritative for its rail.

---

## Wavlake notes

*Non-normative. What Wavlake fills in, and what is Wavlake policy rather than protocol.*

**Status.** Live: Wavlake's code signs every class in the table above, from its receipt service key `cb430f31576d3c6584e2b8684dbe6235e5f47c7679e0db296915d7b530e127e8`, and publishes it to `wss://relay.wavlake.com` only, with that relay in the `a` tag's hint. Not every class has appeared on the relay: a class can be rare (honor items, capped listeners) or wait on a distribution Wavlake has not run, so a client should handle every class in the table whether or not it has seen a real one. The periodic signed summary is proposed. Kind `9444` is a placeholder number, not registered.

**The service key.** This page is where Wavlake publishes its receipt key, `cb430f31576d3c6584e2b8684dbe6235e5f47c7679e0db296915d7b530e127e8`, and Wavlake signs every receipt with that one key. Trust a kind `9444` as Wavlake's only when this key signed it. A receipt returned by a pay request carries the same key. Wavlake has not defined how a change of this key would be announced.

**When Wavlake publishes each class.**

- `paid`: when `POST /api/v1/audio/{dtag}/pay` debits the listener's credits. A member of Wavlake's monthly plan is served first and debited at 30 seconds heard; that debit is an ordinary `paid` receipt, and nothing on it says the listener is a member. The receipt's `created_at` is the second the debit was recorded. The receipt is sent to the relay after the answer, so a relay problem never delays the pay request.
- `free_access`, `free_tier`, `honor_paid`, `honor_unpaid`: when `POST /api/v1/audio/{dtag}/confirm` records a play, which a client sends after 30 seconds heard, or at the end of a shorter track played through. `free_access` covers a free track and an artist playing their own priced track. `free_tier` covers a listener past Wavlake's monthly cap, which is $10 of paid plays. The honor classes appear only on pay-what-you-want items. These receipts never carry `fee` or `net`. They are dated when the confirm is recorded. Wavlake sends the receipt to the relay before it answers the confirm, so an unreachable relay can delay that answer by a few seconds; it never stops the audio.
- `purchase`: when a purchase settles, however it was paid. A release bought whole gives one receipt per track: the price is divided equally, any leftover cents go to the first tracks in order, and the receipts' amounts add up to what the buyer paid. Purchase receipts always carry `fee` and `net`. A purchase receipt's `amount` is what the buyer paid for that track, without any sales tax added at a card checkout. When the artist lets fans pay more than the price, that can be more than the price in the `purchase` tag. They are dated when Wavlake signs them, which is later than the payment when a purchase is completed on a retry.
- `generous_sweep`, `pool_distribution`: when Wavlake runs a distribution of a member's unspent credits or of the shared pool, one receipt per artist per track that earned a share. They carry `fee` and `net` when the share was processed. They are dated when Wavlake signs them, not at the end of the period they pay out, and they name no listener.

**What never produces a receipt on Wavlake.** A play of a track the listener bought; the free `?preview=true` sample; a play that stops before 30 seconds; a play in Wavlake's embedded player; a play from an RSS feed in an outside app; a tip (its record is the zap receipt, kind `9735`); a refund or a chargeback. Wavlake writes no `sat` amounts: every receipt is in `cent`.

**`fee` and `net`.** Wavlake's fee is 10 % of every paid play, distribution (`generous_sweep`, `pool_distribution`) and fixed-price purchase, so on a current receipt a 1-cent play is exactly `fee` 100 and `net` 900. On a purchase where the buyer chose to pay more than the price, the fee on the whole sale is 10 % of what the buyer paid, at most $5 and never below 10 % of the price, shared across the sale's receipts, so a receipt's `fee` can be less than 10 % of its `amount`. Check that `fee` plus `net` equals `amount × 1000` rather than assuming 10 %. An artist's cash-out to a bank or a wallet is not a settlement here and publishes no receipt. A paid play's receipt carries the split when Wavlake's fee processing finished before the receipt was signed, which is the normal case; a receipt without it is still a real paid play. When an artist splits a track's earnings, the receipt names the track's signer in `p` and `net` covers every recipient. Wavlake publishes no per-recipient receipt.

**`p` and `P`.** `p` is the key that signed the track, and on plays and purchases it is always the pubkey inside `a`. `P` names a listener only when the request was signed with a key that has a Wavlake account; a key with no Wavlake account pays and plays with no `P`, even one that holds credits. That holds for free, free-tier and honor plays as well as paid ones, so `P` on a Wavlake receipt does not mean the listener paid. Distribution receipts (`generous_sweep`, `pool_distribution`) name no listener: this NIP allows a member to opt into being named on a `generous_sweep`, and Wavlake does not offer that choice. A listener withholds `P` with **anonymous listening**, a setting on their key: while it is on, their plays and purchases carry no `P`, so the receipt is the one a key with no account gets, and their plays and purchases stop counting toward an artist's top fans (a tip signed with their key still counts). The choice is recorded with each play and each order, so a repeated pay request, a card payment that completes later and a retried purchase all return the receipt the play or purchase first had, whichever way the setting has moved since. Receipts published before the listener turned it on keep their `P`. A `#P` query therefore lists the plays a registered listener confirmed or paid for, and their purchases, except those made while anonymous listening was on. Wavlake's app offers the setting in the listener's settings.

**Switching receipts off.** An artist switches receipts off with `["show_earnings", "false"]` on their channel's relay-signed `39000` ([Wavlake's channel profile](/protocol/channels/)). Only the exact string `false` counts. Wavlake's own app does not offer this setting; any app that edits the channel can set it. It applies to a track when the track's signer owns that channel; a track in no channel always gets receipts. Distribution receipts are withheld when any channel the artist owns says `false`. Wavlake keeps the answer for up to 30 minutes, so a change can take that long to apply. Wavlake reads the setting from its relay, and when that read fails a receipt can be published for an artist who switched receipts off, or withheld for one who did not. A receipt's presence or absence is never proof of an artist's setting.

**The receipt in the pay response.** A successful `POST /api/v1/audio/{dtag}/pay` returns the signed receipt in `data.receipt`: the same event the relay is sent, with the same `id`. Repeating the request for the same play returns that event again. Two cases can return a different event for the same play, with the same `leg`: the first answer had no `fee` and `net` and a later one has them, or the listener registered an account in between and the later one carries `P`. Only the first is sent to the relay. `data.receipt` is `null` when the listener bought the track, when Wavlake is not publishing receipts, and when the artist switched receipts off; in the last case `data.settlement` carries an unsigned summary of the play for the payer's own record ([spend contract v1](/protocol/spend-contract-v1/)).

**Best-effort.** Wavlake retries a failed publish briefly. A receipt that still fails is missing from the relay and may never appear there.

**Older receipts.** A few of Wavlake's earliest receipts name a track by kind `30440`, a retired track kind, in both `a` and `k`, and carry no `leg`. Some of the paid ones carry `fee` `0` with `net` equal to `amount × 1000`: read the split as written, and do not apply the 10 % rule above to a receipt in this older shape. Receipts published since name kind `36787`, and every one carries a `leg`. A play's or purchase's `leg` is 32 hexadecimal characters; a distribution's is a decimal number.
