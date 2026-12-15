# mcp-tdx-airport

[![PyPI version](https://img.shields.io/pypi/v/mcp-tdx-airport)](https://pypi.org/project/mcp-tdx-airport/)
[![Python](https://img.shields.io/pypi/pyversions/mcp-tdx-airport)](https://pypi.org/project/mcp-tdx-airport/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub release](https://img.shields.io/github/v/release/asgard-ai-platform/mcp-tdx-airport)](https://github.com/asgard-ai-platform/mcp-tdx-airport/releases)
[![Publish to PyPI](https://github.com/asgard-ai-platform/mcp-tdx-airport/actions/workflows/publish.yml/badge.svg)](https://github.com/asgard-ai-platform/mcp-tdx-airport/actions/workflows/publish.yml)
[![MCP](https://img.shields.io/badge/MCP-compatible-blue)](https://modelcontextprotocol.io/)

[TDX 運輸資料流通服務平臺](https://tdx.transportdata.tw/) MCP Server — **航空與航運**。

航空與海運 — 機場航班資訊（抵達、起飛、狀態、行李）、船運時刻與航線。共 26 個工具。

[English](README.md)

[Asgard AI Platform](https://github.com/asgard-ai-platform) 開源生態系的一部分。

## 使用情境

- **查航班狀態** — `Flight status`
- **接機資訊** — `Airport pickup info`
- **離島船班** — `Outlying island ferry schedule`

## 快速開始

### 安裝

```bash
pip install git+https://github.com/asgard-ai-platform/mcp-tdx-airport.git
```

或 clone 後在本機安裝：

```bash
git clone https://github.com/asgard-ai-platform/mcp-tdx-airport.git
cd mcp-tdx-airport
uv venv && source .venv/bin/activate
uv pip install -e .
```

### 設定

1. 至 [TDX 註冊頁](https://tdx.transportdata.tw/register) 註冊會員
2. 進入「會員中心 → API 金鑰」取得 `Client ID` / `Client Secret`
3. 設定環境變數：

```bash
cp .env.example .env
# Edit .env:
# TDX_CLIENT_ID=your_client_id
# TDX_CLIENT_SECRET=your_client_secret
```

### 啟動

```bash
python mcp_server.py
```

### 搭配 Claude Code 使用

安裝後，以入口指令 `mcp-tdx-airport` 註冊 server：

```bash
claude mcp add --transport stdio tdx-airport -e TDX_CLIENT_ID=your_client_id -e TDX_CLIENT_SECRET=your_client_secret -- mcp-tdx-airport
```

### 搭配 Claude Desktop 使用

加入 `claude_desktop_config.json`：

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

## 工具（26）

本 server 提供 **26 個工具**，涵蓋 航空與航運 範疇。

啟動 server 後可透過 MCP 的 `tools/list` 方法列舉，或參考 [`mcp_server.py`](mcp_server.py) 中匯入的模組。

### Aviation (10)

| 工具 | 說明 |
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

| 工具 | 說明 |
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

## 測試

```bash
# E2E 煙霧測試（需真實 TDX 憑證）
TDX_CLIENT_ID=xxx TDX_CLIENT_SECRET=yyy python tests/test_all_tools.py
```

## 授權

MIT — 詳見 [LICENSE](LICENSE)

## 相關套件

本 server 是一系列以情境為導向的 TDX MCP 之一：

- [mcp-tdx-bus](https://github.com/asgard-ai-platform/mcp-tdx-bus) — 公車與客運
- [mcp-tdx-rail](https://github.com/asgard-ai-platform/mcp-tdx-rail) — 軌道運輸
- [mcp-tdx-tourism](https://github.com/asgard-ai-platform/mcp-tdx-tourism) — 觀光
- [mcp-tdx-traffic](https://github.com/asgard-ai-platform/mcp-tdx-traffic) — 路況與路網
- [mcp-tdx-mobility](https://github.com/asgard-ai-platform/mcp-tdx-mobility) — 停車/單車/充電
- [mcp-tdx-airport](https://github.com/asgard-ai-platform/mcp-tdx-airport) — 航空航運
- [mcp-tdx-meta](https://github.com/asgard-ai-platform/mcp-tdx-meta) — 綜合服務（GIS/MaaS/Geocoding 等）
