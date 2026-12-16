# SpotPriceHistory.com — Public MCP Server, Agent Skill & Commodity Data Reference

[![Canonical Site](https://img.shields.io/badge/web-spotpricehistory.com-b8860b)](https://www.spotpricehistory.com)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-0f766e)](https://www.spotpricehistory.com/mcp)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ticklayer-spotpricehistory-dbc3e50d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ticklayer-spotpricehistory-dbc3e50d)

Independent historical commodity and precious-metals reference covering **Gold (`XAU`)**, **Silver (`XAG`)**, **Platinum (`XPT`)**, **Palladium (`XPD`)**, **Copper (`HG`)**, **WTI Crude Oil (`RWTC`)**, **Brent Crude Oil (`RBRTE`)**, and **Henry Hub Natural Gas (`RNGWHHD`)**.

Provides live wholesale spot quotes, exact karat & 38 sovereign coin/bar melt values, US CPI-U (`CPIAUCSL`) inflation-adjusted real prices (1947–present), structural commodity ratios, official ECB 10-currency FX conversions (1999–present), and multi-decade exact-date archives (`1970–present` Gold, `1986–present` WTI Crude Oil, including the historic `2020-04-20` negative WTI settlement `-$36.98/bbl` EIA FOB).

---

## Remote MCP Server (Streamable HTTP, Zero Install)

- **Endpoint:** `POST https://www.spotpricehistory.com/mcp`
- **Protocol:** MCP Streamable HTTP (`2025-03-26`, JSON-RPC 2.0, stateless)
- **Registry ID:** `com.spotpricehistory/spotpricehistory`
- **Free Tools (8):** `get_live_spot_prices`, `get_spot_price_by_date`, `calculate_karat_melt_value`, `calculate_coin_melt_value`, `get_commodity_ratios`, `get_all_time_highs`, `get_inflation_adjusted_price`, `convert_spot_currency`
- **Metered Tools (2 — Pro Bearer API key or x402 Base Mainnet USDC):** `get_asset_history_ohlc` (`$0.02` USDC), `compare_purchasing_power` (`$0.01` USDC)

### Quick Connect (Claude Desktop / Cursor / MCP Clients)

```json
{
  "mcpServers": {
    "spotpricehistory": {
      "type": "http",
      "url": "https://www.spotpricehistory.com/mcp"
    }
  }
}
```

### Quick Test (`curl`)

```bash
curl -sS -X POST https://www.spotpricehistory.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_live_spot_prices","arguments":{"assets":["gold","silver","wti-crude-oil"],"currency":"USD"}}}'
```

---

## Agent Skill (`SKILL.md`)

Install or inspect the full agent skill specification at [`skills/spotpricehistory/SKILL.md`](./skills/spotpricehistory/SKILL.md) (byte-identical to [`https://www.spotpricehistory.com/skill.md`](https://www.spotpricehistory.com/skill.md)).

## Discovery & Machine Endpoints

| Endpoint | Description |
| :--- | :--- |
| `https://www.spotpricehistory.com/llms.txt` | Structured directory for LLMs & agents |
| `https://www.spotpricehistory.com/llms-full.txt` | Extended quantitative constants, coin weights & live reference |
| `https://www.spotpricehistory.com/skill.md` | Agent Skill specification (byte-synced with this repo) |
| `https://www.spotpricehistory.com/openapi.json` | OpenAPI 3.1 schema for Commercial JSON API (`/api/pro/v1/*`) |
| `https://www.spotpricehistory.com/.well-known/x402` | Base Mainnet (`eip155:8453`) USDC micropayment manifest |
| `https://www.spotpricehistory.com/.well-known/search?q=14k+gold` | Full-catalog instant search API |
| `https://www.spotpricehistory.com/<path>.md` | Clean Markdown mirror of any canonical page (e.g. `/gold.md`, `/date/2020-04-20.md`) |

## Primary Public Data Sources

- **Energy Spot (`1986–Present`):** US Energy Information Administration (EIA) Open Data API v2 (`RWTC`, `RBRTE`, `RNGWHHD`) with US Federal Reserve FRED failover (`DCOILWTICO`, `DCOILBRENTEU`, `DHHNGSP`).
- **Inflation & Macro (`1947–Present`):** Federal Reserve Bank of St. Louis (FRED API v1: `CPIAUCSL`, `DFII10`, `DGS10`, `DTWEXBGS`, `DFF`, `PCOPPUSDM`).
- **Precious Metals Spot & FX:** Wholesale precious-metals reference feeds (`XAU`, `XAG`, `XPT`, `XPD`, `HG`) and European Central Bank official reference FX via Frankfurter (`1999–Present`, 10 currencies).

## Disclaimer

SpotPriceHistory.com is an independent historical commodity and precious-metals data reference. Spot quotes, melt calculations, and historical prices are provided for informational and research purposes only and do not constitute investment, tax, legal, or financial advice. Spot prices reflect wholesale market reference feeds and exclude dealer premiums, assay fees, and refining spreads.
