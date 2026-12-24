# API reference

What Wavlake's HTTP API does, how to sign a request, and the OpenAPI file.

Wavlake's HTTP API is at `https://stream.wavlake.com/api/v1`. It uploads and hosts audio, publishes music, charges for a play, sells music to keep and runs accounts. The catalog itself (tracks, releases, channels) is not served here: read it from the relay, as the [quickstart](/quickstart/) shows.

## The OpenAPI file

Every call, with its parameters and answers, is in one OpenAPI 3 file: [https://stream.wavlake.com/api/v1/openapi.json](https://stream.wavlake.com/api/v1/openapi.json). `GET https://stream.wavlake.com/api/v1` answers with the API version and the addresses of these docs.

## The main calls

| You want to | Call |
| --- | --- |
| Play a track | `GET /api/v1/audio/{dtag}`: the full file, or `402` until the play is paid |
| Pay for a play | `POST /api/v1/audio/{dtag}/pay`: takes 1 credit from the listener's balance |
| Count a free play | `POST /api/v1/audio/{dtag}/confirm`, after 30 seconds heard |
| Read a listener's balance | `GET /api/v1/listener/balance` |
| Publish a release and its tracks | `POST /api/v1/music/publish` |
| Add credits by Lightning | `POST /api/v1/listener/topup/lightning`: answers an invoice, and the credits arrive when it is paid |
| Read the signed-in account | `GET /api/v1/users/me` |

`{dtag}` is the track's `d` tag; the `audio` tag on a track already holds the full address, under `/v1/audio/`. Both `/v1` and `/api/v1` answer, so add `/pay` or `/confirm` to that address as given. [Spend contract v1](/protocol/spend-contract-v1/) covers the three audio calls and the Lightning top-up, and [Publishing music](/guides/publishing-music/) covers publishing. Card top-ups, cashing out and changing an account happen in Wavlake's apps.

## Signing a request

A protected call takes `Authorization: Nostr <base64 of a signed event>`, as NIP-98 describes: empty `content`, a `u` tag with the full address, a `method` tag, a `payload` tag with the SHA-256 of the body, and a `created_at` within 60 seconds of the server's clock. Sign a new event for every attempt. [Build a client on Wavlake](/protocol/guide/#4-signing-requests-nip-98) has the details, and [Sign a listener in](/guides/sign-a-listener-in/) covers where the signature comes from.

## Answers and errors

Every JSON answer has the same shape: `{"success": true, "data": …}`, or `{"success": false, "error": "…", "errorCode": "…"}` with a code to branch on. [Responses and errors](/protocol/guide/#9-responses-and-errors) lists them.

## What to build against

Everything a listening app needs is documented on this site and open to any app now: reading the catalog from the relay, playing, paying for a play, counting a free play, adding credits by Lightning and reading the balance. So is publishing music an artist uploaded on Wavlake. Uploading and hosting audio, buying music to keep, earnings and payouts work through Wavlake's own apps today; opening them to other apps is the goal. The OpenAPI file also lists those calls and others only Wavlake's own apps use, such as payment webhooks and store tools: build against the calls on this page and in the protocol pages.

There is no published SDK yet. The samples on this site use [nostr-tools](https://github.com/nbd-wtf/nostr-tools) and `fetch`.

## Get help

Questions, or something wrong or missing: write to [support@wavlake.com](mailto:support@wavlake.com). A coding agent can also send a report with one call and no key: [Telling Wavlake something is wrong](/protocol/guide/#14-telling-wavlake-something-is-wrong).

## Read this page as Markdown

Every page has a Markdown twin: the same address with `.md` on the end.

```sh
curl https://dev.wavlake.com/api-reference.md
```
