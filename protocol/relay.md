# The Wavlake relay

What wss://relay.wavlake.com accepts from anyone, what only through Wavlake's API, what it signs itself, and its exact refusal messages.

Wavlake keeps its music, its channels and its play receipts on one public relay, `wss://relay.wavlake.com`, which is live. This page says what that relay accepts from anyone, what it accepts only through Wavlake's publishing API, what it signs with its own key, what it refuses and the exact words it refuses with. A rule marked "built but not switched on" is in the relay's code and off on this relay.

## Addresses

| Address | What it is | Status |
|---|---|---|
| `wss://relay.wavlake.com` | The relay. Read anything; write the events this page allows | live |
| `wss://search.wavlake.com` | A search address. It answers NIP-50 searches (a `REQ` whose filter has a `search` field) for profiles, channels, releases and songs, and accepts no events | live |
| `https://stream.wavlake.com/api/v1` | Wavlake's API. Music reaches the relay only through `POST https://stream.wavlake.com/api/v1/music/publish` | live |

The relay is a stock strfry relay with a write policy in front of it. Any NIP-01 client can read from it; nothing needs an account or an API key to read.

## The relay information document

Read it live rather than copying values from this page, since limits can change:

```sh
curl -H 'Accept: application/nostr+json' https://relay.wavlake.com
```

What the fields mean for a client:

