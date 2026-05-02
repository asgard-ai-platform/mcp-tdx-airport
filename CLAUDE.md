# CLAUDE.md

Project guidance for Claude Code when working in this repository.

## Project

`mcp-tdx-airport` — Air and maritime transportation — airport flight info (arrivals, departures, status, baggage), shipping schedules and routes. 26 tools.

## Tool count

26 tools across modules: aviation_tools, ship_tools

## Run

```bash
python mcp_server.py
```

## Test

```bash
# 1. Unit: verify all tools load (no credentials needed)
python tests/test_all_tools.py

# 2. E2E: communicate via MCP stdio protocol (requires credentials)
TDX_CLIENT_ID=xxx TDX_CLIENT_SECRET=yyy pytest tests/test_e2e.py -v
```

## Auth

OAuth2 Client Credentials → Bearer Token, managed in `config/settings.py`.
Set `TDX_CLIENT_ID` and `TDX_CLIENT_SECRET` environment variables.

## Architecture

- `app.py` — FastMCP singleton (name = `mcp-tdx-airport`)
- `mcp_server.py` — stdio entry point, imports tool modules to trigger `@mcp.tool` registration
- `config/settings.py` — Token cache, base URLs (basic/advanced/premium/historical/tourism/cwa/maas), city codes
- `tools/base_tool.py` — `api_get`, `api_post`, `api_graphql` with retry + OData params
- `tools/<module>.py` — `@mcp.tool` decorated functions

## Sibling MCPs

This repo is one of seven scenario-focused TDX MCPs split from the original monolith. See README "See Also" section.
