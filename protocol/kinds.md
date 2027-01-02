# Every kind Wavlake uses

Each Nostr event kind Wavlake reads or writes, with its status, who signs it and the document that specifies it.

This page lists every event kind Wavlake reads or writes, with its status (live, built but not switched on, proposed, retiring, retired or not used), who signs it, and the document that specifies it. The same table is published as JSON at `https://dev.wavlake.com/protocol/kinds.json`. Wavlake reads and writes no kind that is not on this page; the retired table at the end lists the earlier kinds a client may still find on the relay.

What an agent needs first:

- **Relay.** Wavlake's events are on `wss://relay.wavlake.com`. Its rules are on [the relay page](/protocol/relay/#accepted-from-anyone).
- **Music.** A release is kind 34139 with `["t", "album"]`; its tracks are kind 36787, listed in order by the release's `a` tags. [Section 2](#2-tracks-and-releases).
- **Channels.** A channel is a NIP-29 group. Read it from the relay-signed kind 39000. [Section 3](#3-channels).
- **Receipts.** Kind 9444, signed by Wavlake's receipt key, records a settled play, purchase or distribution.
- **Wavlake's keys.** Trust an event that says it comes from Wavlake only when one of the keys
  in [section 1](#1-conventions) signed it.

## 1. Conventions

- **Public keys** are 64 lowercase hex characters.
- **Relay.** Wavlake's events are on `wss://relay.wavlake.com`. Search for people, channels,
  releases and songs is at `wss://search.wavlake.com` (NIP-50).
- **Wavlake's keys.** Where this page says an event is signed by one of Wavlake's keys, trust
  it only from that key:
  - the relay key, `5627994f40275d3c603bd7517d7cbb2fc80e5418ee3edb204ee04ca50a3ff4c0`, which
    is also `self` in the relay's information document: channel metadata (39000 to 39003) and
    pins (39005), the relay's answers to joins and leaves, and its deletions of a deleted channel's metadata;
  - the receipt key, `cb430f31576d3c6584e2b8684dbe6235e5f47c7679e0db296915d7b530e127e8`:
    settlement receipts (9444);
  - the badge key, `51d3e6b66dd1a872c174cafcbac2536ceaf474832706a03762c4d953609aaf67`: the
    verified check (8 and 30009) and its revocation (5);
  - tip receipts (9735) have no single Wavlake key: trust one only when signed by the
    `nostrPubkey` the payee's own Lightning address (its LNURL pay document) advertises.
- **Coordinates.** An addressable event is named `<kind>:<pubkey>:<d-tag>`. A d-tag may
  contain colons. Split on the first two colons only and keep the rest as the d-tag:
  `36787:<pubkey>:my:track:v2` has the d-tag `my:track:v2`. Taking the third field of a
  split on every colon silently cuts such a d-tag short.
- **Tags are the contract.** `content` is plain text: lyrics and credits on a track, the
  description on a release. A private playlist is the one exception among tracks, releases and playlists ([section 4.1](#41-music-channels-and-receipts)).
- **Channel.** The place a creator publishes is called a *channel* in everything Wavlake
  shows to people. On the wire it is a NIP-29 *group*: its id is the `h` tag on content that
  belongs to it, and the relay describes it in a kind 39000. This page says channel.
- **Status words.** *live*: Wavlake publishes or reads it today. *built but not switched on*:
  Wavlake's code has it and it is off. *proposed*: designed and not built, or reserved for a
  later feature; no proposed NIP on these pages has been submitted anywhere. *retiring*: still accepted, being replaced. *retired*: no longer used.
  *not used*: declared in Wavlake's code, and neither Wavlake's services nor its web app
  publish or read it. Do not build on it.

## 2. Tracks and releases

Two addressable kinds carry the music catalog: the kinds other Nostr music apps read, with
the tags a catalog needs added. The model in one paragraph:
**a release owns an ordered list of tracks; every track belongs to exactly one release and
points back at it; when the two disagree, the release wins.** A single is a release with one
track. There is no stand-alone track.

| Event | Kind | What it carries |
|---|---|---|
| Track | 36787 | One piece of music. `d`, `title`, `artist` names, `url` (what any app plays: the whole file, or on a paid track the free sample), `audio` (the full stream), `["t", "music"]`, `duration`, `access_mode` (`free`, `honor` or `paywall`), one `a` tag naming its release |
| Release | 34139 with `["t", "album"]` | An album, EP, single or compilation. `d`, `title`, `["t", "album"]`, `artist` names, and one `a` tag per track, in track order |

A 34139 without `["t", "album"]` is a listener's playlist ([section 4.1](#41-music-channels-and-receipts)).

The rules a reader and a writer must follow:

1. **A track always has audio.** `["audio", "<url>", "<mime>", "<bitrate kbps>"]`, the bitrate optional (Wavlake writes none). Wavlake
   refuses a track without it. Unfinished tracks are private drafts (kind 31234), never
   public tracks.
2. **A track names its release.** `["a", "34139:<pubkey>:<release d-tag>"]`. Wavlake refuses
   a track without it. This pointer is a hint for getting from a track to its release in one
   step. It is not the authority.
3. **A release lists its tracks in order.**
   `["a", "36787:<pubkey>:<track d-tag>", "<relay hint>"]`, one per track, in track order.
   Tag order is the order; there is no position value.
4. **The release is the authority** for which tracks it contains, in what order, and which
   channel they are published in.
5. **Publish the release first, then its tracks.** The relay looks up a track's release to
   check that the two agree about their channel.
6. **Orphans.** A track whose release cannot be found is an orphan. Leave orphans out of
   browse, search and channel pages. A direct link to one should still open and play.
7. **Credits are names.** `["artist", "<name>"]`, repeatable, on tracks and releases. A
   credit is never a key and needs no profile. An optional
   `["p", "<pubkey>", "<relay or empty>", "artist"]` links a credit to a key. Anyone can
   write that link, so do not show it as the credited person's own until they confirm it.
8. **Price tags are hints.** `["price", "0.01", "USD", "play"]` on a track says what a
   stream costs, in NIP-99's shape; the price actually charged is the one in the server's
   `402` answer. `["purchase", "5.00", "USD"]` on a track or a release says it can be bought
   to own, and for how much, in decimal USD; absent means not for sale.
9. **Splits.** `["zap", "<pubkey>", "<relay hint>", "<weight>"]` tags, as in NIP-57
   Appendix G, say how money for this event is shared. Read one event's own tags and inherit
   nothing. No `zap` tags means everything goes to the author.
10. **Only through Wavlake's API.** Wavlake's relay accepts a track or release only when
    Wavlake's API writes it, after checking it. An app sends the artist-signed event to
    `POST https://stream.wavlake.com/api/v1/music/publish`, as the
    [Publishing music guide](/guides/publishing-music/) describes.

Kind 36787 is for music only. Other media use their own standard kinds
([section 4.5](#45-other-media-reserved)). The full tag tables are in
[Wavlake music events](/protocol/music/#kind-36787-track) and
[paid media](/protocol/paid-media/#tags-on-the-media-event).

## 3. Channels

A channel is a plain NIP-29 group on `wss://relay.wavlake.com`, live: a solo artist, a band,
a label. One person may own several. Releases published by Wavlake's apps name one in their
`h` tag. Readers must still accept a release with no `h`: a track or release with no `h` is
the signer's own.

What makes up a channel:

| Piece | Kind | Signed by | Carries |
|---|---|---|---|
| Create | 9007 | The owner | `h` = the channel id: 32 lowercase hex characters, permanent. No metadata |
| Metadata edit | 9002 | The owner | `h`, `name`, `slug` and the page details. Every field each time: a field left out is cleared |
| Metadata | 39000 | The relay | `d` = the channel id, the owner's latest metadata, a `catalog` tag naming the catalog set, and `supported_kinds` |
| Admins | 39001 | The relay | One `p` per privileged key with its roles. The owner is the `p` whose roles include `owner` |
| Members, roles | 39002, 39003 | The relay | The members, and the role names with a description of each (a description may lag the rules in this section) |
| Catalog | 30004 | The owner | `d` = the channel id, and one `a` tag per release in display order. Up to 300 entries |
| Content | 36787, 34139 and others | The owner | `["h", "<channel id>"]`. There is no other pointer to the channel |
| Membership | 9021, 9022, 9000, 9001 | Listeners, the owner and the relay | Joining, leaving, allowing and removing people |
| Conversation | 11, 1111 | The owner; members | The owner's updates, and comments on them |
| Featured song | 9010 | The owner | `h` and one `a` coordinate |
| Follow list | 10009 | Each listener | `["group", "<channel id>", "<relay>", "<name>"]` per channel followed |

The rules:

1. **The owner's 9007 creates a channel; the relay describes it.** The signer of the 9007
   becomes its owner. Name and slug can change; the id cannot. Read the channel from the
   39000 signed by the relay's key, which is `self` in the relay's information document, and
   never from another key.
2. **The catalog set is the authority for what is in a channel.** A release is in the
   channel's catalog when the owner's 30004 set lists it. A track is in the catalog when its
   release is. Reading by `#h` on Wavlake's relay is a faster path to the same answer; where
   they disagree, the set wins.
3. **At most one `h`.** A release that appears in several channels is listed by several
   catalog sets. It never carries two `h` tags. Cross-listing is live in Wavlake's apps: a
   release offers itself to another channel with `["listing", "<channel id>"]` and tells
   that channel's owner with `["p", "<owner pubkey>", "", "listing"]` (Wavlake's apps offer a release to at
   most 10 channels); the owner accepts by adding the release to their set. A channel shows a release signed by
   another key only while the release still offers itself there.
4. **A track's channel is its release's channel**, including when neither has one.
5. **Only the owner publishes into a channel.** The owner is the channel's one `publisher`.
   The relay refuses a 9000 that gives `publisher` to any other key, with
   `restricted: a channel has one publisher, its owner`, unless the same 9000 offers `owner`
   (a hand-over); a hand-over moves the role with ownership.
6. **Membership.** A person's join request (9021) makes them a member at once, and the relay
   answers it with a 9000. An owner's removal (9001) of someone is lasting: that person's
   later join requests are refused until the owner allows them back with a 9000. A 9022 is
   leaving, never a block.
7. **Members comment; the owner posts.** An update is a kind 11 event with the channel's
   `h`, from the owner. A comment is a kind 1111 event with the same `h`, replying to an
   update, from a member or the owner.
8. **Money follows the signer.** Royalties go to the key that signed the content, never to
   the channel. A channel has no payment address; a creator's tip address is the `lud16` on
   their own kind 0 profile.
9. **Pointing at a channel.** A tip or a comment names a channel by its group address,
   `39000:<relay pubkey>:<channel id>`. Match on the id.

The tags, the extra 39000 fields and the event order are in
[Wavlake's NIP-29 profile](/protocol/channels/#create-edit-read).

## 4. Every kind

Each table below has the same columns: the kind, its name, its status, who signs it, and the
document that specifies it.

### 4.1 Music, channels and receipts

36787 and 34139 are the music kinds other Nostr music apps share; 9444 is Wavlake's own.

| Kind | Name | Status | Signed by | Spec | Carries |
|---|---|---|---|---|---|
| 36787 | Track | live | the person | [Music](/protocol/music/#kind-36787-track), [Paid media](/protocol/paid-media/#tags-on-the-media-event) | Section 2. Signed by the artist and written to the relay by Wavlake's API |
| 34139 | Release (with `t=album`) or playlist (without) | live | the person | [Music](/protocol/music/#kind-34139-with-talbum-release), [Playlists](/protocol/lists/#playlists-kind-34139) | A release: section 2, signed by the artist and written by Wavlake's API. A playlist: `d`, `title`, `alt` and one `a` tag per track in order, sent straight to the relay. Wavlake's apps cap a playlist at 500 tracks. A private playlist's only public tags are `d` and `["alt", "Private playlist"]`: its title, description, cover and `a` tags are a NIP-51 list of tags in `content`, encrypted with NIP-44 to its author, at most 250 tracks |
| 9444 | Settlement receipt | live | Wavlake | [Receipts](/protocol/receipts/#kind-9444) | A public record that a play, a purchase or a distribution settled, who was paid and how the amount split. Signed by Wavlake's receipt key (section 1); trust no other |
| 30445 | Channel definition (earlier form) | retiring | the channel owner | [Channels](/protocol/channels/#kind-30445-is-retiring) | The relay still accepts one: at an unused id it creates the channel, and from the owner it replaces the whole metadata. Do not publish it: use 9007 and 9002 |

### 4.2 Channels

Plain [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md), with the NIP-51
catalog set and NIP-7D updates. The relay's rules for each kind are on
[the relay page](/protocol/relay/#channels).

| Kind | Name | Status | Signed by | Spec | Carries |
|---|---|---|---|---|---|
| 9007 | Create group | live | the channel owner | [Channels](/protocol/channels/#create-edit-read), [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `h` = a new channel id. The signer becomes `owner` and `publisher` |
| 9002 | Edit metadata | live | the channel owner | [Channels](/protocol/channels/#create-edit-read), [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `h` and every metadata field. Replaces the whole metadata. Also how a new owner accepts a hand-over |
| 39000 | Group metadata | live | the relay | [Channels](/protocol/channels/#where-to-read-a-channel), [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `d` = the channel id, the owner's latest metadata, `catalog` and `supported_kinds`. Trust 39000 to 39005 only from the relay key (section 1) |
| 39001 | Group admins | live | the relay | [Channels](/protocol/channels/#where-to-read-a-channel), [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `p` per privileged key, with its roles. The owner is the `p` with `owner` |
| 39002 | Group members | live | the relay | [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `p` per member |
| 39003 | Group roles | live | the relay | [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `role` tags: `owner`, `admin`, `moderator`, `publisher`, `member`. Their signed descriptions may lag the rules; the [channels page](/protocol/channels/#create-edit-read) gives the rules |
| 39004 | Group participants | not used | — | [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | Reserved for the relay. The relay does not publish it |
| 39005 | Group pins | live | the relay | [Channels](/protocol/channels/#featured-song-and-hiding), [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `d` = the channel id; the `a` tags of the newest accepted 9010, in order. Only for a channel that has set a featured song |
| 9021 | Join request | live | the person | [Channels](/protocol/channels/#joining-following-and-leaving), [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `h`. The request is the admission. On screen, a listener follows a channel |
| 9022 | Leave request | live | the person | [Channels](/protocol/channels/#joining-following-and-leaving), [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `h` |
| 9000 | Put user | live | the channel owner, the relay | [Channels](/protocol/channels/#handing-a-channel-over), [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `h`, `p` and roles. The owner allowing a person back, or granting ownership; the relay's answer to a join |
| 9001 | Remove user | live | the channel owner, the person, the relay | [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `h`, `p`. The owner removing someone (lasting), a person removing themselves, or the relay's answer to a leave |
| 9005 | Delete event | live | the channel owner, the relay | [Channels](/protocol/channels/#featured-song-and-hiding), [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `h`, `e`. The owner hiding a comment. The relay keeps the target; clients hide it |
| 9008 | Delete group | live | the channel owner, the relay | [Channels](/protocol/channels/#deleting-a-channel), [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `h`. Deletes the channel for good; its id cannot be used again |
| 9009 | Create invite | not used | — | [The relay](/protocol/relay/#refused-everywhere) | The relay refuses it |
| 9010 | Update pin list | live | the channel owner | [Channels](/protocol/channels/#featured-song-and-hiding), [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) | `h` and `a` coordinates only: the channel's featured song |
| 11 | Thread | live | the channel owner | [Channels](/protocol/channels/#posts-comments-and-likes), [NIP-7D](https://github.com/nostr-protocol/nips/blob/master/7D.md) | An update from the channel's owner: `h`, text in `content`, and optionally a one-line `title` |
| 1111 | Comment | live | the person | [Channels](/protocol/channels/#posts-comments-and-likes), [NIP-22](https://github.com/nostr-protocol/nips/blob/master/22.md) | A comment in a channel (`h` plus NIP-22 reply tags), or an ordinary comment on a track or release (no `h`) |
| 30004 | Curation set | live | the channel owner | [Channels](/protocol/channels/#the-catalog-set), [NIP-51](https://github.com/nostr-protocol/nips/blob/master/51.md) | A channel's catalog: `d` = the channel id, one `a` per release, in display order |
| 10009 | Simple groups list | live | the person | [Channels](/protocol/channels/#joining-following-and-leaving), [NIP-51](https://github.com/nostr-protocol/nips/blob/master/51.md) | The channels a person follows: `["group", "<channel id>", "<relay>", "<name>"]` |
| 31922 | Calendar event (date) | live | the channel owner | [Social](/protocol/social/#show-dates-kind-31922), [NIP-52](https://github.com/nostr-protocol/nips/blob/master/52.md) | A show date. Carries the channel's `h` when it belongs to one |

### 4.3 People, libraries and settings

The live-stream kinds are here too. Wavlake runs live streams only for hosts it invites; anyone
signed in can chat on a stream or report a chat message.

| Kind | Name | Status | Signed by | Spec | Carries |
|---|---|---|---|---|---|
| 0 | Profile | live | the person | [Social](/protocol/social/#profiles-kind-0), [NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md) | Name, picture, bio. `lud16` is where the person's tips go; Wavlake reads it from the person's own signed profile |
| 3 | Follow list | live | the person | [Social](/protocol/social/#following-people-kind-3), [NIP-02](https://github.com/nostr-protocol/nips/blob/master/02.md) | The people a person follows. Wavlake adds and removes entries and keeps other apps' |
| 5 | Deletion request | live | the person, the relay, Wavlake | [NIP-09](https://github.com/nostr-protocol/nips/blob/master/09.md) | A person deleting their own events, including tracks and releases (a track, release or channel deletion goes through `POST /api/v1/music/delete`, any other straight to the relay; taking a release down on Wavlake also needs `POST /api/v1/releases/unpublish`, see the [Publishing music guide](/guides/publishing-music/)). The relay key deleting a deleted channel's metadata. Wavlake's badge key revoking a verified check (section 1) |
| 7 | Reaction | live | the person | [Channels](/protocol/channels/#posts-comments-and-likes), [NIP-25](https://github.com/nostr-protocol/nips/blob/master/25.md) | A like on an update or a comment |
| 10000 | Mute list | live | the person | [NIP-51](https://github.com/nostr-protocol/nips/blob/master/51.md) | People a person muted. Wavlake reads it to leave them out of notifications |
| 10002 | Relay list | live | the person | [NIP-65](https://github.com/nostr-protocol/nips/blob/master/65.md) | Read to choose relays. Wavlake does not write it |
| 30003 | Bookmark set | live | the person | [Library sets](/protocol/lists/#library-sets-kind-30003), [NIP-51](https://github.com/nostr-protocol/nips/blob/master/51.md) | A person's saved music. `d` is `music-library` (tracks), `favorite-albums` (releases) or `followed-playlists`; one `a` tag per item |
| 30078 | Application data | live | the person | [NIP-78](https://github.com/nostr-protocol/nips/blob/master/78.md) | A person's settings for Wavlake's own apps, for example the event whose `d` is `wavlake:preferences`. Not content |
| 31234 | Draft | live | the person | [NIP-37](https://github.com/nostr-protocol/nips/blob/master/37.md) | Unpublished tracks and releases, encrypted to their author (NIP-44). Not readable by other clients, by design |
| 27235 | HTTP auth | live | the person, over HTTP only | [NIP-98](https://github.com/nostr-protocol/nips/blob/master/98.md) | Signed for one HTTP request to Wavlake's API and never published |
| 24133 | Nostr Connect | live | the person | [NIP-46](https://github.com/nostr-protocol/nips/blob/master/46.md) | Encrypted requests and answers between Wavlake's apps and a person's remote signer, over the relays the connection names. Short-lived: Wavlake's relay carries it and stores nothing |
| 9734 | Zap request | live | the person | [Social](/protocol/social/#the-tip-request-kind-9734), [NIP-57](https://github.com/nostr-protocol/nips/blob/master/57.md) | Signed for one tip and sent to the payee's address server, never to a relay. Wavlake's apps send tips to people, channels, releases, songs and comments |
| 9735 | Zap receipt | live | the payee's address server | [Social](/protocol/social/#receipts-kind-9735), [NIP-57](https://github.com/nostr-protocol/nips/blob/master/57.md) | Published after a tip. For an `@wavlake.com` address the server is Wavlake's. Trust a receipt only from the `nostrPubkey` the payee's pay endpoint (LNURL) advertises |
| 30315 | User status | live | the person | [Social](/protocol/social/#now-playing-kind-30315), [NIP-38](https://github.com/nostr-protocol/nips/blob/master/38.md) | Opt-in, off until a person turns it on in their settings: a `music` status (`d` = `music`) naming the song they are playing, with an `a` tag for the track, an `r` link to it and an `expiration` when the song ends. The same slot names a live stream they watch, with an `r` link to the stream |
| 30311 | Live event | live | Wavlake, the channel owner | [Social](/protocol/social/#live-streams-chat-and-statuses), [NIP-53](https://github.com/nostr-protocol/nips/blob/master/53.md) | A live stream, signed by Wavlake's live service. In a channel, carries its `h`. Wavlake runs streams only for hosts it invites |
| 1311 | Live chat message | live | the person | [Social](/protocol/social/#live-streams-chat-and-statuses), [NIP-53](https://github.com/nostr-protocol/nips/blob/master/53.md) | Chat on a live stream |
| 1 | Text note | live | the person | [NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md) | A host's note that their live stream started, quoting the stream by its address. Wavlake's apps write no other kind 1 |
| 31923 | Calendar event (time) | live | the person | [Social](/protocol/social/#live-streams-chat-and-statuses), [NIP-52](https://github.com/nostr-protocol/nips/blob/master/52.md) | A scheduled live stream, signed by its host |
| 30007 | Kind mute set | live | the person | [NIP-51](https://github.com/nostr-protocol/nips/blob/master/51.md) | People hidden in a live chat. A host's list hides them for everyone in that stream's chat; a viewer's, only for that viewer |
| 1984 | Report | live | the person | [NIP-56](https://github.com/nostr-protocol/nips/blob/master/56.md) | A report of a song, a release, a channel, a comment, a live chat message or a person: `p` is the person, with the reason after it, and `e` or `a` what was reported; `client` is `wavlake` on one a Wavlake app sent. A live chat's are read by the stream's host and moderators. Wavlake's staff read those about music, writing and people on Wavlake, where that is on |
| 9041 | Zap goal | live | the person | [NIP-75](https://github.com/nostr-protocol/nips/blob/master/75.md) | A tip goal made in another app. A stream's host can attach one through `PUT /api/v1/live/streams/{id}/goal`, and the live event then carries it as a `goal` tag. Wavlake's apps neither write nor show one |
| 30402 | Classified listing | live | the person | [NIP-99](https://github.com/nostr-protocol/nips/blob/master/99.md) | A product in an artist's store, in NIP-99's shape. Signed by the artist and written to the relay by Wavlake's API, which holds the price, shipping and stock; the relay refuses one sent directly. The relay also holds older listings other apps sent before it refused them; a Wavlake listing is signed by the artist and its `d` is its product id |
| 8 | Badge award | live | Wavlake | [Social](/protocol/social/#the-verified-check-nip-58), [NIP-58](https://github.com/nostr-protocol/nips/blob/master/58.md) | The verified check: `a` = the badge definition, `p` = the artist's key. Trust it only from Wavlake's badge key (section 1) |
| 30009 | Badge definition | live | Wavlake | [Social](/protocol/social/#the-verified-check-nip-58), [NIP-58](https://github.com/nostr-protocol/nips/blob/master/58.md) | One per verified name: `d` (`verified-` and an id), `name`, `description`, `image`, `variant`, `handle`, `alt` (shown only beside a matching name). Signed by Wavlake's badge key (section 1) |
| 13194 | Wallet connect info | live | the connected wallet | [NIP-47](https://github.com/nostr-protocol/nips/blob/master/47.md) | Paying from a wallet a person connects from another app. Signed by the wallet service the connection code names; Wavlake's apps read it and trust it only from that wallet key |
| 23194 | Wallet connect request | live | the person | [NIP-47](https://github.com/nostr-protocol/nips/blob/master/47.md) | Sent by Wavlake's apps to the person's connected wallet, signed with the connection code's own secret, not the person's profile key |
| 23195 | Wallet connect response | live | the connected wallet | [NIP-47](https://github.com/nostr-protocol/nips/blob/master/47.md) | The connected wallet's answer, signed by the wallet. As 13194 |
| 23196 | Wallet connect notification (older encryption) | live | the connected wallet | [NIP-47](https://github.com/nostr-protocol/nips/blob/master/47.md) | Read from a connected wallet that sends only the older form. As 13194 |
| 23197 | Wallet connect notification | live | the connected wallet | [NIP-47](https://github.com/nostr-protocol/nips/blob/master/47.md) | A connected wallet's notice of a payment. As 13194 |

### 4.4 Built but not switched on

Standard shapes Wavlake's code can write, behind features that are off. Listed so that their
presence under Wavlake's keys is not a surprise.

| Kind | Name | Status | Signed by | Spec | Carries |
|---|---|---|---|---|---|
| 31990 | Handler information | built but not switched on | Wavlake | [NIP-89](https://github.com/nostr-protocol/nips/blob/master/89.md) | An advertisement of the kinds Wavlake's apps can open. Not published |

### 4.5 Other media (reserved)

Wavlake's server can store these standard kinds. No Wavlake app publishes them, and
Wavlake's apps do not play them. They never use 36787 or 34139.

| Kind | Name | Status | Signed by | Spec | Carries |
|---|---|---|---|---|---|
| 54 | Podcast episode | proposed | the person | [NIP-F4](https://github.com/nostr-protocol/nips/blob/master/F4.md) | No Wavlake app writes one. Wavlake's RSS feed service can read a show and its episodes from Wavlake's relay. The relay applies the channel rules to one with an `h` |
| 10154 | Podcast show | proposed | the person | [NIP-F4](https://github.com/nostr-protocol/nips/blob/master/F4.md) | As 54 |
| 30023 | Long-form article | not used | — | [NIP-23](https://github.com/nostr-protocol/nips/blob/master/23.md) | Reserved |
| 21 | Video | not used | — | [NIP-71](https://github.com/nostr-protocol/nips/blob/master/71.md) | Reserved |
| 22 | Short video | not used | — | [NIP-71](https://github.com/nostr-protocol/nips/blob/master/71.md) | Reserved |
| 34235 | Addressable video | not used | — | [NIP-71](https://github.com/nostr-protocol/nips/blob/master/71.md) | Reserved |
| 34236 | Addressable short video | not used | — | [NIP-71](https://github.com/nostr-protocol/nips/blob/master/71.md) | Reserved |

### 4.6 Declared and not in use

Declared in Wavlake's code. Neither Wavlake's services nor its web app publish or read them.

| Kind | Name | Status | Signed by | Spec | Carries |
|---|---|---|---|---|---|
| 4 | Encrypted direct message | not used | — | [NIP-04](https://github.com/nostr-protocol/nips/blob/master/04.md) | Private messages |
| 6 | Repost | not used | — | [NIP-18](https://github.com/nostr-protocol/nips/blob/master/18.md) | Reposts |
| 16 | Generic repost | not used | — | [NIP-18](https://github.com/nostr-protocol/nips/blob/master/18.md) | As 6 |
| 13 | Seal | not used | — | [NIP-59](https://github.com/nostr-protocol/nips/blob/master/59.md) | Private messages |
| 14 | Private direct message | not used | — | [NIP-17](https://github.com/nostr-protocol/nips/blob/master/17.md) | As 13. Never published bare |
| 15 | File message | not used | — | [NIP-17](https://github.com/nostr-protocol/nips/blob/master/17.md) | As 13. Never published bare |
| 1059 | Gift wrap | not used | — | [NIP-59](https://github.com/nostr-protocol/nips/blob/master/59.md) | As 13 |
| 10050 | Private message relay list | not used | — | [NIP-17](https://github.com/nostr-protocol/nips/blob/master/17.md) | As 13 |
| 10008 | Profile badges | not used | — | [NIP-58](https://github.com/nostr-protocol/nips/blob/master/58.md) | The badges a person chose to show, from another app. An artist may add Wavlake's verified check to theirs. Wavlake's relay accepts it, and may delete it once it is 30 days old |
| 1063 | File metadata | not used | — | [NIP-94](https://github.com/nostr-protocol/nips/blob/master/94.md) | Nothing uses it |
| 7375 | Cashu proofs | not used | — | [NIP-60](https://github.com/nostr-protocol/nips/blob/master/60.md) | Wavlake has no bearer-token wallet. Credits are a balance Wavlake's server holds |
| 7376 | Cashu wallet history | not used | — | [NIP-60](https://github.com/nostr-protocol/nips/blob/master/60.md) | As 7375 |
| 17375 | Cashu wallet info | not used | — | [NIP-60](https://github.com/nostr-protocol/nips/blob/master/60.md) | As 7375 |
| 9321 | Nutzap | not used | — | [NIP-61](https://github.com/nostr-protocol/nips/blob/master/61.md) | As 7375 |
| 10019 | Nutzap info | not used | — | [NIP-61](https://github.com/nostr-protocol/nips/blob/master/61.md) | As 7375 |

### 4.7 Retired

Do not publish these and do not build readers for them. Wavlake's relay accepts them like any
kind it does not know; that is not support, Wavlake reads none of them, and the relay may
delete them once they are 30 days old.

| Kind | Name | Status | Signed by | Spec | Carries |
|---|---|---|---|---|---|
| 30442 | Artist profile | retired | — | — | Replaced by channels and `artist` name tags |
| 30440 | Track (earlier kind) | retired | — | — | Replaced by 36787. The earliest play receipts on Wavlake's relay name a track by this kind ([Receipts](/protocol/receipts/#wavlake-notes)) |
| 30444 | Payment split | retired | — | — | Replaced by `zap` tags on tracks and releases |
| 1112 | Community announcement | retired | — | — | Replaced by kind 11 updates |
| 4550 | Community post approval | retired | — | — | NIP-72, no longer used |
| 4551 | Community post removal | retired | — | — | NIP-72, no longer used |
| 4552 | Community join request | retired | — | — | Replaced by 9021 |
| 4553 | Community leave request | retired | — | — | Replaced by 9022 |
| 4554 | Community close report | retired | — | — | NIP-72, no longer used |
| 34551 | Approved members list | retired | — | — | NIP-72, no longer used |
| 34552 | Declined members list | retired | — | — | NIP-72, no longer used |
| 34553 | Banned members list | retired | — | — | NIP-72, no longer used |
| 34554 | Pinned posts list | retired | — | — | NIP-72, no longer used |
| 34555 | Pinned groups list | retired | — | — | NIP-72, no longer used |

## 5. Relay rules

What `wss://relay.wavlake.com` accepts, refuses and signs, with its exact refusal messages,
is on [the relay page](/protocol/relay/#refusal-messages).

## 6. Reading a channel's music, start to finish

All reads go to `wss://relay.wavlake.com`. `<relay-self-pubkey>` is the `self` value in the
relay's information document.

**Step 1.** Read the channel's metadata, signed by the relay:

```json filter=kinds-channel-metadata
{ "kinds": [39000], "authors": ["<relay-self-pubkey>"], "#d": ["<channel-id>"] }
```

**Step 2.** Its `catalog` tag names the owner's catalog set,
`30004:<owner-pubkey>:<channel-id>`. Fetch it:

```json filter=kinds-channel-catalog
{ "kinds": [30004], "authors": ["<owner-pubkey>"], "#d": ["<channel-id>"] }
```

**Step 3.** For each `a` entry starting `34139:`, in tag order, fetch the release, and keep
it only if it carries `["t", "album"]`:

```json filter=kinds-release-by-address
{ "kinds": [34139], "authors": ["<artist-pubkey>"], "#d": ["<release-d-tag>"] }
```

**Step 4.** For each release, take its `a` entries starting `36787:`, in tag order, and fetch
the tracks:

```json filter=kinds-tracks-by-address
{ "kinds": [36787], "authors": ["<artist-pubkey>"], "#d": ["<track-d-tag>"] }
```

**Step 5.** Play a track through the URL in its `audio` tag, as the
[developer guide](/protocol/guide/#5-playing-a-track) describes.

A faster read of the same releases, which the catalog set overrules when they disagree:

```json filter=kinds-releases-in-channel
{ "kinds": [34139], "#h": ["<channel-id>"], "#t": ["album"], "limit": 100 }
```

The channels a person owns: their key in a 39001 from the relay, with the role `owner`.

```json filter=kinds-channels-a-person-owns
{ "kinds": [39001], "authors": ["<relay-self-pubkey>"], "#p": ["<person-pubkey>"] }
```

Mistakes clients make:

- Reading a channel from a 30445. It is retiring; read the 39000.
- Trusting a 39000 from any key other than the relay's `self`.
- Treating a 34139 without `["t", "album"]` as a release. It is a playlist.
- Ordering tracks by anything but the release's tag order.
- Splitting a coordinate on every colon.
- Showing a deleted item: honour kind 5 deletions from the item's own signer, and a
  relay-signed kind 5 for a channel's metadata.
