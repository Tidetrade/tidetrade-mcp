# TideTrade MCP server

The public record of the [TideTrade](https://tidetrade.app) MCP server: what it serves, how to connect, and the files directories ask for. The server itself is hosted; there is nothing to install.

```
https://tidetrade.app/mcp
```

Streamable HTTP, stateless, no key, read-only, from any origin, 120 requests a minute per address. Documentation: <https://tidetrade.app/docs/api#mcp>. For developers and coding agents, with code: <https://tidetrade.app/build>. Examples: <https://github.com/Tidetrade/tidetrade-examples>.

TideTrade reports the mechanical state of one published trend rule, Supertrend(10, 3) read on completed daily and weekly candles, for 140 crypto assets, with every flip on a public, hashed ledger. **Decision support, not financial advice.** A state is the reading of one rule on one candle; it forecasts nothing.

## Connect

| Client | Setup |
| --- | --- |
| Claude Code | `claude mcp add --transport http tidetrade https://tidetrade.app/mcp` |
| Claude | Settings → Connectors → Add custom connector: name TideTrade, URL `https://tidetrade.app/mcp`, no sign-in step |
| ChatGPT | Settings → Apps and Connectors → developer mode → create a connector with that URL and no authentication |
| Cursor | `{ "mcpServers": { "tidetrade": { "type": "http", "url": "https://tidetrade.app/mcp" } } }` in `.cursor/mcp.json` |
| Windsurf | `{ "mcpServers": { "tidetrade": { "serverUrl": "https://tidetrade.app/mcp" } } }` in `~/.codeium/windsurf/mcp_config.json` |
| Codex | `codex mcp add tidetrade --url https://tidetrade.app/mcp` |
| VS Code | `code --add-mcp '{"name":"tidetrade","type":"http","url":"https://tidetrade.app/mcp"}'` |
| Gemini CLI | `gemini extensions install https://github.com/Tidetrade/tidetrade-mcp` (the extension in [`gemini-extension.json`](gemini-extension.json)) |

## Tools

Ten, every one read-only; the full schemas are in [`tools.json`](tools.json), captured from `tools/list`.

| Tool | Answers |
| --- | --- |
| `snapshot` | Today's tide on every asset: breadth, the Core 30, the flips on the newest candle, one row per asset with band, direction, close, the line, the room to it and the last flip. Filters by band, tier and class; daily or weekly. |
| `breadth` | How many assets are above their line, on the newest candle and candle by candle over the last 90 at most. |
| `asset` | One asset by id, symbol or name: its state on the last daily and weekly candle, its record of round trips, its flips. |
| `holdings` | A list of symbols someone holds, with optional weights: each one's state, the share tide out by count and by weight, the ones not tracked. No address, nothing stored. |
| `verify` | A claim about a state or a flip, confirmed, refuted or not recorded against the hashed ledger. |
| `venues` | Whether Binance and HyperLiquid read the same direction as the ledger on the newest candle, for the market or one asset, with the assets where they differed. |
| `report` | One Sunday Tide Report from the archive, the latest without a week. |
| `rule` | The published rule manifest, hashed. |
| `search`, `fetch` | The generic pair ChatGPT's research mode and similar clients use. |

Four prompts a client shows in its menu, in [`prompts.json`](prompts.json): `check_holdings`, `what_flipped`, `is_in_uptrend`, `verify_claim`.

## Try it from the shell

```bash
curl -s https://tidetrade.app/mcp -H 'content-type: application/json' -H 'accept: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"asset","arguments":{"id":"btc"}}}' | jq -r '.result.structuredContent.summary'
```

```bash
curl -s https://tidetrade.app/mcp -H 'content-type: application/json' -H 'accept: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"holdings","arguments":{"symbols":["BTC","ETH","SOL"],"weights":[50,30,20]}}}' | jq -r '.result.structuredContent.summary'
```

Every answer carries a `summary` sentence, the structured fields, the URLs of the same data on the site, and the notice: decision support, not financial advice.

## What the server keeps

Nothing about you. There is no account and no key. A call is counted as one usage event with the tool's name and, for `holdings`, how many symbols were sent and whether weights came with them; never the symbols, the weights or any argument. The privacy notice is at <https://tidetrade.app/privacy>.

## Records for directories

| File | What |
| --- | --- |
| [`server.json`](server.json) | The record in the official MCP Registry, namespace `app.tidetrade` (`registry.modelcontextprotocol.io/v0/servers?search=tidetrade`) |
| [`tools.json`](tools.json), [`prompts.json`](prompts.json), [`initialize.json`](initialize.json) | The server's own answers to `tools/list`, `prompts/list` and `initialize`, captured on the date in the commit |
| [`docker-mcp-registry/`](docker-mcp-registry/) | The entry prepared for Docker's MCP registry (remote server) |

Listed at: the [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=tidetrade), [Glama](https://glama.ai/mcp/connectors/app.tidetrade/tidetrade), [Not Human Search](https://nothumansearch.com), [API Tracker](https://apitracker.io), and the x402 directories named on <https://tidetrade.app/agents>.

## Why the code is not here

The server is a few hundred lines inside the TideTrade application, which is private because it also holds the rule's production run and the ledger. This repository is the public, versioned record of what the hosted server speaks, so a directory, a reviewer or an agent can read it without a call. Issues about the server are welcome here.

## Licence

The files in this repository are under the MIT licence. Use of the data the server returns is under the TideTrade [terms](https://tidetrade.app/terms); the [disclaimer](https://tidetrade.app/disclaimer) applies to everything it says.
