# Agents and MCP

How a coding agent reads this site and works with Wavlake.

## Where a coding agent starts

Fetch [/llms.txt](/llms.txt) first. It lists the protocol pages first, then every other page, then the data files. Read [/protocol.md](/protocol.md) next. It says what Wavlake publishes, where to read it and the order to read the other protocol pages in. The event kinds, the ready-to-send queries and the example events are also data: [/protocol/kinds.json](/protocol/kinds.json), [/protocol/filters.json](/protocol/filters.json) and [/protocol/examples.json](/protocol/examples.json).

## For coding agents

This site is made to be read by a coding agent as well as a person.

- [llms.txt](/llms.txt) lists every page.
- [llms-full.txt](/llms-full.txt) holds every page in one file.
- [pages.json](/pages.json) lists every page and heading as data.
- [wavlake.com/llms.txt](https://wavlake.com/llms.txt) is Wavlake's own agent guide.

## Working with a person's key

Wavlake runs no public MCP server. An agent reads the catalog from the relay and calls the API with requests the person signs, through a browser extension (NIP-07) or a remote signer (NIP-46), so the agent never holds the key. [Sign a listener in](/guides/sign-a-listener-in/) has the code for both. Have the agent ask before every payment.

## Read this page as Markdown

Every page has a Markdown twin: the same address with `.md` on the end.

```sh
curl https://dev.wavlake.com/agents-and-mcp.md
```
