<div align="center">

# TradeGlot MCP

**One hosted MCP server for TradeGlot: Glot code tools and the market analytics you link, behind your TradeGlot account. It never trades.**

[![Status](https://img.shields.io/badge/status-beta-lightgrey)](#status)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.tradeglot%2Fmcp--hub-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.tradeglot/mcp-hub)
[![Part of TradeGlot](https://img.shields.io/badge/part%20of-TradeGlot-0b1f3a)](https://github.com/tradeglot)

[tradeglot.com](https://tradeglot.com) · [Glot MCP (no sign-in)](https://github.com/tradeglot/glot-mcp) · [All repositories](https://github.com/tradeglot)

</div>

This repository documents the hosted TradeGlot MCP server. It holds the documentation and the MCP Registry entry only; the server itself is run by TradeGlot.

<a id="status"></a>

> **Status: beta.** The server and its tools may change. Trading involves risk of loss; nothing here is investment advice.

## Connect

Endpoint: `https://mcp.tradeglot.com/mcp` (Streamable HTTP). Your client opens a TradeGlot sign-in page the first time (OAuth 2.1); no API key to copy.

Claude Code:

```bash
claude mcp add --transport http tradeglot https://mcp.tradeglot.com/mcp
```

Claude (web and desktop): Settings › Connectors › Add custom connector, URL `https://mcp.tradeglot.com/mcp`.

Cursor, VS Code and other clients with a JSON config:

```json
{
  "mcpServers": {
    "tradeglot": { "type": "http", "url": "https://mcp.tradeglot.com/mcp" }
  }
}
```

## Tools

| Tool                 | Does                                                                                         |
| -------------------- | -------------------------------------------------------------------------------------------- |
| `glot_compile_check` | Check Glot source and return diagnostics with `GLT-` codes                                   |
| `glot_convert_code`  | Convert Pine Script v4/v5/v6 to Glot, with a conversion report                               |
| `glot_run_tests`     | Run the `test` blocks of Glot source                                                         |
| Partner analytics    | Read-only market analytics from a data partner, shown only after you link it in your account |

Partner tools are labeled as third-party analytics, are not advice, and count against your plan with that partner.

## What it will not do

- No tool places, changes, confirms or cancels an order, deploys a strategy, or moves funds.
- A language model is never in the tick-level decision loop.
- Future account tools will act only within the level you grant per account (read, draft, approve each order, signed mandate), checked by TradeGlot outside the model.

## Without an account

For the code tools only, without signing in, use [Glot MCP](https://github.com/tradeglot/glot-mcp) at `https://studio-preview.tradeglot.com/api/mcp`.

## Privacy

Calls are logged without their arguments (tool name, result, time). Source you send is processed to answer the call. Do not send code you are not allowed to share.

## This repository

| Path                                                                                       | Content                                                            |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| [`server.json`](server.json)                                                               | Entry in the official MCP Registry (`io.github.tradeglot/mcp-hub`) |
| [`.github/workflows/publish-mcp-registry.yml`](.github/workflows/publish-mcp-registry.yml) | Publishes `server.json`; run by hand                               |

Security reports: [SECURITY.md](SECURITY.md). Names and logos: [TRADEMARKS.md](TRADEMARKS.md). License: Apache 2.0.
