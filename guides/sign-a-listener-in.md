# Sign a listener in

How an app gets a listener's key to sign its requests: a browser extension, a remote signer or a new key, and what to tell someone who already has a Wavlake account.

A listener is a Nostr key. Your app signs them in by asking whatever holds that key to sign your requests. Credits, purchases and play history belong to the key, so the same key has the same credits in every app.

| The listener has | Do this |
| --- | --- |
| A browser extension that holds their key | [Ask the extension](#browser-extension-nip-07) |
| A signer app that holds their key | [Connect to it](#remote-signer-nip-46) |
| A Wavlake account, and signs in there with a passkey | [They put their key in a signer first](#someone-who-already-has-a-wavlake-account) |
| No key | [Make one](#a-new-key) |

Never ask anyone to paste their secret key (`nsec1…`) into your app. Whoever has it can act as its owner, on Wavlake and in every other Nostr app.

## Sign a request with any signer

Each way below ends in a `signer` with two methods, `getPublicKey()` and `signEvent(event)`. This is all a signed `GET` needs:

```js
async function signedGet(signer, url) {
  const event = await signer.signEvent({
    kind: 27235,
    created_at: Math.floor(Date.now() / 1000),
    tags: [["u", url], ["method", "GET"]],
    content: "",
  });
  return fetch(url, { headers: { Authorization: "Nostr " + btoa(JSON.stringify(event)) } });
}

// The listener is signed in when this answers 200. A key Wavlake has never seen has 0 credits.
async function readBalance(signer) {
  const res = await signedGet(signer, "https://stream.wavlake.com/api/v1/listener/balance");
  if (!res.ok) throw new Error(`Wavlake answered ${res.status}`);
  return (await res.json()).data.balance_credits;
}
```

A `POST` also needs a `payload` tag and a new event for every attempt: use `nip98` from [Signing requests](/protocol/guide/#4-signing-requests-nip-98), with `await signer.signEvent(…)` in place of `finalizeEvent(…, secretKey)`. The signature is good for 60 seconds from `created_at`. If the listener takes longer to approve it, sign again.

## Browser extension (NIP-07)

An extension puts `window.nostr` on the page, sometimes a moment after it loads, so look for it when the listener presses your button:

```js
async function connectExtension() {
  if (!window.nostr) throw new Error("No extension found");
  const pubkey = await window.nostr.getPublicKey(); // the extension asks the listener
  return { signer: window.nostr, pubkey };
}
```

A listener can switch keys in the extension at any time. Compare the `pubkey` of each signed event with the one you connected, and sign them in again when it differs.

## Remote signer (NIP-46)

A remote signer is an app, often on a phone, that keeps the key and answers signing requests over a relay. Either the listener pastes a `bunker://` address from it, or your app shows a QR code for it to scan. With [nostr-tools](https://github.com/nbd-wtf/nostr-tools) (`npm install nostr-tools`):

```js
import { generateSecretKey, getPublicKey } from "nostr-tools";
import { BunkerSigner, createNostrConnectURI, parseBunkerInput } from "nostr-tools/nip46";

// Your app's own key for this connection, never the listener's.
const appKey = generateSecretKey();

// showLink(url): some signers answer with a page where the listener approves.
async function connectAddress(address, showLink) {
  const pointer = await parseBunkerInput(address);
  if (!pointer) throw new Error("Not a remote signer address");
  const signer = BunkerSigner.fromBunker(appKey, pointer, { onauth: showLink, timeout: 120_000 });
  await signer.connect();
  return { signer, pubkey: await signer.getPublicKey() };
}

async function connectQrCode(relays, showQrCode, showLink) {
  const uri = createNostrConnectURI({
    clientPubkey: getPublicKey(appKey),
    relays,
    secret: crypto.randomUUID(),
    perms: ["sign_event:27235"],
    name: "My player",
  });
  showQrCode(uri);
  const signer = await BunkerSigner.fromURI(appKey, uri, { onauth: showLink, timeout: 120_000 }, 120_000);
  return { signer, pubkey: await signer.getPublicKey() };
}
```

- **Relays.** `wss://relay.wavlake.com` carries these messages and stores none of them. Offer a second relay as well, in case one is down.
- **Permissions.** Name each kind your app signs, as `sign_event:27235` does. A paid play takes three signatures, so a listener who has to approve each one will give up. The permission also lets your app spend credits without asking, so show what a play costs.
- **Links.** Open the `showLink` address only when the listener presses it, and only when it starts with `https://`.
- **Coming back.** Keep `appKey` and `signer.bp`. `BunkerSigner.fromBunker(appKey, bp)` picks the connection up again, with no `connect()`.

## Someone who already has a Wavlake account

Most people sign in to wavlake.com with a passkey, and the passkey makes their key. Browsers let only `https://wavlake.com` use it, so your app can't. Don't make them a new key either: it would start with 0 credits. Ask them to put the key they have in a signer:

1. On wavlake.com, they open their profile, then **Advanced**, and find **Sign-in key**.
2. They press **Show sign-in key**, then **Copy**, and paste it into a browser extension or a signer app. **Download a backup file** gives the same key locked with a password (NIP-49, `ncryptsec1…`), for a signer that opens one.
3. They connect that extension or signer to your app.

They can go on using the passkey on wavlake.com: it is the same key, with the same credits. If the card says a browser extension or a remote signer keeps the key, they already have what your app needs.

## A new key

A key works the moment you make it. It needs no account to add credits by Lightning and pay for plays:

```js
import { finalizeEvent, generateSecretKey, getPublicKey } from "nostr-tools";
import { encrypt } from "nostr-tools/nip49";

function makeKey(password) {
  const secretKey = generateSecretKey(); // keep it on this device
  const pubkey = getPublicKey(secretKey);
  const signer = {
    getPublicKey: async () => pubkey,
    signEvent: async (event) => finalizeEvent(event, secretKey),
  };
  return { signer, pubkey, secretKey, backup: encrypt(secretKey, password) }; // "ncryptsec1…"
}
```

Give the listener the backup before they add credits. A lost key can't be replaced, and its credits stay with it. The key also works on wavlake.com, under **Other ways to sign in**: **Sign-in key** takes the key itself, and **Backup file** takes the `ncryptsec1…` text in a file, with its password.

## What another app can't do yet

- Offer a "Sign in with Wavlake" button. There is none, and no OAuth and no API key.
- Use a Wavlake passkey.
- Open a Wavlake account for someone, sell credits by card or start the monthly plan. Send the listener to `https://wavlake.com`; [credits bought there](/protocol/guide/#adding-credits) are on their key in your app too.

## Read this page as Markdown

Every page has a Markdown twin: the same address with `.md` on the end.

```sh
curl https://dev.wavlake.com/guides/sign-a-listener-in.md
```
