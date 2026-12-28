# Quickstart

Fetch a track from the relay and play it, in three steps.

## Fetch a track in 3 steps

Wavlake's catalog is public Nostr events on `wss://relay.wavlake.com`. Reading it needs no account and no key. A track is kind 36787; a release is kind 34139 with `["t","album"]`.

1. **Ask the relay for tracks.** With [nak](https://github.com/fiatjaf/nak), in a terminal:

```sh
nak req -k 36787 -l 5 wss://relay.wavlake.com
```

In a script or an agent's shell, where standard input is not a terminal, nak reads the filter from standard input instead, so pipe it in:

```sh
echo '{"kinds":[36787],"#t":["music"],"limit":5}' | nak req wss://relay.wavlake.com
```

Or open a websocket to `wss://relay.wavlake.com` and send this. The relay answers with one `EVENT` message per track, then `EOSE`:

```json
["REQ","t1",{"kinds":[36787],"#t":["music"],"limit":5}]
```

2. **Read the tags.** `title`, `artist`, `url` and `audio` are in the event's `tags`. `image` is the cover art, `duration` is in seconds, and the `a` tag names the release the track is on.

3. **Play it.** `GET` the `url` to play the track: the whole song when it is free, a free preview (`?preview=true`) when it is paid. `GET` the `audio` address for the whole song. An answer of `402 PAYMENT_REQUIRED` means the play has to be paid for: [Spend contract v1](/protocol/spend-contract-v1/) shows how a listener pays 1 credit and plays.

All three steps in a shell, with `nak`, `jq` and `curl`:

```sh
echo '{"kinds":[36787],"#t":["music"],"limit":1}' | nak req wss://relay.wavlake.com > track.json
jq -r '.tags[] | select(.[0] == "title" or .[0] == "artist" or .[0] == "url" or .[0] == "audio") | "\(.[0]): \(.[1])"' track.json
curl -s -o preview.mp3 -w '%{http_code} %{content_type}\n' "$(jq -r '.tags[] | select(.[0] == "url") | .[1]' track.json)"
curl -s -o full-song -w '%{http_code} %{content_type}\n' "$(jq -r '.tags[] | select(.[0] == "audio") | .[1]' track.json)"
```

The first `curl` prints `200` or `206` and `audio/mpeg`. The second prints `200 audio/mpeg` for a free track, or `402 application/json; charset=utf-8` for a paid one, and `full-song` then holds the payment challenge.

### Releases

Releases work the same way:

```sh
nak req -k 34139 -t t=album -l 5 wss://relay.wavlake.com
echo '{"kinds":[34139],"#t":["album"],"limit":5}' | nak req wss://relay.wavlake.com
```

```json
["REQ","r1",{"kinds":[34139],"#t":["album"],"limit":5}]
```

A release lists its tracks in order, one `a` tag each: `36787:<pubkey>:<d-tag>`. Fetch them with `{"kinds":[36787],"authors":["<pubkey>"],"#d":["<d-tag>"]}`. Split the coordinate at its first two colons only, because a d-tag can hold a colon. A kind 34139 without `["t","album"]` is a listener's playlist, not a release.

The relay answers at most 100 events for one filter in a request. To read more, ask again with `until` set to the oldest `created_at` you have.

It answers newest first by `created_at`, which is when the event was signed, not when the music came out: an edit moves an old release to the top. For new music, sort by the `released` tag, a date (`YYYY-MM-DD`) or a year alone.

## Find a free track

Most tracks are paid, and the newest ones can all be. The relay can't filter on `access_mode`, so read more tracks than you need and keep the ones that say `free`. With `nak`, `jq` and `curl`:

```sh
echo '{"kinds":[36787],"#t":["music"]}' | nak req --paginate -l 500 wss://relay.wavlake.com | jq -c 'select(.tags | any(. == ["access_mode","free"]))' > free.jsonl
curl -s -o free-song.mp3 -w '%{http_code} %{content_type}
' "$(head -n 1 free.jsonl | jq -r '.tags[] | select(.[0] == "audio") | .[1]')"
```

The first command reads 500 tracks, a page at a time, and keeps the free ones. The second downloads the first of them and prints `200 audio/mpeg`. `access_mode` is a hint: the answer to the audio request decides.

## Sign a request

Reading the catalog needs no key. Paying for a play, publishing and account calls do: each request carries a NIP-98 event signed by the person's key, in an `Authorization: Nostr <base64>` header. [Build a client on Wavlake](/protocol/guide/#4-signing-requests-nip-98) gives the exact rules, and [Sign a listener in](/guides/sign-a-listener-in/) shows how to reach the key.

## Where to go next

- [Sign a listener in](/guides/sign-a-listener-in/): with a browser extension, a remote signer or a new key.
- [Spend contract v1](/protocol/spend-contract-v1/): play a paid track with the listener's own key.
- [Publishing music](/guides/publishing-music/): publish a release and its tracks with one signed call.
- [API reference](/api-reference/): the other calls open to any app, and the OpenAPI file.
- [Every kind Wavlake uses](/protocol/kinds/), also as data in [/protocol/kinds.json](/protocol/kinds.json).

## Get help

Questions, or something wrong or missing: write to [support@wavlake.com](mailto:support@wavlake.com). A coding agent can also send a report with one call and no key: [Telling Wavlake something is wrong](/protocol/guide/#14-telling-wavlake-something-is-wrong).

## Read this page as Markdown

Every page has a Markdown twin: the same address with `.md` on the end.

```sh
curl https://dev.wavlake.com/quickstart.md
```
