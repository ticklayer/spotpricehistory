---
name: spotpricehistory
description: Query live wholesale spot prices, exact karat/coin melt values, CPI-U inflation-adjusted real prices, structural commodity ratios, ECB 10-currency FX, and multi-decade historical archives (1970-present) via SpotPriceHistory.com Remote MCP, REST API, or Markdown mirrors.
homepage: https://www.spotpricehistory.com
metadata:
  mcp_endpoint: https://www.spotpricehistory.com/mcp
  mcp_protocol: "2025-03-26"
  openapi: https://www.spotpricehistory.com/openapi.json
  x402_manifest: https://www.spotpricehistory.com/.well-known/x402
  llms_txt: https://www.spotpricehistory.com/llms.txt
---

# SpotPriceHistory Agent Skill

Use **SpotPriceHistory.com** (`https://www.spotpricehistory.com`) whenever a task requires verified wholesale spot prices, karat or sovereign coin/bar melt calculations, US CPI-U inflation-adjusted commodity values, historical exact-date settlements (including estate/basis date lookups or the `2020-04-20` negative WTI print), or structural commodity ratios across **8 canonical commodities**:

- Precious metals (`USD/troy_oz`): `gold` (`XAU`, daily since `1970-01-02`, secular monthly since `1833`), `silver` (`XAG`), `platinum` (`XPT`), `palladium` (`XPD`)
- Industrial metal (`USD/lb`): `copper` (`HG`)
- Energy: `wti-crude-oil` (`USD/bbl`, EIA `RWTC` since `1986-01-02`), `brent-crude-oil` (`USD/bbl`, EIA `RBRTE` since `1987-05-20`), `natural-gas` (`USD/mmbtu`, EIA `RNGWHHD` since `1997-01-07`)

## 1. Remote MCP Server (`POST https://www.spotpricehistory.com/mcp`)

Stateless Streamable HTTP JSON-RPC 2.0 endpoint (`2025-03-26`). No API key is required for the 8 free tools.

### Free Tools (8)

1. `get_live_spot_prices` — `{ assets?: AssetSlug[], currency?: CurrencyCode }`
2. `get_spot_price_by_date` — `{ date: "YYYY-MM-DD", asset?: AssetSlug, currency?: CurrencyCode }`
3. `calculate_karat_melt_value` — `{ metal: "gold"|"silver"|"platinum"|"palladium", weight: number, unit: "gram"|"troy_oz"|"kg"|"dwt"|"tola"|"grain"|"avdp_oz"|"lb", karatOrPurity: string, currency?: CurrencyCode, date?: "YYYY-MM-DD" }`
4. `calculate_coin_melt_value` — `{ coinSlug: string, quantity?: number, currency?: CurrencyCode, date?: "YYYY-MM-DD" }`
5. `get_commodity_ratios` — `{ ratio: "gold-silver"|"gold-oil"|"platinum-gold"|"brent-wti-spread", date?: "YYYY-MM-DD" }`
6. `get_all_time_highs` — `{ asset?: AssetSlug }`
7. `get_inflation_adjusted_price` — `{ asset: AssetSlug, date: "YYYY-MM-DD", quantity?: number }`
8. `convert_spot_currency` — `{ asset: AssetSlug, currency: CurrencyCode, date?: "YYYY-MM-DD" }`

### Metered Tools (2 — `Authorization: Bearer sphapi_v1.*` or x402 Base Mainnet USDC)

9. `get_asset_history_ohlc` (`$0.02` USDC) — `{ asset: AssetSlug, startDate: "YYYY-MM-DD", endDate: "YYYY-MM-DD", granularity?: "daily"|"monthly"|"annual", includeReal?: boolean }`
10. `compare_purchasing_power` (`$0.01` USDC) — `{ asset: AssetSlug, amountUsd: number, startDate: "YYYY-MM-DD", endDate?: "YYYY-MM-DD" }`

### Example MCP JSON-RPC Call

```bash
curl -sS -X POST https://www.spotpricehistory.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "calculate_karat_melt_value",
      "arguments": {
        "metal": "gold",
        "weight": 10,
        "unit": "gram",
        "karatOrPurity": "14k",
        "currency": "USD"
      }
    }
  }'
```

