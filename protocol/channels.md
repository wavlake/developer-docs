# Channels as NIP-29 groups

How a Wavlake channel works as a plain NIP-29 group: who signs each event, where to read it, its extra metadata, its catalog and its posts, comments, likes and follows.

A Wavlake channel is a plain NIP-29 group on the relay `wss://relay.wavlake.com`; this page says what Wavlake adds to NIP-29 and what it restricts, so a client can read and write channels from it alone. Everything on this page is live unless a line says otherwise.

## The kinds

| Kind | What it is | Signed by | Status |
|---|---|---|---|
| `9007` | Create a channel. Carries only the `h` id. | the channel owner | live |
| `9002` | The channel's whole description. Every edit is a new `9002` with every field. | the channel owner | live |
| `39000` | The channel's description as the relay keeps it: the owner's fields plus `catalog`, `supported_kinds` and, while closed, `closed`. | the relay | live |
| `39001` | Who holds a role. The `p` with role `owner` is the owner. | the relay | live |
| `39002` | Who is in the channel. | the relay | live |
| `39003` | The roles this relay knows. | the relay | live |
| `9021`, `9022` | A listener joins or leaves. | the listener | live |
| `9000` | Put a person in a role. The relay's own `9000` answers a join (see [when the relay key acts](#when-the-relay-key-acts)). | the channel owner, or the relay | live |
| `9001` | Remove a person (a block). The relay's own `9001` answers a leave (see [when the relay key acts](#when-the-relay-key-acts)). | the channel owner, the person themselves, or the relay | live |
| `9005` | Hide an event in the channel. | the channel owner, or the relay (a takedown) | live |
| `9008` | Delete the channel, for good. Wavlake's apps do not offer it. | the channel owner, or the relay (a takedown) | live |
| `9010` | The channel's featured song. | the channel owner | live |
| `30004` | The channel's catalog: the releases it lists, in order. | the channel owner | live |
| `11` | A post by the channel. | the channel owner | live |
| `1111` | A comment on a post. | anyone in the channel | live |
| `7` | A like on a post or a comment. | anyone | live |
| `10009` | The channels a person follows. | the person | live |
| `30445` | The old owner-signed channel definition (see [Kind 30445 is retiring](#kind-30445-is-retiring)). | the channel owner | retiring |

This relay never signs NIP-29's `39004` (participants). It signs a `39005` (pins) only for a channel that has set a featured song (see [Featured song and hiding](#featured-song-and-hiding)). It refuses `9009` invites and kind `9` group chat in a channel.

Music events (`36787` tracks, `34139` releases) name their channel with an `h` tag; see [Wavlake music events](/protocol/music/).

## Where to read a channel

Read channels from `wss://relay.wavlake.com`. Every `39000`–`39003` there is signed by the relay's own key, which the relay publishes as `self` in its NIP-11 document:

```sh
curl -s -H 'Accept: application/nostr+json' https://relay.wavlake.com
```

Today `self` is `5627994f40275d3c603bd7517d7cbb2fc80e5418ee3edb204ee04ca50a3ff4c0`. Read it from NIP-11 rather than hard-coding it, and trust a `39000`–`39003` only when its `pubkey` equals `self`. The document's `pubkey` field is a different key: never use it to check a channel. A channel is identified by its id: 32 lowercase hex characters, the `d` tag of its `39000` and the `h` tag on everything in it. In NIP-29's own notation the channel is `relay.wavlake.com'<id>`.

A channel's description and its owner, by id. Each id matches two events, so put at most 50 ids in one filter:

```json filter=channel-description-by-id
{"kinds": [39000, 39001], "authors": ["<relay-pubkey>"], "#d": ["<channel-id>"]}
```

The channels a person holds a role in (keep only those whose newest `39001` names them `owner`):

```json filter=channels-of-a-person
{"kinds": [39001], "authors": ["<relay-pubkey>"], "#p": ["<person-pubkey>"]}
```

Every channel on the relay, newest description first:

```json filter=all-channel-descriptions
{"kinds": [39000], "authors": ["<relay-pubkey>"], "limit": 100}
```

The relay answers at most 100 events per filter and does not say when it cut a page short; page as [the relay page](/protocol/relay/#paging) says. For the relay's limits and the refusals it sends, see [the Wavlake relay](/protocol/relay/).

A channel exists for a reader when it has a trusted `39000` carrying `name`, `slug` and `catalog`, and a trusted `39001` naming an `owner`. The relay signs a `39000` as soon as a `9007` creates the channel, with `d`, `catalog` and `supported_kinds` but no `name` or `slug`: a `39000` without `name` or `slug` is a channel whose owner has not described it yet, so treat it as not there yet.

Here is a channel's `39000` as the relay signs it. The keys are placeholders and the event has no `id` or `sig`: it is an unsigned template, and nothing on this page verifies.

```json example=channels/channel-metadata
{
  "kind": 39000,
  "pubkey": "2f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4",
  "created_at": 1764547200,
  "tags": [
    ["d", "9f2c41ab7d0e4c6180b35ea9c7d21f08"],
    ["name", "Synth Explorer"],
    ["slug", "synth-explorer"],
    ["picture", "https://cdn.example.com/art/synth-explorer.jpg"],
    ["about", "Synthwave made in a garage studio."],
    ["website", "https://example.com"],
    ["location", "Lisbon"],
    ["formed_year", "2019"],
    ["t", "synthwave"],
    ["t", "electronic"],
    ["member", "Alex Rivera"],
    ["i", "instagram:synthexplorer", ""],
    ["r", "https://example.com/tour", "Tour dates"],
    ["show_top_songs", "true"],
    ["accent_color", "#e05a9b"],
    ["catalog", "30004:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:9f2c41ab7d0e4c6180b35ea9c7d21f08", ""],
    ["supported_kinds", "11", "1111", "36787", "34139", "54", "10154", "30311"]
  ],
  "content": ""
}
```

Its owner list is [a `39001`](/protocol/examples/channels/channel-admins.json) whose one `p` carries `owner` and `publisher`, and its member list is [a `39002`](/protocol/examples/channels/channel-members.json).

## What stays standard

These event shapes are NIP-29's and are not re-specified here:

- the `h` tag on every event in a channel, and the relay-signed `39000`–`39003` with `d` = the channel id;
- `9021` and `9022` to ask to join and leave, `9000` and `9001` to put and remove a person, `9002` to edit, `9005` naming an event with `e`, `9010` listing pins;
- `10009` for the channels a person follows, one `["group", "<id>", "<relay-url>", "<name>"]` each;
- the optional `previous` tag of NIP-29 timeline references. Wavlake's apps write it; this relay does not check it.

What this relay does differently, each covered below:

- **Who may act.** Only the owner manages a channel, and only the owner publishes content and posts in it.
- **Joining.** A `9021` is the admission itself, not a request that waits for an answer.
- **Hiding.** A `9005` hides: the relay keeps the event, and clients must hide it themselves.
- **Pins.** A `9010` names coordinates only, never event ids.
- **Not offered.** No invites, no group chat, no private or restricted channels, no subgroups.
- **The catalog.** A channel's list of releases is a NIP-51 set, not anything in NIP-29.

## Create, edit, read

| Step | Event | Signer | What happens |
|---|---|---|---|
| Create | `9007` with `["h", "<id>"]` and nothing else | the channel owner | The id is 32 lowercase hex characters (16 random bytes). The relay refuses an id that exists or was ever deleted. The signer becomes `owner` and `publisher`. A `9007` signed by the relay key is refused. |
| Describe | `9002` with `h` and every field (table below) | the channel owner | The first `9002` makes the channel readable. `name` and `slug` are required. |
| Edit | another `9002` carrying **every** field | the channel owner | A `9002` replaces the whole description: a field left out is cleared. Start every edit from the current `39000`. |
| Read | `39000`, `39001`, `39002`, `39003` | the relay | The relay rewrites them after each accepted change. Readers take the newest per id, and trust only the relay's `self` key. |
| Owner | the `39001` `p` whose roles include `owner` | the relay | Never "whoever signed the `9007`": ownership can move (see [handing a channel over](#handing-a-channel-over)). |

Under this profile the owner manages a channel. A channel can also have a team: NIP-29's `admin` (a **Manager** in Wavlake's apps) and `moderator` (a **Moderator**), each acting with their own key. Team rights are a relay setting, switched on on this relay; a relay with it off accepts a `9000` naming `admin` or `moderator` and gives the role no rights. The relay's roles:

| Role | What it means on this relay |
|---|---|
| `owner` | The person who created the channel, or took it over. Exactly one. Manages the channel, publishes and posts, and gives or removes any role. |
| `publisher` | The key whose content the relay accepts in the channel; the signer of each release is the one paid for it. A channel has one publisher, its owner: the relay gives the role to the owner and refuses an owner's `9000` granting it to any other key, unless that `9000` also offers `owner` (a hand-over). |
| `admin` (Manager) | With team rights on: posts (`11`), sets the featured song (`9010`), hides anything the owner did not sign (`9005`), blocks a plain member (`9001`) and lets a blocked key back (`9000` naming `member`), adds a moderator or takes the role back (`9000` naming `moderator`, or `member`), edits the description (`9002`) as long as its identity `p`, `relay` and the `catalog` tag's relay hint stay as they are (`show_earnings` and `closed` may change), and changes the catalog with a [catalog set](#the-catalog-set) of their own: its order, and which releases it lists. Never changes the web address: send the `slug` of the current `39000`. The relay ignores another one and keeps the owner's; the build running here until the name check ships refuses the edit instead. Never grants or removes `admin`, `publisher` or `owner`, never changes the roles of a key holding any role beyond `member` or `moderator`, never blocks a role holder, never deletes the channel, never publishes music. Without team rights: no rights. |
| `moderator` (Moderator) | With team rights on: hides comments (`9005`), blocks a plain member (`9001`) and lets a blocked key back (`9000` naming `member`), unless the owner blocked it. Nothing else. Without team rights: no rights. |
| `member` | Anyone who joined. May comment. |

**Permissions per person.** A second relay setting lets the owner choose what each person may do. It is **not on this relay yet**: this relay does not carry it, and until it does it refuses a `9000` naming any role outside the list above (`invalid: unknown role`). A permission is one more role name in the same `9000`, for example `["p", "<pubkey>", "updates", "shows"]`, and a person may do everything their roles give between them: no role takes anything away. `admin` and `moderator` keep the meanings above, so a Manager without one of them is written without `admin`, as the list of what is left.

| Role | What it gives | Who enforces it | In `admin` |
|---|---|---|---|
| `updates` | Posts (`11`) | the relay | yes |
| `shows` | Tour dates (`31922` with the channel's `h`) and the featured song (`9010`) | the relay | yes |
| `moderate-all` | Everything `moderator` gives, hides of anything the owner did not sign, and letting back a key the owner blocked | the relay | yes |
| `details` | The description (`9002`), within the limits an `admin` has | the relay | yes |
| `catalog` | A [catalog set](#the-catalog-set) of their own | the relay | yes |
| `live` | Going live on the channel | Wavlake's API | yes |
| `merch` | Answering the channel's merch requests | Wavlake's API | yes |
| `assign-moderators` | Adding and removing a `moderator`, for someone who holds `moderator` too | the relay | yes |
| `music` | Preparing music for the owner to approve. The relay still refuses content the owner did not sign | Wavlake's API | no |
| `earnings` | Seeing this channel's earnings | Wavlake's API | no |
| `cash-out-requests` | Asking the owner to approve a cash-out | Wavlake's API | no |
| `store` | Showing or hiding the owner's store products on the channel | Wavlake's API | no |
| `team` | Giving, changing and taking back permissions, within the limits below | the relay | no |

Nobody but the owner gives a permission they do not hold, changes someone who holds one they lack, or changes their own. Only the owner gives `team`, `earnings` or `cash-out-requests`, or changes someone who has one. A hand-over ends `music`, `earnings`, `cash-out-requests`, `store` and `team` for everyone; the rest stay.

A team member's own `9022` (leaving) ends their role, as for any member; to take someone off the team without blocking them, the owner sends a `9000` naming them `member`.

The relay's `39003` carries a description for each role, and says what a Manager and a Moderator may do once team rights are on. The relay's signed role descriptions may lag the rules, and the rules are what this page says: this table is the rule the relay applies.

The relay keeps the fields of a `9002` in the order they were written and copies them into the `39000`. It drops, without refusing the event, any tag it does not carry, but `name` and `slug` are still required: a stock NIP-29 client's edit that carries no `slug` is refused with `invalid: a channel needs a slug`. It never copies `h`, `previous`, `parent`, `child`, `private`, `restricted` or `hidden`: this relay has no private or restricted channels and no subgroups. It writes `catalog` and `supported_kinds` itself. A `9002` that carries a bare `["closed"]` tag closes the channel to new joins, and the next `9002` without it opens it again; Wavlake's apps never write it.

The minimal pair a client sends to make a channel: [a `9007`](/protocol/examples/channels/channel-create.json), then [a `9002`](/protocol/examples/channels/channel-metadata-edit.json). Both carry `created_at` within 15 minutes of now (see [relay rules](#relay-rules)).

## The extra `39000` fields

The owner writes these in a `9002` and the relay copies them into the `39000`, beside NIP-29's `name`, `picture` and `about`. The relay checks only `name`, `slug` and the byte limits; the "Values" column says what Wavlake's apps write, which a reader may rely on for Wavlake channels and should not demand of others.

| Tag | Required | Values | Meaning |
|---|---|---|---|
| `name` | yes | Exactly one, not blank, at most 200 bytes. | The channel's display name. |
| `slug` | yes | Exactly one, matching `^[a-z0-9]([a-z0-9_-]{0,38}[a-z0-9])?$` (1 to 40 characters). | The channel's web address name, as in `https://wavlake.com/<slug>`. The relay accepts any slug of that shape in a `9002`; it does not check that it is unique (see [Wavlake's own apps](#wavlakes-own-apps)). With [the name check](#the-name-check) on, the `39000` says the address Wavlake has for the channel instead of the one written. A slug equal to the channel's id means it has no web address of its own. |
| `catalog` | written by the relay | `["catalog", "30004:<owner-pubkey>:<id>", "<relay-hint>"]` | The owner's [catalog set](#the-catalog-set). The relay builds the coordinate from the current owner and the id, never from the event; it keeps only the relay hint the `9002`'s own `catalog` tag gave. The hint slot is always present, empty when unknown. |
| `supported_kinds` | written by the relay | `11`, `1111`, `36787`, `34139`, `54`, `10154`, `30311` | The kinds the relay judges inside a channel. A kind listed here is not a promise that Wavlake uses it: podcasts (`54`, `10154`) are proposed. Live streams (`30311`) are live, with hosts by invitation. Group chat (kind `9`) is left out on purpose. |
| `closed` | written by the relay | `["closed"]`, no value. | Present, as the last tag, while the channel is closed to new joins. |
| `picture`, `banner` | no | An image URL. | NIP-29's picture, and a wide header image. A channel with no `picture` shows its owner's profile picture in Wavlake's apps, and its initials when the owner has none. |
| `about` | no | Text, at most 1000 bytes. | NIP-29's description. |
| `show_earnings` | no | `"true"` or `"false"`. | Earnings figures show only on an explicit `"true"`. Wavlake publishes play receipts for the channel's music unless it is an explicit `"false"`, so keep an absent tag absent when you edit. |
| `website` | no | One URL. Wavlake writes `https://` only. | The main website. |
| `t` | no | Repeatable. Wavlake writes lower case. | A genre. |
| `i` | no | `["i", "<platform>:<identity>", ""]` | A social link in NIP-39's shape with the proof slot empty. Display only, never a verified claim. |
| `r` | no | `["r", "<https-url>", "<label>"]`, the label optional. Wavlake writes at most 20. | Any other link. |
| `location`, `formed_year`, `rules` | no | Text. Wavlake writes a four-digit year. | Display text. |
| `member`, `influence`, `equipment` | no | One tag per entry. | Display lists. |
| `contact_email` | no | `["contact_email", "<label>", "<email>"]`. Wavlake writes at most 10. | A public contact. |
| `show_top_songs` | no | `"true"` (the default when absent) or `"false"`. | Whether the channel page shows its top songs. |
| `layout` | no | `classic` or `modern`. | The page layout. |
| `accent_color` | no | `#rrggbb`. | The page's accent colour. |
| `meta` | no | `["meta", "<key>", "<value>"]`. Wavlake writes at most 20, keys matching `^[a-z][a-z0-9_]{0,31}$`. | A bounded place for anything else. |
| `relay` | no | A relay URL. | The channel's home relay hint. |
| `p` with marker `identity` | no | `["p", "<pubkey>", "", "identity"]` | Reserved; not shown anywhere. Any other `p` tag is dropped. |

Every value of every tag is at most 1000 bytes of UTF-8, and the relay refuses the whole `9002` if one is longer. A channel never carries a Lightning address, a NIP-05 name or any payment data: money follows the signer of each release.

## The name check

A relay setting makes the relay check a channel's name with Wavlake before it signs the `39000`. It is **not on this relay yet**: until it is, `slug` is the owner's word and no `39000` carries the labels below.

With it on ([example](/protocol/examples/channels/channel-metadata-names.json)):

- **`slug` is the address Wavlake has for the channel**, whatever the `9002` says, or the channel's id when it has none.
- **There is one label for each name that opens the channel** at `https://wavlake.com/<name>`: its own address, and any account name its owner pointed at it. They are NIP-32 labels, `["l", "<name>", "com.wavlake.name"]`, after one `["L", "com.wavlake.name"]`. The first is the one Wavlake's own links use. A channel no name opens carries neither tag. An `l` or `L` in a `9002` is never copied.
- **To find a channel by its name**, ask this relay for `{"kinds": [39000], "authors": ["<relay self>"], "#l": ["<name>"]}` and check that the label's third value is `com.wavlake.name`. Exactly one answer is the channel. With none, or for a moment two, open `https://wavlake.com/<name>` instead.
- **It follows a change within seconds.** When a name is taken, moved, renamed or given up, the relay signs the `39000` of each channel concerned again, with no new `9002`.
- **The `9002` is untouched.** The relay corrects what it signs, never what the owner signed, so a `39000` may differ from the newest `9002` in its `slug` and these labels.

## Mistakes clients make

- **Trusting a `39000` or `39001` from any key.** Anyone can sign an event shaped like one. Check that `pubkey` is the relay's NIP-11 `self`, not its NIP-11 `pubkey`.
- **Sending a `9002` with only the changed field.** It clears every other field. Read the newest trusted `39000`, change what you mean to, and send it all back.
- **Sending a `9002` without `slug`.** Stock NIP-29 clients do; this relay refuses it.
- **Taking the `9007`'s author as the owner.** The owner is the `39001` `owner`, and it can change.
- **Building the catalog from `#h` alone.** The [catalog set](#the-catalog-set) is the list; `h` is the publisher's own claim, and only this relay enforces it.
- **Putting tracks in the catalog set.** It lists releases, never tracks.
- **Splitting a coordinate on every colon.** Split on the first two colons only and keep the rest as the d-tag: `34139:<pubkey>:my:release:v2` has the d-tag `my:release:v2`.
- **Pinning with an `e` tag.** The relay refuses a `9010` with any `e` tag (example: [refused](/protocol/examples/channels/refused-pin-by-event-id.json)). Pin an `a` coordinate.
- **Expecting a `9005` to delete.** The relay keeps the event; a `9005` is a hide that every client must honour itself.
- **Showing a joiner as "pending".** On this relay the `9021` is the admission; the relay's `9000` follows as a receipt.
- **Ignoring every relay-signed `9000` and `9001`.** The untagged ones are receipts, but one that carries a `recovery` tag is a real action (see [when the relay key acts](#when-the-relay-key-acts)).
- **Re-sending a join after a block.** A block is permanent until the owner allows the person back; the relay refuses the join.
- **Sending group chat (kind `9`) or an invite (`9009`).** Both are refused (example: [an invite](/protocol/examples/vocabulary/refused-create-invite.json)).
- **Back-dating or post-dating management events.** A `created_at` more than 15 minutes from the relay's clock is refused.
- **Waiting for `39004`, or for a `39005` on a channel with no featured song.** This relay never signs a `39004`, and signs a `39005` only once a featured song is set. The featured song is the newest accepted `9010`.
- **Sending music straight to the relay.** Tracks and releases reach this relay only through Wavlake's API: see [Publishing music](/guides/publishing-music/).

## The catalog set

What a channel lists is **not** derived from `h`. It is the owner's NIP-51 curation set, kind `30004`, whose `d` is the channel id and whose coordinate is the `39000`'s `catalog`. Its entries are **containers**: today, releases (`34139` with `["t","album"]`), the only entries Wavlake lists. Podcast shows (`10154`), articles (`30023`) and addressable videos (`34235`, `34236`) as entries are proposed. An item is in the catalog when its container is: a track is in the catalog when its release is. A playlist (a `34139` without `["t","album"]`) is never a catalog entry.

| Tag | Required | Values | Meaning |
|---|---|---|---|
| `d` | yes | The channel id. | Ties the set to the channel. |
| `a` | 0 or more | `["a", "<kind>:<pubkey>:<d-tag>", "<relay-hint>"]`, the hint slot always present. | One container. **Tag order is display order.** Readers never sort. |
| `order` | no | `newest`, `oldest` or `manual`. | How the owner chose the order. Readers still show tag order. |
| `title` | no | Text. | The set's title; Wavlake writes the channel's name. |

Wavlake's apps write at most 300 entries. Read it by its coordinate:

```json filter=channel-catalog-set
{"kinds": [30004], "authors": ["<owner-pubkey>"], "#d": ["<channel-id>"], "limit": 1}
```

and then each listed release by its address, in batches. Example: [a catalog set](/protocol/examples/channels/catalog-set.json).

With team rights on, an `admin` (a Manager) changes the catalog too: they sign a `30004` of their own at the same `d`. Read the sets at the channel's id from every author, `{"kinds": [30004], "#d": ["<channel-id>"]}`, and take an `admin`'s set over the owner's only when it is newer, its signer held `admin` when it was signed, judged by the chain in the relay's order (see [joining, following and leaving](#joining-following-and-leaving)), **and** the newest `39001` still names its signer `admin`. A set's `created_at` is the signer's claim and can be backdated to a time they held the role, so the second check is what stops a removed `admin`'s set from counting; a reader then falls back to the newest set that still qualifies, else the owner's. The set taken is taken whole: an `admin` reorders, adds and removes any release, the owner's own included. A release taken off stays published and its plays still pay its signer; it only stops showing in the channel. Another signer's release still shows only while it offers itself to the channel (see cross-listing below), whoever's set lists it. Wavlake's apps carry the newest such set into the owner's set the next time the owner's set is signed, so a reader that follows only the `39000`'s `catalog` coordinate catches up then.

For any client on any relay, **the set is the authority** for what is in the catalog. This relay also indexes `#h`, and a channel's own releases on it carry its `h`:

```json filter=channel-releases-by-h
{"kinds": [34139], "authors": ["<owner-pubkey>"], "#h": ["<channel-id>"], "#t": ["album"]}
```

That read is how the owner's app builds the set; where the set and `#h` disagree, follow the set. Appearing in several channels is several sets naming one release, never several `h` tags.

Cross-listing is live in Wavlake's apps. A release offers itself to another channel with `["listing", "<channel-id>"]` and names that channel's owner in `["p", "<owner>", "", "listing"]` so the owner can find the offer ([Wavlake music events](/protocol/music/)). That channel accepts by adding the release's coordinate to its own set. A reader shows another signer's release in a channel's catalog only while both hold: the set lists it, and the release still carries that channel's `listing`. Plays of a cross-listed release still pay its signer, never the channel that lists it. NIP-51 defines `30004` for articles and notes, so an article client that reads this set finds nothing it can show; it is the nearest standard set until a media curation kind exists.

## The `h` tag on content

Content in a channel carries exactly one `["h", "<channel-id>"]`. No `h` means the signer's own standalone content. On this relay:

- a track, a release, a playlist with an `h`, and a podcast episode or show with an `h`, are accepted only from the channel's publisher, which is its owner, and only for a channel that exists;
- a track's `h` must equal its release's `h`, when the release it points at is stored on this relay;
- an `h` with an empty value, or two `h` tags, is refused on that content;
- a post (`11`) or comment (`1111`) is judged only when it carries an `h` with a value; without one, or with only an empty `["h", ""]`, it is ordinary Nostr traffic and names no channel;
- a live event (`30311`) with an `h` is accepted only from the channel's owner or from Wavlake's live service key, and is refused otherwise with `restricted: only the channel's owner or the live service may stream here`. Wavlake runs live streams only for hosts it invites, and its apps show them.

Every release published from Wavlake's own apps carries its channel's `h`. A release another app publishes through Wavlake's API may carry none, and so may music published before that rule, so read `h` as optional on any release. A tour date (`31922`) on a channel page carries the channel's `h` too; the relay does not judge it until permissions per person are on, and then takes one only from the owner or someone who holds `shows`.

## Joining, following and leaving

On this relay a listener's own `9021` **is** the admission: it makes them a member at once, with the bare `member` role. The relay then signs a `9000` naming them as `member` ([example](/protocol/examples/channels/join-answer.json)) so that stock NIP-29 apps do not show them as pending; that `9000` is a receipt, not the decision. A `9022` leaves at once, and the relay answers it with a `9001`. The relay dates each answer later than the request it answers; the examples on this page all share one fixed `created_at`, so they do not show that.

- [A join](/protocol/examples/channels/join-request.json) carries `h` and nothing else; `content` may hold a reason.
- The relay refuses a join from a member, from a person the owner removed, and for a channel that is closed.
- An owner's `9001` naming someone else is a block ([example](/protocol/examples/channels/block-listener.json)). It is permanent: only the owner's later `9000` naming that person ("allow back") clears it. A person's own `9001` or `9022` is a leave, never a block.
- The last owner cannot leave or be removed.

In Wavlake's apps a listener "follows" a channel. That one action writes two events: the `9021`, and an entry in the listener's `10009` list ([example](/protocol/examples/channels/followed-channels.json)). The `10009` is a replaceable event other apps write too, so always merge into the newest copy and keep every tag you do not understand. Wavlake's apps add `["group", "<id>", "<relay-url>", "<name>"]` and, if the list has none for that relay, `["r", "<relay-url>"]`; leaving removes the `group` entry and keeps the `r`. A channel's owner also lists their own channels in their `10009`.

```json filter=followed-channels-of-a-person
{"kinds": [10009], "authors": ["<person-pubkey>"], "limit": 1}
```

The people in a channel, as the relay keeps them, are its `39002`, and the roles are its `39001`. Read those. To rebuild the state yourself instead, read every chain event with the channel's `h`, from every author:

```json filter=channel-membership-chain
{"kinds": [9007, 9002, 9000, 9001, 9005, 9008, 9010, 9021, 9022], "#h": ["<channel-id>"]}
```

Apply them in the relay's own order: by `created_at`; at an equal `created_at`, a `9007` first; then the lower event id. Check each event against the rules on this page as you go, as the relay does when it rebuilds, and skip one that the state at that point would refuse. The rules that change membership and roles:

- a `9007` makes its signer `owner` and `publisher`;
- an owner's `9000` puts a person in the roles it names, and clears a block (the relay takes a new one only when it is dated after the `9001` that blocked them), except that a `9000` granting `owner` to someone else is only an offer (see [handing a channel over](#handing-a-channel-over)), and one granting `publisher` to anyone but an owner is refused unless it also offers `owner`;
- an owner's `9002` replaces the description, and a `9002` from the person holding an offer, dated after it, completes the hand-over; with team rights on, so does an `admin`'s whose identity `p`, `relay` and `catalog` relay hint equal the owner's at that point, with the owner's `slug` in place of its own;
- an owner's `9001` naming someone else removes and blocks them, even when you find no join from them (a person can delete their own `9021`); a person's own `9001` or `9022` is a leave;
- with team rights on, an `admin`'s `9000` naming `moderator` (or `member` for a moderator, or for a blocked key), a `moderator`'s `9000` naming `member` for a key a team member blocked (never one the owner blocked), and an `admin`'s or `moderator`'s `9001` naming anyone but the owner (the relay accepts it only for a plain member, so someone who still seems to hold a role deleted the `9022` that ended it), each count as the owner's would; the role is judged at that point in the chain, so a removed team member's earlier actions stay;
- a `9021` makes its signer a `member`;
- a relay-signed `9000` or `9001` without a `recovery` tag is a receipt and changes nothing; one with a `recovery` tag is applied like an owner's (see [when the relay key acts](#when-the-relay-key-acts));
- an owner's `9008`, or the relay's `9008` with a `takedown` tag, ends the channel.

## Posts, comments and likes

**Posts** are kind `11` events with the channel's `h`, accepted only from the channel's owner, and, with team rights on, from an `admin`. An optional one-line `["title", ...]` and NIP-92 `imeta` tags for pictures may be present; the body is `content`. Example: [a post](/protocol/examples/channels/channel-post.json).

```json filter=channel-posts
{"kinds": [11], "authors": ["<owner-pubkey>"], "#h": ["<channel-id>"]}
```

With team rights on, add to `authors` every key that has held `admin` in the channel's chain (its `9000`s and `9001`s; the `39001` names only today's): a past `admin`'s posts stay until the owner hides them.

**Comments** are NIP-22 kind `1111`, rooted at the post: `E`, `K` = `11` and `P` = the post's author for the root, and `e`, `k`, `p` for the parent (the post again for a top-level comment, or the comment being answered). They carry the channel's `h`, and the relay accepts them only from a member or the owner. Example: [a comment](/protocol/examples/channels/comment-on-post.json).

```json filter=channel-comments
{"kinds": [1111], "#h": ["<channel-id>"]}
```

Show a comment only if its author is a member, its root is one of the channel's posts, neither the owner nor the relay (nor, with team rights on, a team member) has hidden it with a `9005` (see [featured song and hiding](#featured-song-and-hiding)), and its author has not deleted it (NIP-09).

A comment can also be rooted at the channel itself, with `A` = `39000:<relay-pubkey>:<id>`, `K` = `39000` and `P` = the owner. The relay accepts these from members; Wavlake's apps do not write or show them.

**Likes** are NIP-25 kind `7` events with `content` `+`, naming the post or comment with `e`, `p` and `k` ([example](/protocol/examples/channels/like-on-post.json)). A like of a post a team member wrote also names the channel's owner, in a `p` before the author's, which stays last. They carry no `h`, and the relay does not judge them. Other reactions use the same shape with other `content`. Taking a like back is a NIP-09 deletion of it.

```json filter=likes-on-channel-items
{"kinds": [7], "#e": ["<post-or-comment-id>"]}
```

## Featured song and hiding

The channel's **featured song** is the owner's newest `9010` for the channel (with team rights on, the newest from the owner or an `admin`): `["a", "36787:<pubkey>:<d-tag>"]`, at most one in Wavlake's apps ([example](/protocol/examples/channels/featured-song.json)). Pins are coordinates only; an empty `9010` clears it. The relay copies the newest accepted `9010` into a relay-signed `39005` (`d` = the channel id, the same `a` tags in order; an empty one once the list is cleared), so a stock NIP-29 app can read that instead. The `9010` stays the source; read it directly with:

```json filter=channel-featured-song
{"kinds": [9010], "authors": ["<owner-pubkey>"], "#h": ["<channel-id>"], "limit": 1}
```

With team rights on, add to `authors` every key that has held `admin` in the channel's chain, and take the newest whose signer held `admin` (or was the owner) when it was signed.

To **hide** a comment, the owner signs a `9005` naming it with `e` ([example](/protocol/examples/channels/hide-comment.json)). The relay accepts it and keeps the hidden event: a write policy cannot delete. The relay key may also sign a `9005` that carries a `["takedown", "<case-id>"]` tag, when Wavlake takes content down. Every client must apply both itself: hide what an owner's `9005`, or a relay-signed one with a `takedown` tag, names. With team rights on, an `admin`'s or `moderator`'s `9005` is accepted too, and the relay reads what it names first: every `e` must be an event the relay holds, none signed by the owner, and a `moderator`'s must all be comments (`1111`). Readers bound it the same way, because a relay without this check (or an event copied in from one) can still carry such a hide: honour an `admin`'s hide of anything the owner did not sign, and a `moderator`'s hide of comments only, each only if the signer held the role at that point in the chain. A hide cannot be undone: NIP-29 has no event that shows a hidden event again.

```json filter=channel-hides
{"kinds": [9005], "authors": ["<owner-pubkey>", "<relay-pubkey>"], "#h": ["<channel-id>"]}
```

With team rights on, add to `authors` every key that has held `admin` or `moderator` in the channel's chain (the `39001` names only today's), then bound each hide as above.

## Handing a channel over

The owner hands a channel over with a `9000` naming the new owner with the role `owner` ([example](/protocol/examples/channels/handover-offer.json)). The relay **holds** that grant: nothing changes, and the `39001` still names the old owner, until the named person signs a `9002` for the channel dated after the offer. That `9002` is the acceptance and the new description; it should carry a `catalog` naming the new owner's set. On acceptance the new owner holds `owner` and `publisher`, and the `39001` names the new owner as the channel's one owner. A newer-dated offer replaces a held one. An acceptance dated at or before the offer is refused, and so is a new offer dated at or before the one it replaces; send again with a later `created_at`.

The acceptance, sketched (it must be dated after the offer, so it cannot share the examples' fixed time):

```jsonc
{
  "kind": 9002,
  "pubkey": "<new-owner-pubkey>",           // the key the offer named
  "created_at": 1764547260,                  // later than the offer's created_at
  "tags": [
    ["h", "<channel-id>"],
    ["name", "Synth Explorer"],              // every field, as in any 9002
    ["slug", "synth-explorer"],
    ["catalog", "30004:<new-owner-pubkey>:<channel-id>", ""]
  ],
  "content": ""
}
```

Read the `39001` again after a hand-over: a channel's catalog set is signed by its current owner, so the `catalog` coordinate in the `39000` changes with it. A relay-signed `9000` granting `owner` with a `recovery` tag moves the channel at once, with no hold (see [when the relay key acts](#when-the-relay-key-acts)).


## Deleting a channel

An owner's `9008` deletes a channel for good: the relay forgets its state, refuses any new `9007` at that id from anyone, and signs a NIP-09 kind `5` that names the channel's `39000`–`39003` by address, so they disappear. A reader that finds no `39000` for an id, or finds a kind `5` naming it whose `pubkey` is the relay's `self`, should treat the channel as gone; ignore a kind `5` from any other key. Content whose `h` names a deleted channel stays stored, and the relay refuses new content, posts and comments naming it with `restricted: unknown channel`. Wavlake's apps do not offer deleting a channel.

## When the relay key acts

The relay key signs management events in only these cases:

- the answers to joins and leaves: a `9000` granting exactly `member`, and a `9001`, each with no `recovery` tag. These are receipts and change nothing;
- a `9000` or `9001` that carries `["recovery", "<request-id>", "<status>"]`, where `<status>` is `pending`, `granted` or `dispute:<outcome>`. It is not a receipt but a real action: apply it to roles and membership as you would the owner's, except that one granting `owner` takes effect at once, with no hold;
- a `9005` or `9008` that carries `["takedown", "<case-id>"]`. It is a real action too: hide what the `9005` names, and treat the channel a `9008` names as deleted.

Any other relay-signed management event is refused by the relay itself with `restricted: the relay does not originate this action untagged`. Wavlake may also refuse keys and events for abuse.

## Pointing at a channel

An event that names a channel as a whole, such as a tip, a live-stream goal or a comment on the channel itself, uses NIP-29's group address in an `a` or `A` tag: `39000:<relay-pubkey>:<id>`. Readers match on the id, so a relay move or a key rotation does not orphan them. Content names its channel by `h` alone, never by an address.

## Relay rules

- The management events (`9000`–`9022`), and posts and comments that carry an `h`, must have a `created_at` within 15 minutes (900 seconds) of the relay's clock, before or after. The relay's NIP-11 states that window for the whole relay, but it enforces the lower bound only for these events.
- The relay takes at most 30 management events of one kind dated the same second, and at most 30 management events for one channel dated the same second, half kept for joins and leaves and half for everything else. One key may send about 20 joins and leaves, and 60 other channel actions, a minute. Over a limit the answer starts `rate-limited:`; sign again with a new `created_at` and resend. These are operating values that may change.
- While the relay is starting it may answer `error: relay is rebuilding channel state, please retry` or `error: relay is loading this channel, please retry`. Both are worth retrying.
- Relay-signed `39000`–`39005` are accepted only from the relay itself.
- The relay never creates a channel, and it moves one to another key only by a recovery-tagged `9000` (see [when the relay key acts](#when-the-relay-key-acts)). Otherwise it referees which key holds an id, as every NIP-29 relay does.
- Music (`36787`, and `34139` with `["t","album"]`) reaches this relay only through Wavlake's API (`POST https://stream.wavlake.com/api/v1/music/publish`); see [Publishing music](/guides/publishing-music/). Channel management events, including `9007` and `9002`, are open to any key that holds the role.

The refusals a channel client meets, word for word:

| Refusal | Why |
|---|---|
| `invalid: group events must carry an h tag` | A management event with no `h`. |
| `invalid: group events must carry exactly one h tag` | More than one `h`. |
| `invalid: channel id must be 32 lowercase hex characters` | A `9007` with a malformed id. |
| `duplicate: channel already exists` | A `9007` at an id that exists. Your earlier create may have landed. |
| `restricted: this channel was deleted` | A `9007` at a deleted id. |
| `restricted: unknown channel` | A management event, post, comment or content for an id the relay does not know. |
| `invalid: a channel needs a name` | A `9002` with no `name`, or a blank one. |
| `invalid: exactly one name tag is allowed` | Two `name` tags. |
| `invalid: a channel needs a slug` | A `9002` with no `slug`. |
| `invalid: exactly one slug tag is allowed` | Two `slug` tags. |
| `invalid: malformed slug "x" (1–40 lowercase letters, numbers, - and _, starting and ending with a letter or number)` | A slug outside the pattern (the bad slug is quoted). |
| `invalid: name is N bytes, over the 200-byte limit` | A long name. |
| `invalid: <tag> is N bytes, over the 1000-byte limit` | Any value over 1000 bytes (the tag is named). |
| `restricted: only an owner can edit channel metadata` | A `9002` from someone who is not the owner (or the person holding an offer). |
| `restricted: only an owner can assign roles` | A `9000` from someone who is not the owner. |
| `restricted: a channel has one publisher, its owner` | A `9000` granting `publisher` to a key that is not the owner. |
| `invalid: put-user needs a p tag` | A `9000` with no `p`. |
| `invalid: put-user p tag must be a 64-char hex pubkey` | A `9000` whose `p` is not 64 lowercase hex characters. |
| `invalid: unknown role "x" (supported: owner, admin, moderator, publisher, member, …)` | A `9000` with a role outside the vocabulary. |
| `restricted: only an owner can remove users` | A `9001` naming someone else, from someone who is not the owner. |
| `invalid: remove-user needs a p tag` | A `9001` with no `p`. |
| `invalid: remove-user p tag must be a 64-char hex pubkey` | A `9001` whose `p` is not 64 lowercase hex characters. |
| `restricted: only an owner can moderate this channel` | A `9005` or `9010` from someone who is not the owner. |
| `restricted: only an owner can assign roles; an admin can add or remove a moderator, and an admin or moderator can let a removed member back in` | With team rights on: a `9000` from someone with no role. |
| `restricted: an admin changes the role of a member or a moderator only` | With team rights on: an `admin`'s `9000` naming a key that holds any role beyond `member` or `moderator` (such as `publisher`), since a `9000` replaces the key's whole role list. |
| `restricted: an admin names someone a member only to take the moderator role back or to let a removed member back in` | With team rights on: an `admin`'s `9000` naming `member` for someone who is neither a moderator nor blocked. |
| `restricted: a moderator can only let a removed member back in` | With team rights on: any other `9000` from a `moderator`. |
| `restricted: a moderator cannot let back someone the owner removed; the owner or an admin can` | With team rights on: a `moderator`'s `9000` naming `member` for a key the owner blocked. |
| `restricted: only an owner can assign admin` (or `publisher`, `owner`) | An `admin`'s `9000` granting a role only the owner gives. |
| `restricted: only an owner can change an owner or admin` | An `admin`'s `9000` naming the owner or another admin. |
| `restricted: only an owner, an admin or a moderator can remove users` | With team rights on: a `9001` naming someone else, from someone with no role. |
| `restricted: an admin or moderator can remove only a plain member` | With team rights on: a team member's `9001` naming a role holder or the owner. |
| `restricted: only an owner or an admin can edit channel metadata` | With team rights on: a `9002` from a `moderator` or someone with no role. |
| `restricted: only an owner can change a channel's slug, identity key (p), relay or catalog` | With team rights on: an `admin`'s `9002` whose identity `p`, `relay` or `catalog` relay hint differs from the current description, or that comes before the owner's first `9002`. The build running here until [the name check](#the-name-check) ships also refuses one whose `slug` differs. |
| `restricted: only an owner or an admin can change the featured song` | With team rights on: a `9010` from a `moderator` or someone with no role. |
| `restricted: only an owner, an admin or a moderator can hide events in this channel` | With team rights on: a `9005` from someone with no role. |
| `restricted: an admin or moderator cannot hide what the owner posted` | With team rights on: a team member's `9005` naming an event the owner signed. |
| `restricted: a moderator can hide only comments` | With team rights on: a `moderator`'s `9005` naming anything but a comment (`1111`). |
| `restricted: an admin's or moderator's hide must name events this relay holds` | With team rights on: a team member's `9005` with no `e`, or naming an id the relay does not hold. |
| `error: relay could not check what this hide names, please retry` | With team rights on: the relay could not read what a team member's `9005` names. Worth retrying. |
| `restricted: only the owner or an admin can post here` | With team rights on: a post (`11`) with an `h`, from anyone but the owner or an `admin`. |
| `restricted: posting updates in this channel needs the updates permission` | With permissions per person on: a post (`11`) with an `h` from someone without `updates`. |
| `restricted: this channel's tour dates and featured song need the shows permission` | With permissions per person on: a `31922` with an `h`, or a `9010`, from someone without `shows`. |
| `restricted: ordering this channel's music needs the catalog permission` | With permissions per person on: a `30004` whose `d` is a channel's id, from someone without `catalog`. |
| `restricted: editing this channel's details needs the details permission` | With permissions per person on: a `9002` from someone without `details`. |
| `restricted: hiding events in this channel needs the moderator permission` | With permissions per person on: a `9005` from someone without `moderator`. |
| `restricted: hiding more than comments needs the moderate-all permission` | With permissions per person on: a `9005` naming anything but a comment, from someone without `moderate-all`. |
| `restricted: only an owner can hide what the owner posted` | With permissions per person on: a team member's `9005` naming an event the owner signed. |
| `restricted: removing users from this channel needs the moderator permission` | With permissions per person on: a `9001` naming someone else, from someone without `moderator`. |
| `restricted: a team member can remove only a plain member` | With permissions per person on: a team member's `9001` naming a role holder or the owner. |
| `restricted: giving or taking back permissions needs the owner, the team permission or, for a moderator, the assign-moderators permission` | With permissions per person on: a `9000` from someone with neither, or one that reaches past `moderator` from someone with only `assign-moderators`. |
| `restricted: you can give or change only permissions you hold yourself` | With permissions per person on: a `9000` giving a permission the signer lacks, or naming someone who holds one. |
| `restricted: only an owner gives, changes or takes back the team, earnings and cash-out-requests permissions` | With permissions per person on: anyone else's `9000` that gives one of the three, or names someone who holds one. |
| `restricted: nobody changes their own permissions` | With permissions per person on: a team member's `9000` naming themselves. |
| `restricted: a team member cannot add a plain member` | With permissions per person on: a team member's `9000` naming `member` for someone with no permissions who is not blocked. |
| `restricted: letting a removed member back in needs the moderator permission` | With permissions per person on: a `9000` naming a blocked key, from someone without `moderator`. |
| `restricted: letting back someone the owner removed needs the moderate-all permission` | With permissions per person on: the same for a key the owner blocked, from someone without `moderate-all`. |
| `restricted: only an owner can delete a channel` | A `9008` from someone who is not the owner. |
| `restricted: the last owner cannot give up ownership` | An owner's `9000` taking `owner` away from themselves. |
| `restricted: the last owner cannot be removed` | A `9001` naming the only owner. |
| `restricted: the last owner cannot leave` | A `9022` from the only owner. |
| `invalid: this acceptance is dated before the channel was offered, try again` | A hand-over acceptance dated at or before the offer. |
| `invalid: a new offer for this channel must be dated after the one it replaces, try again` | A second offer dated at or before the held one. |
| `invalid: this must be dated after the person was removed, try again` | A `9000` dated at or before the last `9001` that blocked the person it names. Sign it again, dated later. |
| `duplicate: already a member` | A `9021` from a member. |
| `restricted: you were removed from this channel` | A `9021` from a person the owner blocked. |
| `restricted: this channel is not accepting join requests` | A `9021` for a closed channel. |
| `duplicate: not a member` | A `9022`, or a `9001`, naming someone who is not in the channel. |
| `restricted: not supported by this relay profile` | A `9009` invite, or a kind `9` chat message with an `h`. |
| `restricted: pins name releases or tracks` | A `9010` with an `e` tag. |
| `invalid: created_at is too far from the relay clock for a group event` | Outside the 15-minute window. |
| `restricted: only the owner can post here` | A post (`11`) with an `h`, from anyone but the owner. |
| `restricted: join this channel to comment` | A comment (`1111`) with an `h`, from someone who is not in the channel. |
| `restricted: content must name exactly one channel (h tag)` | Content, a post or a comment with two `h` tags. |
| `restricted: h tag must name a channel id` | Content or a live event with an empty `h`. |
| `restricted: not the publisher for this channel` | Content with an `h`, from anyone but the owner. |
| `restricted: track must carry the same channel (h) as its release` | A track whose `h` differs from its release's. |
| `restricted: only the channel's owner or the live service may stream here` | A live event (`30311`) with an `h`, from anyone but the owner or Wavlake's live service key. |
| `restricted: relay-generated kinds are only accepted from the relay key` | A `39000`–`39005` signed by any other key ([example](/protocol/examples/vocabulary/refused-group-metadata-from-artist.json)). |
| `rate-limited: too many channel events at this moment, try again` | A full second (see above). |
| `rate-limited: slow down, too many channel actions from this account` | One key's per-minute allowance is spent. |

## Kind 30445 is retiring

Before Wavlake switched to plain NIP-29, a channel was an owner-signed addressable kind 30445 with `d` = the channel id. That kind is retiring: Wavlake's apps no longer write one. The relay still accepts a 30445 for now, under the same 15-minute clock rule as the management events, and applies it to the channel's state as a create (for a new id) or a whole-description edit (from the owner); it does not turn it into a `9007` or `9002` event. It will be refused once retired. Do not publish one, do not read channels from one, and never register the kind. Read channels from `39000` and `39001`; write `9007` and `9002`.

While it is accepted, a 30445 meets these refusals besides the clock rule: `invalid: a channel definition must carry a d tag`, `invalid: a channel definition must carry exactly one d tag`, `invalid: channel id must be 32 lowercase hex characters`, `restricted: this channel was deleted`, `restricted: only an owner can publish this channel's definition`, and `invalid: a new owner's channel definition must be newer than the previous owner's (created_at after N)`.

## Wavlake's own apps

This part is not protocol: it is what Wavlake's apps do, so an outside client can work beside them.

- **Making a channel.** Wavlake's app picks a random id itself, sends the `9007`, then a `9002` with the name, the slug and a `catalog` tag with an empty relay hint, waits for the relay's `39000`, and adds the channel to the owner's `10009`. The page's other details are later `9002`s.
- **Web addresses.** `https://wavlake.com/<slug>` points at the channel whose slug Wavlake's API saved for it; the relay does not check that slugs are unique, so until [the name check](#the-name-check) is on, a `39000`'s slug is only the owner's word. The owner asks for an address with `POST /api/v1/communities` (NIP-98, from a key linked to a Wavlake account), and `GET /api/v1/communities/availability` says whether a slug is free. The API proves ownership by reading the channel's `39000` and `39001` off the relay, so publish the `9002` with the new slug first. Every channel also has the permanent link `https://wavlake.com/c/id/<id>`.
- **The catalog set.** Wavlake's app signs the set again after each change to the owner's releases in the channel, from the owner's own releases with the channel's `h`, in the order the owner chose. Approving another artist's cross-listing adds that release to the set, and removing it takes it out. Its channel page shows the set's releases in the set's order, then any of the owner's releases with the channel's `h` that the set does not list yet, newest first. With team rights on, a release with the channel's `h` that was signed before the set and that the set does not list was taken off: the page leaves it out, and the app's next signing of the set keeps it out until someone puts it back. Re-signing such a release (an edit) makes it newer than the set, so it shows again. After a hand-over, the web app's channel page and Feed, the SDK's channel catalog, the MCP server and the channel's RSS feed also show the releases a previous owner signed that still carry the channel's `h`. The previous owners are read from the `9000`s granting `owner`, back to the key that signed the `9007`: a `9000` from anyone else names nobody, and one the relay signed ends the walk. The new owner signs the previous owner's set again as they accept, and with team rights on a previous owner's release that a set signed since the hand-over does not list stays off the page, re-signed or not.
- **Comments.** Wavlake's apps show only comments rooted at the channel's posts, from members, not hidden by the owner; they apply the owner's `9005`s. Comments on the channel itself are not shown.
- **A channel's team** (behind a setting that is on in Wavlake's apps, like the relay's team rights). With it on, Wavlake's apps read the channel's `9000`, `9001` and `9005` from every key and replay them in order, so a team member's action counts only if they held the role when they signed it: posts from the owner and anyone the owner ever made an `admin`; an `admin`'s hide of anything the owner did not sign; a `moderator`'s hide of comments the owner did not write. Tour dates and the featured song come from the owner and the current `admin`s in the newest `39001`, each person's tour dates kept apart. An update says which of the team posted it only when the owner's `9002` carries `["meta", "show_posted_by", "true"]`; without it, it reads as the channel's.
- **Receipts.** Wavlake withholds the play receipts of a release's music when the release's channel's newest `39000` says `["show_earnings", "false"]` and the release's signer is that channel's current owner. A receipt Wavlake ties to a key rather than a channel is withheld when any channel that key owns says `"false"`, or when Wavlake cannot read all the channels that name the key.
- **Every new release is in a channel, and the channel has a web address.** Wavlake's API refuses to record a new release without a channel (`CHANNEL_REQUIRED`). A release's first publish into a channel with no web address of its own, and no account name pointed at it, is refused with `CHANNEL_ADDRESS_REQUIRED`, both by `POST /api/v1/releases` and by `POST /api/v1/music/publish`, and so is the publish call for a release going out again after a take-down; edits of a release already out, and a release Wavlake brought over from its old catalog, are not.
