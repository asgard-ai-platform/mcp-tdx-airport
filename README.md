# MCP TDX Airport

[![PyPI version](https://img.shields.io/pypi/v/mcp-tdx-airport)](https://pypi.org/project/mcp-tdx-airport/)
[![Python versions](https://img.shields.io/pypi/pyversions/mcp-tdx-airport)](https://pypi.org/project/mcp-tdx-airport/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/asgard-ai-platform/mcp-tdx-airport)](https://github.com/asgard-ai-platform/mcp-tdx-airport/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/asgard-ai-platform/mcp-tdx-airport)](https://github.com/asgard-ai-platform/mcp-tdx-airport/issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/asgard-ai-platform/mcp-tdx-airport)](https://github.com/asgard-ai-platform/mcp-tdx-airport/commits/main)
[![MCP](https://img.shields.io/badge/MCP-compatible-blue)](https://modelcontextprotocol.io/)
[![GitHub release](https://img.shields.io/github/v/release/asgard-ai-platform/mcp-tdx-airport)](https://github.com/asgard-ai-platform/mcp-tdx-airport/releases)
[![Publish to PyPI](https://github.com/asgard-ai-platform/mcp-tdx-airport/actions/workflows/publish.yml/badge.svg)](https://github.com/asgard-ai-platform/mcp-tdx-airport/actions/workflows/publish.yml)

[繁體中文](README.zh-TW.md)

MCP Server for [TDX (Transport Data eXchange, 運輸資料流通服務平臺)](https://tdx.transportdata.tw/) — **Air & Maritime Transport**.

Air and maritime transportation — airport flight info (arrivals, departures, status, baggage), shipping schedules and routes. 26 tools.

Part of the [Asgard AI Platform](https://github.com/asgard-ai-platform) open-source ecosystem.

## What This Does

- **26 tools** exposed over MCP (stdio) that wrap the TDX (Transport Data eXchange) API
- Authenticates to TDX with OAuth2 client credentials (`TDX_CLIENT_ID` / `TDX_CLIENT_SECRET`)

### Use Cases

- **Flight status** — `查航班狀態`
- **Airport pickup info** — `接機資訊`
- **Outlying island ferry schedule** — `離島船班`

## Quick Start

### Install

```bash
pip install git+https://github.com/asgard-ai-platform/mcp-tdx-airport.git
```

Or clone and install locally:

```bash
git clone https://github.com/asgard-ai-platform/mcp-tdx-airport.git
cd mcp-tdx-airport
uv venv && source .venv/bin/activate
uv pip install -e .
```

### Configure

1. Register at [TDX Portal](https://tdx.transportdata.tw/register)
2. Go to **會員中心 → API 金鑰** to obtain your `Client ID` / `Client Secret`
3. Set environment variables:

```bash
cp .env.example .env
# Edit .env:
# TDX_CLIENT_ID=your_client_id
# TDX_CLIENT_SECRET=your_client_secret
```

### Run

```bash
python mcp_server.py
```

### Use with Claude Code

After installing, register the server with the entry point `mcp-tdx-airport`:

```bash
claude mcp add --transport stdio tdx-airport -e TDX_CLIENT_ID=your_client_id -e TDX_CLIENT_SECRET=your_client_secret -- mcp-tdx-airport
```

### Use with Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "tdx-airport": {
      "command": "uvx",
      "args": ["--from", "git+https://github.com/asgard-ai-platform/mcp-tdx-airport.git", "mcp-tdx-airport"],
      "env": {
        "TDX_CLIENT_ID": "your_client_id",
        "TDX_CLIENT_SECRET": "your_client_secret"
      }
    }
  }
}
```

## Tools (26)

This server exposes **26 tools** across the Air & Maritime Transport domain.

Run the server and use `tools/list` MCP method to enumerate them, or see [`mcp_server.py`](mcp_server.py) for the imported modules.

### Aviation (10)

| Tool | Description |
|------|-------------|
| `get_air_fids` | 取得航班即時看板(FIDS)。必須指定 airport_id（機場IATA代碼）與 direction（departure/arrival）。 |
| `get_air_route` | 取得航空航線資料。scope 參數可傳 'domestic'/'international' 用於說明，實際以 filter_expr 過濾。 |
| `get_air_shape` | 取得航空航線線型。 |
| `get_air_general_schedule` | 取得航空定期班表。 |
| `get_air_daily_schedule` | 取得航空每日班表。 |
| `get_air_airline` | 取得航空公司資料。 |
| `get_air_airport` | 取得機場資料。 |
| `get_air_authority` | 取得航空業管機關。 |
| `get_air_od_daily_demand` | 取得航空OD每日運量。 |
| `get_air_news` | 取得航空最新消息。 |

### Ship (16)

| Tool | Description |
|------|-------------|
| `get_ship_route` | 取得航運路線。 |
| `get_ship_stop` | 取得航運站牌。支援附近查詢。 |
| `get_ship_stop_of_route` | 取得航運路線站序。 |
| `get_ship_schedule` | 取得航運班表。 |
| `get_ship_shape` | 取得航運路線線型。 |
| `get_ship_operator` | 取得航運營運業者。 |
| `get_ship_news` | 取得航運最新消息。 |
| `get_ship_alert` | 取得航運通阻資訊。 |
| `get_ship_daily_timetable` | 取得航運每日時刻表。 |
| `get_ship_daily_stop_timetable` | 取得航運每日站別時刻表。 |
| `get_ship_realtime_near_stop` | 取得航運即時靠離站動態。 |
| `get_ship_estimated_time` | 取得航運預估到站時間。 |
| `get_ship_vehicle` | 取得航運船舶車輛資料。 |
| `get_ship_authority` | 取得航運業管機關。 |
| `get_ocean_condition` | 取得海運海象資料。 |
| `get_ship_port` | 取得航運港口資料。 |

## Testing

```bash
# E2E smoke test (requires real TDX credentials)
TDX_CLIENT_ID=xxx TDX_CLIENT_SECRET=yyy python tests/test_all_tools.py
```

## License

MIT — see [LICENSE](LICENSE)

## See Also

This server is one of several [scenario-focused TDX MCPs](https://github.com/asgard-ai-platform):

- [mcp-tdx-bus](https://github.com/asgard-ai-platform/mcp-tdx-bus) — 公車與客運
- [mcp-tdx-rail](https://github.com/asgard-ai-platform/mcp-tdx-rail) — 軌道運輸
- [mcp-tdx-tourism](https://github.com/asgard-ai-platform/mcp-tdx-tourism) — 觀光
- [mcp-tdx-traffic](https://github.com/asgard-ai-platform/mcp-tdx-traffic) — 路況與路網
- [mcp-tdx-mobility](https://github.com/asgard-ai-platform/mcp-tdx-mobility) — 停車/單車/充電
- [mcp-tdx-airport](https://github.com/asgard-ai-platform/mcp-tdx-airport) — 航空航運
- [mcp-tdx-meta](https://github.com/asgard-ai-platform/mcp-tdx-meta) — 綜合服務（GIS/MaaS/Geocoding 等）