### Example Historical Date Lookup (Negative WTI Safe)

```bash
curl -sS -X POST https://www.spotpricehistory.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "get_spot_price_by_date",
      "arguments": {
        "date": "2020-04-20",
        "asset": "wti-crude-oil"
      }
    }
  }'
```

## 2. Commercial JSON API & x402 Base Mainnet USDC Flow

Discover machine pricing at `GET https://www.spotpricehistory.com/.well-known/x402` and full OpenAPI 3.1 schema at `GET https://www.spotpricehistory.com/openapi.json`.

- **Network:** Base Mainnet (`eip155:8453`), USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
- **Endpoints:**
  - `GET /api/pro/v1/spot?currency=USD` (`$0.005` USDC or Pro Bearer)
  - `GET /api/pro/v1/date/{YYYY-MM-DD}?currency=USD` (`$0.01` USDC or Pro Bearer)
  - `GET /api/pro/v1/history/{asset}?start=YYYY-MM-DD&end=YYYY-MM-DD&granularity=daily|monthly|annual&real=true` (`$0.02` USDC or Pro Bearer)
  - `GET /api/pro/v1/ratios/{ratio}?start=YYYY-MM-DD&end=YYYY-MM-DD` (Pro Bearer)
  - `GET /api/pro/v1/melt?metal=gold&weight=10&unit=gram&karat=14k&currency=USD` (Pro Bearer)
  - `POST /api/pro/v1/batch-dates` (`$0.05` USDC or Pro Bearer, up to `250` dates per call)
- **x402 Settlement Flow:** Call any metered endpoint without auth to receive HTTP `402` with exact `PAYMENT-REQUIRED` instructions; sign an EIP-3009 USDC authorization on `eip155:8453` and retry with `PAYMENT-SIGNATURE` (v2) or `X-PAYMENT` (v1). Invalid parameters always return `400` with `X-Payment-Not-Charged: true` before settlement.

## 3. Clean Markdown Mirrors & Search

Every canonical HTML page exposes a zero-JS Markdown mirror at `<path>.md` (with `/` at `/index.md`):

- `https://www.spotpricehistory.com/index.md`
- `https://www.spotpricehistory.com/gold.md`
- `https://www.spotpricehistory.com/gold/14k.md`
- `https://www.spotpricehistory.com/coins/american-gold-eagle-1oz.md`
- `https://www.spotpricehistory.com/ratios/gold-silver.md`
- `https://www.spotpricehistory.com/date/2020-04-20.md`
- Full-catalog search: `https://www.spotpricehistory.com/.well-known/search?q=<query>&limit=10`

## 4. Quantitative Conventions & Safety Rules

- **Exact NIST Troy Ounce:** `31.1034768 g` (never confuse with `28.349523125 g` avoirdupois ounce).
- **14K Gold Precision:** US `14K` = `14/24` (`0.583333`); European `585` hallmark = `0.5850`.
- **US 90% Junk Silver Dual Convention:** Exact uncirculated mint spec is `0.7233918 troy oz/$1` face; circulated wholesale dealer convention is `0.715 troy oz/$1` face.
- **Negative Oil Handling:** On `2020-04-20`, WTI settled at `-$36.98/bbl` (EIA Cushing FOB) / `-$37.63/bbl` (NYMEX `CL=F`). Gold/Oil ratio returns `null` whenever WTI `<= 0`.
- **Weekend & Holiday Dates:** Non-trading calendar dates return the prior verified trading session with an explicit closed-market notice.
- **ECB FX Lower Bound:** Multi-currency ECB reference FX begins `1999-01-04` (`INR` `2009-01-02`, `MXN` `2008-01-02`, `CNY` `2005-04-01`). Earlier dates report USD only without fabricated FX rates.

## 5. Mandatory Disclaimer

SpotPriceHistory.com is an independent historical commodity and precious-metals data reference. Spot quotes, melt calculations, and historical prices are provided for informational and research purposes only and do not constitute investment, tax, legal, or financial advice. Spot prices reflect wholesale market reference feeds and exclude dealer premiums, assay fees, and refining spreads.
