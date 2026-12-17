# Concepts

Keys, the catalog, credits, paid plays, purchases and tips, in a few lines each.

## A key is an account

A person is a Nostr key. The same key signs their profile, their playlists and, for an artist, their music, and it signs every API request that spends or publishes. Wavlake never holds a person's key.

## The catalog is open

Tracks (kind 36787), releases (kind 34139 with `["t","album"]`), playlists and channels are signed events on `wss://relay.wavlake.com`. Any app can read them; [Protocol](/protocol/) says how. A private playlist is the exception: its songs and title are encrypted to its owner's key. A channel is a plain NIP-29 group on the relay. A release is the authority for its track list.

## Credits and paid plays

A track is free or costs 1 credit, which is $0.01. Listeners pay from a balance of credits, prepaid in US dollars: by card in the Wavlake app, or by Lightning invoice from any app through the API. Once a listener has spent $10 on plays in a month, the rest of that month plays free. A $10 monthly membership plays at the same price, paid after 30 seconds of listening instead of before. An unpaid request for a paid track's full audio answers `402`; [Spend contract v1](/protocol/spend-contract-v1/) is the whole contract.

## Buying music to keep

An artist can set a price for a track or a release. A buyer pays by card, Lightning or credits in Wavlake's apps, and then plays it free and downloads it.

## Tips

A tip is a Lightning zap (NIP-57) to the address in the artist's profile (`lud16`). It goes to the Lightning address the artist set, and Wavlake takes no cut. Trust a zap receipt only from the key the address's own pay endpoint names (`nostrPubkey` in its LNURL answer).

## How artists are paid

Wavlake keeps 10 % of what a play earns and the artist gets the rest. An artist pays to host a release when it is published, and cashes out to a bank or over Lightning, in Wavlake's apps.

## What the API is for

What is not an open event goes through the HTTP API. Everything a listening app needs is documented and open to any app now: playing, paying for a play, counting a free play and the listener's balance. So is publishing music an artist uploaded on Wavlake. Uploading and hosting audio, buying music to keep, earnings and payouts work through Wavlake's own apps today; opening them to other apps is the goal. [API reference](/api-reference/) lists the main calls.

## Read this page as Markdown

Every page has a Markdown twin: the same address with `.md` on the end.

```sh
curl https://dev.wavlake.com/concepts.md
```