| Field | Value today | What to do with it |
|---|---|---|
| `self` | `5627994f40275d3c603bd7517d7cbb2fc80e5418ee3edb204ee04ca50a3ff4c0` | The relay's own key. Trust the channel events kinds 39000 to 39005 only when signed by this key. Read it from the document, do not hard-code it |
| `pubkey` | the operator's contact key | Not the relay's signing key. Never use it to check a channel event |
| `supported_nips` | 1, 2, 4, 9, 11, 28, 29, 51, 70 | 29 is the channel profile below. 42 is absent: the relay has no `AUTH`. 98 (HTTP auth) is not the relay's and leaves the document at the next relay deploy; until then the live document still lists it |
| `nip29` | `{"subgroups": false}` | Channels have no parent or child groups |
| `limitation.restricted_writes` | `true` | Some writes are refused. This page lists which |
| `limitation.created_at_upper_limit` | 900 | Every event dated more than 15 minutes ahead of the relay's clock is refused. See [Clock window](#clock-window) |
| `limitation.created_at_lower_limit` | 900 | Only group events, and kind 11 and 1111 events with an `h`, are refused when dated more than 15 minutes in the past. See [Clock window](#clock-window) |
| `limitation.max_limit` | 100 | The most events one filter returns. Page with `until`, as in [Paging](#paging) |
| `limitation.max_subscriptions` | 20 | Open subscriptions per connection |
| `limitation.max_message_length` | 131072 | Bytes per message |
| `negentropy` | 1 | NIP-77 set reconciliation is on. 77 is not listed in `supported_nips`; this field is how the document says so |
| `posting_policy` | `https://dev.wavlake.com/guides/publishing-music/` | How to publish music. The refusal of a direct music write links the same page |
| `terms_of_service` | `https://wavlake.com/terms` | Wavlake's terms |

## Who signs what

| Signer | Kinds | Status |
|---|---|---|
| The person (any key) | Profiles, follows, reactions, lists, playlists, comments, channel follows, join and leave requests, deletions of their own events | live |
| The channel owner | The channel's create (9007) and edits (9002), membership and role actions (9000, 9001), hides (9005), its featured song (9010), its catalog set (30004), its updates (11) and shows (31922) | live |
| The artist, through Wavlake's API | Tracks (36787) and releases (34139 with `t=album`). The artist signs, and the API writes the signed event to the relay | live |
| The relay key (`self`) | Channel metadata, admins, members and roles (39000 to 39003), pins (39005), answers to join and leave requests (9000, 9001), the tagged actions in [What the relay signs](#what-the-relay-signs) (9000, 9001, 9005, 9008), and the deletion (5) of a deleted channel's metadata | live |
| Wavlake's receipt key | Receipts for plays, purchases and distributions (9444); see the [receipts page](/protocol/receipts/#kind-9444) | live |
| Wavlake's badge key | The verified check (8, 30009) and its removal (5); see the [social page](/protocol/social/#the-verified-check-nip-58) | live |
| The payee's address server | Tip receipts (9735), signed by the `nostrPubkey` the payee's own pay endpoint advertises. For an `@wavlake.com` address that server is Wavlake's; read the key from that address's pay endpoint | live |

Wavlake's own keys, in hex. Trust an event that one of these rows describes only when it is signed by that key:

| Key | Signs |
|---|---|
| `5627994f40275d3c603bd7517d7cbb2fc80e5418ee3edb204ee04ca50a3ff4c0` | The relay key, `self` in the relay information document: channel metadata (39000 to 39003), pins (39005) and the relay's own management events |
| `cb430f31576d3c6584e2b8684dbe6235e5f47c7679e0db296915d7b530e127e8` | The receipt key: receipts for plays, purchases and distributions (9444) |
| `51d3e6b66dd1a872c174cafcbac2536ceaf474832706a03762c4d953609aaf67` | The badge key: the verified check (8, 30009) and its removal (5) |

Tip receipts have no single Wavlake key: take each address's key from its pay endpoint.

The [kinds reference](/protocol/kinds/#4-every-kind) gives every kind with its status and signer.

## Accepted from anyone

Every event the rules below do not name is accepted from any key, unjudged, except short-lived events (kinds 20000 to 29999): the relay carries only wallet connect (NIP-47, kinds 23194 to 23197) and remote signing (NIP-46, kind 24133) among them and refuses the rest (see [Refused everywhere](#refused-everywhere)). Accepted unjudged are profiles (0), follow lists (3), reactions (7), deletions of anything but a track, a release or a channel (5; see below), music lists (30003), playlists (34139 without `["t", "album"]`), channel follows (10009), app data (30078), comments on a track or release (1111 with no `h`), relay lists (10002) and kinds Wavlake does not use. A retired or unknown kind is accepted like any other; that is not support, and Wavlake reads none of them. Accepted is not kept: events of a kind that is not on the [kinds page](/protocol/kinds/#4-every-kind), or that the kinds page marks retired, may be deleted once they are 30 days old.

A deletion (kind 5) takes effect only for events signed by the same key, as NIP-09 says. Deleting a track or release is a kind 5 sent through `POST https://stream.wavlake.com/api/v1/music/delete` (NIP-98, the same key), which writes it to the relay as signed. To take a release down on Wavlake, the kind 5 names the release and its tracks, and the app then calls `POST /api/v1/releases/unpublish`: until that call Wavlake still sells the release and serves its audio. The [Publishing music guide](/guides/publishing-music/) gives the steps.

```json example=vocabulary/deletion-release-and-tracks
{
  "kind": 5,
  "pubkey": "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798",
  "created_at": 1764547200,
  "tags": [
    ["e", "0000000000000000000000000000000000000000000000000000000000000001"],
    ["a", "34139:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:4b1e6f0a-2c3d-4e5f-8a9b-0c1d2e3f4a5b"],
    ["a", "36787:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:7d2a9c41-5e6f-4a1b-9c3d-2e4f6a8b0c1d"],
    ["a", "36787:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:a3f8e2d1-0b4c-4d5e-a6f7-8091a2b3c4d5"],
    ["a", "36787:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:c5d6e7f8-1a2b-4c3d-b4e5-f60718293a4b"],
    ["k", "34139"],
    ["k", "36787"]
  ],
  "content": ""
}
```

This example is an unsigned template: it has no `id` or `sig`. Name each addressable event by its `a` coordinate, so every version up to the deletion's `created_at` goes; date the deletion no earlier than the newest version it names.

## Accepted only through Wavlake's API

A track (36787) or a release (34139 carrying `["t", "album"]`), new or edited, is accepted only when Wavlake's API writes it. Any other sender gets an `OK` false with:

```text
restricted: music on this relay is published through Wavlake. Upload at wavlake.com, or publish with Wavlake's API: https://dev.wavlake.com/guides/publishing-music/
```

This applies to every app's music, not only Wavlake's. An app uploads the audio to Wavlake, has the artist sign the event, and sends it to `POST https://stream.wavlake.com/api/v1/music/publish`, which checks it and writes it here. The request and its answers are in the [Publishing music guide](/guides/publishing-music/). Playlists, channel events and comments are never judged by this rule. A deletion (kind `5`) that names a track, a release or a channel goes through `POST https://stream.wavlake.com/api/v1/music/delete`; a deletion of anything else, a playlist included, comes straight here.

The relay also checks the music the API writes. A track Wavlake hosts must carry an `audio` tag, a `url` tag, `["t", "music"]` and an `a` tag naming its release (`34139:...`), or it is refused with `invalid: kind 36787 requires ...` followed by what is missing. An `audio` or `url` value on a Wavlake host must be a plain `https://` address naming this track's own d-tag, and the track must be signed by the key that owns that audio on Wavlake. The tag rules for tracks and releases are in [Wavlake music events](/protocol/music/#kind-36787-track).

## Channels

A channel is a plain NIP-29 group on this relay, live. The tags and the order of events are in [Wavlake's NIP-29 profile](/protocol/channels/#create-edit-read). The rules the relay enforces, all live:

**Group events** (9000, 9001, 9002, 9005, 9007, 9008, 9010, 9021, 9022):

- Each carries exactly one `h`, naming the channel id.
- A 9007 creates a channel: the id is 32 lowercase hex characters, unused and never deleted. Its signer becomes the channel's `owner` and `publisher`. A 9007 signed by the relay key is refused. Wavlake's own apps pick a random id; the relay accepts any unused id from any key.
- A 9002 is accepted from the owner. It replaces the whole metadata: a field left out is cleared. It needs exactly one non-blank `name` of at most 200 bytes and exactly one `slug` of 1 to 40 lowercase letters, numbers, `-` and `_`, starting and ending with a letter or number. No value may exceed 1000 bytes. The relay checks only a slug's shape, never whether another channel uses it. Tags the relay does not carry into the 39000 are dropped, not refused.
- A `["closed"]` tag on the 9002 closes the channel to join requests, and the relay's 39000 then carries `["closed"]`. A 9002 without it opens the channel again.
- Membership, role and moderation actions (9000, 9001, 9005, 9008, 9010) are accepted from the owner only. The owner's 9000 may give a person the roles `owner`, `admin`, `moderator` and `member`. `publisher`, the right to publish into the channel (below), belongs to the owner alone: a 9000 granting it to anyone else is refused, unless the same 9000 offers `owner` too (a hand-over). The `admin` and `moderator` roles exist and carry no powers on this relay.
- A join request (9021) is the admission itself: the person is a member as soon as it is accepted, and the relay answers with a 9000 that is a receipt. A join is refused when the person is already a member, when the owner removed them, or when the channel is closed.
- An owner's 9001 naming someone else is a lasting block: that person's later join requests are refused until the owner's 9000 allows them back. A person's own 9001 or 9022 is leaving, never a block.
- The last owner cannot leave, be removed or give up ownership.
- A 9000 granting `owner` to someone else is held until that person signs a 9002 for the channel, dated after the grant. Nothing moves until then. Once it is accepted, the 39001 names the new owner as the channel's one owner.
- A 9008 deletes the channel for good: its id cannot be created again, and the relay deletes its own 39000 to 39003 for it.
- A 9005 is kept but not acted on: the relay cannot delete someone else's event. Clients hide the event it names.
- A 9010 that carries an `e` tag is refused: name the featured release or track by its `a` coordinate. An empty 9010 clears the featured song.

**Content in a channel.** A track, a release, a playlist or a podcast event that carries an `h`:

- carries exactly one, non-empty `h`, naming a channel that exists;
- is signed by the channel's owner, the one key with publish rights in it;
- for a track, carries the same `h` as its release, or none when its release has none. Publish the release first.

Content without an `h` is the signer's own and is not judged by these rules.

**Posts and comments in a channel.** A kind 11 post with an `h` is accepted only from the channel's owner. A kind 1111 comment with an `h` is accepted from the owner or a member, so join (9021) before commenting. Without an `h`, both are ordinary events and are accepted.

**Live streams in a channel.** A kind 30311 with an `h` is accepted only from the channel's owner or from Wavlake's live service key, which signs the streams Wavlake runs. Wavlake runs live streams only for hosts it invites, and its apps show them; anyone signed in can chat on one.

**Retiring: kind 30445.** The earlier channel definition, kind 30445, is retiring. The relay still accepts one: at an unused id it creates the channel, with its signer as owner, and from the owner of an existing channel it replaces the whole metadata. Do not publish it: create with 9007 and edit with 9002.

## What the relay signs

The relay signs, with its `self` key:

- the 39000 (metadata), 39001 (admins and their roles), 39002 (members) and 39003 (roles) of every channel, after each change;
- a 9000 answering each accepted join request and a 9001 answering each accepted leave request. These are receipts and change nothing;
- a 9000 or 9001 carrying a `["recovery", ...]` tag, and a 9005 or 9008 carrying a `["takedown", ...]` tag. These are real actions, not receipts: apply them as the [channels page](/protocol/channels/#when-the-relay-key-acts) says;
- a 39005 (pins) for a channel that has set a featured song: a copy of the newest accepted 9010, in the order written;
- a kind 5 deleting a deleted channel's 39000 to 39003 and its 39005.

It never signs a 39004. The 39005 is a copy: the newest accepted 9010 is the source. It never creates a channel. Wavlake may remove a channel or a member for abuse.

Find a channel by its id, from the relay's key:

```json filter=relay-channel-metadata
{ "kinds": [39000], "authors": ["<relay-self-pubkey>"], "#d": ["<channel-id>"] }
```

## Refused everywhere

| Event | Message |
|---|---|
| Kind 9009 (invite codes) | `restricted: not supported by this relay profile` |
| Kind 9 (group chat) carrying an `h` | `restricted: not supported by this relay profile` |
| Kinds 39000 to 39005 not signed by the relay key | `restricted: relay-generated kinds are only accepted from the relay key` |
| An event carrying the NIP-70 `["-"]` tag | `blocked: event marked as protected` (the relay has no `AUTH`) |
| A short-lived event (kinds 20000 to 29999) other than wallet connect (23194 to 23197) or remote signing (24133) | `blocked: this relay does not carry short-lived events of this kind` |

```json example=vocabulary/refused-create-invite
{
  "kind": 9009,
  "pubkey": "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798",
  "created_at": 1764547200,
  "tags": [
    ["h", "9f2c41ab7d0e4c6180b35ea9c7d21f08"],
    ["code", "neon-skyline-guests"]
  ],
  "content": ""
}
```

An invite is refused on its kind alone. Likewise [a 39000 signed by an artist](/protocol/examples/vocabulary/refused-group-metadata-from-artist.json) is refused, whatever it says: only the relay key writes channel metadata. Both examples are unsigned templates.

## Clock window

Every event, of any kind, dated more than 900 seconds ahead of the relay's clock is refused with `invalid: created_at too late`. That is the `created_at_upper_limit` in the relay information document.

Group events (9000 to 9022, and the retiring 30445) and kind 11 and 1111 events that carry an `h` are also refused when dated more than 900 seconds in the past, with `invalid: created_at is too far from the relay clock for a group event`. Other events may be older, and are refused as `invalid: created_at too early` only when they are very old. The relay information document cannot say per kind which window applies. Sign group events with the current time.

## Refusal messages

Every refusal is an `OK` false whose message starts with a NIP-01 prefix: `restricted:` (not allowed; do not resend), `invalid:` (fix the event), `duplicate:` (already done), `blocked:` (refused for this key or event), `rate-limited:` (wait, then retry) and `error:` (the relay could not decide; retry). The messages are quoted exactly; `<n>` stands for a number the relay fills in.

### Any event

The relay software refuses these whatever the kind:

| Message | When | Status |
|---|---|---|
| `invalid: created_at too late` | Dated more than 900 seconds ahead of the relay's clock | live |
| `invalid: created_at too early` | Dated before the relay's oldest accepted time | live |
| `invalid: event too large: <n>` | The event is over the relay's size limit | live |
| `invalid: tag val too large: <n>` | One tag value is over the relay's size limit | live |
| `invalid: bad event id`, `invalid: bad signature` | The id or signature does not verify | live |
| `blocked: event marked as protected` | The event carries `["-"]`; the relay has no `AUTH` | live |
| `blocked: reposts can't embed protected events` | A kind 6 or 16 whose `content` holds a protected event | live |

### Music and listings

| Message | When | Status |
|---|---|---|
| `restricted: music on this relay is published through Wavlake. Upload at wavlake.com, or publish with Wavlake's API: https://dev.wavlake.com/guides/publishing-music/` | A track or release not written by Wavlake's API | live |
| `restricted: product listings on this relay are published through Wavlake. List a product at wavlake.com, or with Wavlake's API: https://dev.wavlake.com/guides/publishing-music/` | A kind 30402 listing not written by Wavlake's API | live |
| `invalid: kind 36787 requires an audio tag, a url tag, a ["t","music"] tag and a parent release a-tag (see https://dev.wavlake.com/guides/publishing-music/)` | A Wavlake-hosted track missing tags. Only the missing ones are named, in this order | live |
| `invalid: this track's audio must be a plain https:// address` | An `audio` or `url` value that is not a plain address | live |
| `restricted: this track's audio belongs to another track` | Wavlake audio that names another d-tag | live |
| `restricted: this track's audio belongs to another artist` | Wavlake audio that another key owns | live |
| `restricted: no track holds this audio` | Wavlake audio that no track on Wavlake owns | live |
| `restricted: this track's audio is not from this Wavlake environment` | Audio on a Wavlake host other than the production API's | live |
| `error: could not check who owns this track's audio; try again` | The owner check could not be made; retry | live |

### Content in a channel

| Message | When | Status |
|---|---|---|
| `restricted: content must name exactly one channel (h tag)` | Two or more `h` tags | live |
| `restricted: h tag must name a channel id` | An empty `h` | live |
| `restricted: unknown channel` | The `h` names no channel | live |
| `restricted: not the publisher for this channel` | Content with an `h` signed by anyone but the channel's owner | live |
| `restricted: track must carry the same channel (h) as its release` | A track and its release disagree about their channel | live |
| `restricted: only the owner can post here` | A kind 11 with an `h` from anyone but the owner | live |
| `restricted: join this channel to comment` | A kind 1111 with an `h` from a non-member | live |
| `restricted: only the channel's owner or the live service may stream here` | A kind 30311 with an `h` from any other key | live |

### Group events

| Message | When | Status |
|---|---|---|
| `invalid: group events must carry an h tag` | No `h` | live |
| `invalid: group events must carry exactly one h tag` | Two or more `h` | live |
| `invalid: channel id must be 32 lowercase hex characters` | A 9007 or 30445 naming a malformed id | live |
| `duplicate: channel already exists` | A create at an id in use | live |
| `restricted: this channel was deleted` | A create at a deleted id | live |
| `restricted: the relay does not originate this action untagged` | A create signed by the relay key | live |
| `restricted: unknown channel` | Any other group event naming no channel | live |
| `restricted: only an owner can assign roles` | A 9000 from someone else | live |
| `restricted: a channel has one publisher, its owner` | A 9000 granting `publisher` to anyone but the owner, unless it also offers `owner` (a hand-over) | live |
| `restricted: only an owner can remove users` | A 9001 naming someone else, from someone else | live |
| `restricted: only an owner can edit channel metadata` | A 9002 from someone else | live |
| `restricted: only an owner can delete a channel` | A 9008 from someone else | live |
| `restricted: only an owner can moderate this channel` | A 9005 or 9010 from someone else | live |
| `restricted: pins name releases or tracks` | A 9010 with an `e` tag | live |
| `invalid: a channel needs a name` | A 9002 with no name, or a blank one | live |
| `invalid: exactly one name tag is allowed` | Two names | live |
| `invalid: a channel needs a slug` | No slug | live |
| `invalid: exactly one slug tag is allowed` | Two slugs | live |
| `invalid: malformed slug "<slug>" (1–40 lowercase letters, numbers, - and _, starting and ending with a letter or number)` | A slug of the wrong shape | live |
| `invalid: name is <n> bytes, over the 200-byte limit` | A long name | live |
| `invalid: <tag> is <n> bytes, over the 1000-byte limit` | A long value | live |
| `invalid: put-user needs a p tag`, `invalid: put-user p tag must be a 64-char hex pubkey`, `invalid: remove-user needs a p tag`, `invalid: remove-user p tag must be a 64-char hex pubkey` | A 9000 or 9001 without a valid `p` | live |
| `invalid: unknown role "<role>" (supported: owner, admin, moderator, publisher, member)` | A 9000 naming a role outside `owner`, `admin`, `moderator`, `publisher`, `member` | live |
| `duplicate: already a member` | A join from a member | live |
| `duplicate: not a member` | A leave, or a removal, of someone who is not a member | live |
| `restricted: you were removed from this channel` | A join from someone the owner removed | live |
| `restricted: this channel is not accepting join requests` | A join to a closed channel | live |
| `restricted: the last owner cannot leave`, `restricted: the last owner cannot be removed`, `restricted: the last owner cannot give up ownership` | The channel would have no owner | live |
| `invalid: a new offer for this channel must be dated after the one it replaces, try again` | A second ownership grant dated no later than the first | live |
| `invalid: this must be dated after the person was removed, try again` | A 9000 dated no later than the last removal of the person it names | from the next relay deploy |
| `invalid: this acceptance is dated before the channel was offered, try again` | The new owner's 9002 dated no later than the grant | live |
| `invalid: created_at is too far from the relay clock for a group event` | See [Clock window](#clock-window) | live |
| `restricted: only an owner can publish this channel's definition` | A kind 30445 from someone else (retiring) | live |
| `invalid: a channel definition must carry a d tag`, `invalid: a channel definition must carry exactly one d tag` | A kind 30445 with no `d`, or two (retiring) | live |
| `invalid: a new owner's channel definition must be newer than the previous owner's (created_at after <n>)` | A new owner's kind 30445 dated no later than the previous owner's (retiring) | live |

### Busy or starting

| Message | When | Status |
|---|---|---|
| `rate-limited: too many channel events at this moment, try again` | Too many group events share one second | live |
| `rate-limited: slow down, too many channel actions from this account` | One key's group events over its allowance | live |
| `error: relay is rebuilding channel state, please retry` | The relay is starting | live |
| `error: relay is loading this channel, please retry` | The relay could not load the channel in time | live |
| `invalid: malformed event` | The relay could not read the event | live |

### Moderation

Wavlake may refuse keys and events for abuse. Such a refusal starts `blocked:` or `rate-limited:`, as above.

## Paging

The relay returns at most `limitation.max_limit` events for one filter, newest first, and does not mark a page it cut short. Every page on this site that reads more than one page uses this one rule:

1. Send the filter with a `limit` no higher than `max_limit`.
2. Send it again with `until` set to the oldest `created_at` you have received. `until` includes that second, so events that share the boundary second are not skipped.
3. Drop every event whose `id` you already have.
4. Stop when a page brings no event you have not seen. Do not stop on a page that is merely shorter than `limit`.

For addressable and replaceable kinds, then keep the newest event per address.

## Limits

Operating values, outside any contract, that may change:

- 20 requests a second from one IP address, with a burst of 100. Opening a websocket counts as one request.
- 200 open connections from one IP address.
- 1000 open connections from every browser on one outside website together, counted by the `Origin` its pages send. Native apps and servers that send no `Origin` are not counted against it.
- 6000 open connections from all clients together.
- Over a limit the relay answers HTTP `429` with `Retry-After: 5`.
- Group events are counted by their `created_at` second, not by when they arrive: at most 30 accepted events of one kind dated the same second, relay-wide, and 30 for one channel dated the same second (15 for joins and leaves, 15 for everything else). A refused event can be signed again with a new `created_at`.
- One key may send 20 joins and leaves a minute, and 60 other group events a minute.

Events of a kind that is not on the [kinds page](/protocol/kinds/#4-every-kind), or that it marks retired, may be deleted once they are 30 days old.

## Mistakes clients make

- **Checking channel events against `pubkey`.** The relay's key is `self` in the information document. `pubkey` is a contact key.
- **Sending music to the relay.** It is refused; publish through the API.
- **A partial 9002.** It clears every field it leaves out. Send the whole metadata every time.
- **Treating a join as pending.** A 9021 the relay accepts is already a membership.
- **Bad timestamps.** Any event more than 15 minutes in the future is refused, and so is a group event more than 15 minutes in the past.
- **Pins by event id.** A 9010 names `a` coordinates.
- **Waiting for a 39004, or a 39005 on a channel with no featured song.** The relay never publishes a 39004, and publishes a 39005 only once the channel has a featured song.
- **Publishing a 30445.** It is retiring. Create with 9007 and edit with 9002.
- **Protected events.** An event with `["-"]` is refused, since the relay has no `AUTH`.
- **Trusting a 39000 from another key.** Only the relay key's 39000 describes a channel.
