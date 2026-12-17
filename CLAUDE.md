# mcp-hub: rules for AI agents and developers

Public documentation and MCP Registry entry for the hosted TradeGlot MCP server (`https://mcp.tradeglot.com/mcp`). No server code lives here.

## Commands

| Task                        | Command                                                                         |
| --------------------------- | ------------------------------------------------------------------------------- |
| Check before reporting done | `python3 scripts/check_repo_hygiene.py && python3 scripts/check_public.py`      |
| Validate the registry entry | `mcp-publisher validate`                                                        |
| Publish a new version       | bump `version` in `server.json`, merge, run the `publish-mcp-registry` workflow |

## Rules

- Never add server code, keys or internal records; this repository is public.
- Never name a data partner; partner tools are described generically (`check_public.py` enforces it).
- Never document a tool that places, changes or cancels orders, deploys, or moves funds.
- When the server's tool list changes, update the Tools table in the same week.
- Docs and commits in US English.
