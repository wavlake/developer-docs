# Build on Wavlake

Wavlake is a music platform on Nostr. Its catalog is open events on its relay, and its HTTP API publishes music, charges for a play and runs accounts. These docs are for people and the coding agents they work with.

## What the API is for

- **Publish music**: a release and its tracks, with one signed call. [Publishing music](/guides/publishing-music/).
- **Pay for a play**: a paid track answers `402` until the listener pays 1 credit. [Spend contract v1](/protocol/spend-contract-v1/).
- **Listening apps**: everything one needs is documented and open now, from the listener's balance to adding credits by Lightning. [Sign a listener in](/guides/sign-a-listener-in/), then [API reference](/api-reference/).

Uploading and hosting, buying music to keep, earnings and payouts work through Wavlake's own apps today; opening them to other apps is the goal.

Every call open to any app is in the OpenAPI file: [https://stream.wavlake.com/api/v1/openapi.public.json](https://stream.wavlake.com/api/v1/openapi.public.json).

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

## Where a coding agent starts

Fetch [/llms.txt](/llms.txt) first. It lists the protocol pages first, then every other page, then the data files. Read [/protocol.md](/protocol.md) next. It says what Wavlake publishes, where to read it and the order to read the other protocol pages in. The event kinds, the ready-to-send queries and the example events are also data: [/protocol/kinds.json](/protocol/kinds.json), [/protocol/filters.json](/protocol/filters.json) and [/protocol/examples.json](/protocol/examples.json).

## Sections

- [Quickstart](/quickstart/): Fetch a track from the relay and play it, in three steps.
- [Protocol](/protocol/): The events Wavlake publishes and how to read them.
- [Concepts](/concepts/): Keys, the catalog, credits, paid plays, purchases and tips, in a few lines each.
- [API reference](/api-reference/): What Wavlake's HTTP API does, how to sign a request, and the OpenAPI file.
- [Agents and MCP](/agents-and-mcp/): How a coding agent reads this site and works with Wavlake.
- [Changelog](/changelog/): What changed on this site.

## Files

- [/llms.txt](/llms.txt): a list of every page
- [/llms-full.txt](/llms-full.txt): every page in one file
- [/pages.json](/pages.json): every page and heading, as data
- [/quickstart.md](/quickstart.md): any page, with .md on the end
- [OpenAPI file](https://stream.wavlake.com/api/v1/openapi.public.json): every API call open to any app

## Get help

Questions, or something wrong or missing: write to [support@wavlake.com](mailto:support@wavlake.com). A coding agent can also send a report with one call and no key: [Telling Wavlake something is wrong](/protocol/guide/#14-telling-wavlake-something-is-wrong).
