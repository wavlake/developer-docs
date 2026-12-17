# Library sets and playlists

How Wavlake stores saved songs, saved releases, followed playlists and playlists as NIP-51 sets and kind 34139 events.

This page covers the lists a person keeps on Wavlake: three NIP-51 bookmark sets (kind 30003) and playlists (kind 34139 without `["t","album"]`). All of it is live: Wavlake's apps read and write these events on `wss://relay.wavlake.com` today, and any Nostr client may read and write them the same way.

## At a glance

| Kind | `d` tag | Holds | Signed by | Status |
|------|---------|-------|-----------|--------|
| 30003 | `music-library` | Saved songs: `a` pointers to tracks (kind 36787) | the person | live |
| 30003 | `favorite-albums` | Saved releases: `a` pointers to releases (kind 34139 with `["t","album"]`) | the person | live |
| 30003 | `followed-playlists` | Playlists the person follows: `a` pointers to playlists (kind 34139 without `["t","album"]`) | the person | live |
| 34139, no `["t","album"]` | `playlist-` followed by a UUID | One ordered playlist: public and shareable, or private to its author | the person | live |
| 5 | none | Deleting a playlist (NIP-09) | the person | live |

A 34139 that carries `["t","album"]` is a release, never a playlist. Releases are signed by their artist and published only through Wavlake: see [Music](/protocol/music/). The list of channels a person follows (kind 10009) is under [joining, following and leaving](/protocol/channels/#joining-following-and-leaving), and a channel's own catalog set (kind 30004) under [the catalog set](/protocol/channels/#the-catalog-set), on the channels page. Following people (kind 3) is on [Profiles, tips and activity](/protocol/social/).

## Where to read them

Read from `wss://relay.wavlake.com`. Each library set is one addressable event per person, found by author and `d` tag:

```json filter=lists-saved-songs
{ "kinds": [30003], "authors": ["<listener-pubkey>"], "#d": ["music-library"] }
```

```json filter=lists-saved-releases
{ "kinds": [30003], "authors": ["<listener-pubkey>"], "#d": ["favorite-albums"] }
```

```json filter=lists-followed-playlists
{ "kinds": [30003], "authors": ["<listener-pubkey>"], "#d": ["followed-playlists"] }
```

A person's playlists share kind 34139 with releases. Ask for the kind by author, then drop every event that carries `["t","album"]` (a relay filter cannot ask for a tag to be absent):

```json filter=lists-playlists-by-person
{ "kinds": [34139], "authors": ["<listener-pubkey>"] }
```

The relay answers at most 100 events per filter (the `max_limit` in [the relay information document](/protocol/relay/#the-relay-information-document)). For an artist, this filter returns their releases as well as their playlists, so the releases can fill a page and hide the playlists. Page backwards with `until`, as [the relay page](/protocol/relay/#paging) says. The same applies to the deletions filter below.

One playlist, by its address (`34139:<author-pubkey>:<d-tag>`):

```json filter=lists-playlist-by-address
{ "kinds": [34139], "authors": ["<playlist-author-pubkey>"], "#d": ["<playlist-d-tag>"] }
```

Deletions of a playlist, which a reader applies before showing it:

```json filter=lists-playlist-deletions
{ "kinds": [5], "authors": ["<playlist-author-pubkey>"], "#a": ["34139:<playlist-author-pubkey>:<playlist-d-tag>"] }
```

On Wavlake's web app a playlist opens at `https://wavlake.com/playlist/` followed by its `naddr` (NIP-19).

## Library sets (kind 30003)

Each set is a standard NIP-51 bookmark set: addressable, replaced as a whole by a newer event with the same author and `d` tag, and holding one `a` tag per entry.

### Tags

| Tag | Required | Value | Meaning |
|-----|----------|-------|---------|
| `d` | required | `music-library`, `favorite-albums` or `followed-playlists`, exactly | Which set this is. Any other value is not a Wavlake library set. |
| `a` | optional, repeatable | `<kind>:<pubkey>:<d-tag>`, then an optional relay hint | One saved item. `music-library` entries name kind 36787; the other two name kind 34139. Wavlake writes the hint `wss://relay.wavlake.com`. |

`content` is empty when Wavlake creates a set. NIP-51 lets a set carry encrypted private entries in `content`; Wavlake's apps never read them and carry them unchanged on every write. Wavlake writes no `title`, `description`, `image` or `e` tags on these sets, and readers should not expect them.

Order: Wavlake appends a new entry at the end of the tag list and shows the list newest first. An entry appears once; a reader that finds the same pointer twice shows it once. Removing an entry takes out every copy of that pointer, not just one.

### Example

A listener's saved songs, one by each of two artists:

```json example=lists-and-social/library-songs
{
  "kind": 30003,
  "pubkey": "f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "created_at": 1764547200,
  "tags": [
    ["d", "music-library"],
    ["a", "36787:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:3f2b8c1e-7a4d-4e9b-9c21-5d6e7f8a9b01", "wss://relay.wavlake.com"],
    ["a", "36787:c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5:c5d4e3f2-a1b0-4c9d-8e7f-6a5b4c3d2e03", "wss://relay.wavlake.com"]
  ],
  "content": ""
}
```

The other two sets have the same shape: [saved releases](/protocol/examples/lists-and-social/library-releases.json) and [followed playlists](/protocol/examples/lists-and-social/followed-playlists.json). Every example on this site is an unsigned template: it has no `id` or `sig`, so nothing about it verifies until you sign it with your own key.

### Reading a set

- Take the newest event by `created_at` for the author and `d` tag. Relays are not obliged to drop older copies for you.
- Parse each `a` value colon-safe: the kind and the pubkey are the first two fields, and everything after the second colon is the `d` tag, colons included (`36787:<pubkey>:my:track:v2` has the `d` tag `my:track:v2`).
- Keep only entries of the kind the set holds. Leave the rest on the event: another app may have put them there.
- Wavlake's apps show only entries they can find on Wavlake's relay. A song whose release cannot be found is left out of the list; it is not removed from the set. Wavlake's apps also show a saved release that has exactly one track among the saved songs, and every other saved release among the saved albums. That is a display choice; the set itself is never rewritten to match it.

### Writing a set

A set is replaced whole, so every write is a read, a merge and a publish:

1. Read the person's newest copy and wait until the relay has finished answering (its end-of-stored-events). A read that failed, timed out or was refused is not an empty set: do not write.
2. Add or remove the one `a` entry. Keep every other tag exactly as it was, including entries you do not understand and their relay hints, and keep `content` byte for byte.
3. Set `created_at` to the current time, or to one second past the copy you read if that is later, so two changes in the same second are not refused as stale.
4. Publish to `wss://relay.wavlake.com`. Adding an entry that is already there, or removing one that is not, is no change and needs no write.

## Playlists (kind 34139)

A playlist is a kind 34139 event without `["t","album"]`. Unlike a set, it is ordered, it may list one track more than once, and each playlist has its own address that can be shared.

### Tags

| Tag | Required | Value | Meaning |
|-----|----------|-------|---------|
| `d` | required | Wavlake writes `playlist-` followed by a random UUID | The playlist's id. Any value is read. |
| `title` | required | Plain text | The playlist's name. Wavlake's apps do not show a playlist without one. |
| `alt` | optional | `Music playlist: <title>` | NIP-31 fallback text for clients that do not know the kind. Wavlake writes it on a new playlist and keeps it in step with the title. |
| `description` | optional | Plain text | A short description. |
| `image` | optional | An `https` URL | The cover. Without one, Wavlake's apps draw a cover from the first tracks' art. |
| `a` | optional, repeatable | `36787:<pubkey>:<d-tag>`, then an optional relay hint | One track. Tag order is play order. |

On a public playlist `content` is empty. A person can also make a playlist private: see [private playlists](#private-playlists) below.

Rules for the track list:

- **Tag order is the order.** There is no index field. A reader keeps the order of the `a` tags and never sorts them.
- **Repeats are allowed.** The same track may appear at several positions, and each one plays.
- Only `a` tags naming kind 36787 are tracks. Other `a` tags are kept and ignored.
- Wavlake's apps do not show a playlist with more than 500 tracks, and refuse to add a track past that. A private playlist holds at most 250.
- A track that cannot be found, or whose release cannot be found, is counted as unavailable and skipped. The entry stays in the playlist.

### Example

A playlist of four entries; the first track is listed twice:

```json example=lists-and-social/playlist
{
  "kind": 34139,
  "pubkey": "f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "created_at": 1764547200,
  "tags": [
    ["d", "playlist-6b8e2f4a-9c1d-4e7b-8a3f-2d5c6e7f8a90"],
    ["title", "Late Night Drive"],
    ["alt", "Music playlist: Late Night Drive"],
    ["description", "Synths for the road home."],
    ["image", "https://media.example.com/late-night-drive.jpg"],
    ["a", "36787:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:3f2b8c1e-7a4d-4e9b-9c21-5d6e7f8a9b01", "wss://relay.wavlake.com"],
    ["a", "36787:c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5:c5d4e3f2-a1b0-4c9d-8e7f-6a5b4c3d2e03", "wss://relay.wavlake.com"],
    ["a", "36787:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:8a7c6b5d-4e3f-4a2b-8c1d-0e9f8a7b6c02", "wss://relay.wavlake.com"],
    ["a", "36787:79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798:3f2b8c1e-7a4d-4e9b-9c21-5d6e7f8a9b01", "wss://relay.wavlake.com"]
  ],
  "content": ""
}
```

### Writing a playlist

- **Create:** a new `d` tag, a `title`, and the tracks in order. Wavlake's apps start a playlist empty and add tracks after.
- **Change:** read the newest copy (finished, as for a set), change only what the person changed, and keep every other tag in place, including tags another app wrote. Add a track by appending its `a` tag; remove or move one by its position, never by its pointer, so a deliberate repeat is not lost. Stamp `created_at` past the copy you read.
- **Who may write:** only the playlist's author. A playlist with no `h` tag is accepted from any key that signs its own. A playlist that carries an `h` tag is judged as content posted into that channel, and only that channel's publisher may write it; Wavlake's apps never put an `h` on a listener's playlist.

### Private playlists

A person can make a playlist private, and public again. Wavlake writes two shapes only: a fully public playlist, as above, or a fully private one. A private playlist keeps its address, and its only public tags are its `d` and an `alt` of `Private playlist`. Everything else (the title, description, image, every track `a` tag in play order and any other tag) moves into `content`: a JSON list of tags, as NIP-51 writes private items, encrypted with NIP-44 to the author's own key.

```json
{
  "kind": 34139,
  "tags": [
    ["d", "playlist-6b8e2f4a-9c1d-4e7b-8a3f-2d5c6e7f8a90"],
    ["alt", "Private playlist"]
  ],
  "content": "<NIP-44 ciphertext of [[\"title\", \"Late Night Drive\"], [\"a\", \"36787:<pubkey>:<d-tag>\", \"wss://relay.wavlake.com\"]]>"
}
```

- Only the author can read one. Wavlake's apps show a private playlist to its author alone, and leave it out everywhere else, followed-playlist sets included.
- A private playlist holds at most 250 tracks, since encryption makes the event longer and the relay limits an event's size.
- Editing a private playlist changes what is inside `content` and leaves the public tags as they are. Making it public again moves the tags back out and empties `content`, and that is the only write that empties it.
- A playlist from another app that has a public title or tracks and private items too is shown from its public tags, and its `content` is carried unchanged on every write except making it private, which opens the private items and folds them into the new private `content`, after the public ones. A private part encrypted with the older NIP-04 scheme is carried, never opened or converted.

### Deleting a playlist

Send a NIP-09 deletion (kind 5) signed by the playlist's author, naming the playlist by its address, with a `k` tag for the kind:

```json example=lists-and-social/playlist-deletion
{
  "kind": 5,
  "pubkey": "f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "created_at": 1764547200,
  "tags": [
    ["a", "34139:f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9:playlist-6b8e2f4a-9c1d-4e7b-8a3f-2d5c6e7f8a90"],
    ["k", "34139"]
  ],
  "content": ""
}
```

An address deletion covers every version up to its own `created_at`, so stamp it no earlier than the newest version you read: a quick run of edits can put that version slightly ahead of the clock. Wavlake's playlist deletion carries only the `a` and `k` tags, never an `e`. Another app may delete by event id (`e`) instead, as NIP-09 allows; the deletions filter under [where to read them](#where-to-read-them) finds only deletions by address. Before deleting, check that the newest event at the address really is a playlist: a release shares the kind, and deleting its address would take the release down.

## Mistakes clients make

- **Reading every 34139 as a release, or every one as a playlist.** Check for `["t","album"]`, compared exactly (lowercase `album`). With it, the event is a release; without it, a playlist.
- **Trusting the relay's tag filter.** A relay, a cache or a test double may ignore `#t` or `#d`. Check the tags on what comes back.
- **Rebuilding a set or a playlist from what you display.** That deletes entries other apps added, relay hints and private `content`. Merge into the tags you read.
- **Reading one page and stopping.** The relay returns at most 100 events per filter. Page with `until`, above all when asking for a person's 34139 events, where releases and playlists share the results.
- **Writing before the read has finished.** A slow or failed read looks like an empty set, and a write then replaces the person's whole library.
- **Two writes in the same second.** The second one can lose to the first. Stamp each write at least one second past the version it replaces, and send writes one at a time.
- **Sorting or de-duplicating a playlist.** Its order is the person's, and its repeats are deliberate.
- **Splitting a coordinate naively.** `split(':')[2]` cuts a `d` tag that contains a colon. Keep everything after the second colon.
- **Putting `["t","album"]` on a playlist.** It then reads as a release, and the relay refuses releases that do not come through Wavlake. This [refused example](/protocol/examples/lists-and-social/refused-playlist-with-album-topic.json) is answered with `restricted: music on this relay is published through Wavlake. Upload at wavlake.com, or publish with Wavlake's API: https://dev.wavlake.com/guides/publishing-music/`.
- **Showing tracks without a release.** Public lists on Wavlake leave out a track whose release cannot be found.
