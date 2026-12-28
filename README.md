# MacroINT MCP Server (`macroint-mcp`)

Remote **Model Context Protocol (MCP `2025-03-26`)** server for the [MacroINT](https://macroint.site) macro and financial data dashboard. Connect **Claude, Cursor, ChatGPT, Windsurf, VS Code, or Gemini** directly to **28 public macroeconomic and market datasets** over Streamable HTTP with **OAuth 2.1 (PKCE + Dynamic Client Registration)**.

- **Remote MCP Endpoint:** `https://macroint.site/mcp`
- **Public Tool Catalog (JSON):** `https://macroint.site/mcp/catalog`
- **OAuth Protected Resource Metadata:** `https://macroint.site/.well-known/oauth-protected-resource`
- **OAuth Authorization Server Metadata:** `https://macroint.site/.well-known/oauth-authorization-server`
- **Web Dashboard:** [https://macroint.site](https://macroint.site)

---

## Highlights

- **Simple OAuth 2.1 Setup (No Manual API Keys):** Supports RFC 9728 / RFC 8414 discovery, Dynamic Client Registration, and `S256` PKCE. Paste the URL into your AI client and sign in with your MacroINT account.
- **Compact Responses for AI Context:** Returns compact columnar tables (`columns` + `rows`) by default to reduce token usage, with date filtering, `latest_only`, column selection (`fields`), auto-downsampling (`frequency`), and summary stats.
- **Public-Domain Data & Source Citations:** Every response includes agency provenance metadata (`source_agency`, `dataset_name`, `official_url`, `required_citation`). Third-party copyrighted series and CUSIP fields are excluded in favor of official public-domain sources.

---

## Quick Connect

### Claude (Web / Desktop Custom Connector)
1. Open **Settings → Connectors → Add custom connector** (or Remote MCP Server).
2. Enter Server URL:
   ```text
   https://macroint.site/mcp
   ```
3. Click **Connect** and sign in with your MacroINT account.

### Cursor / VS Code / Generic Streamable HTTP MCP Client
Add to your MCP configuration (`mcp.json`):

```json
{
  "mcpServers": {
    "macroint": {
      "url": "https://macroint.site/mcp"
    }
  }
}
```

*(Clients supporting MCP `2025-03-26` OAuth 2.1 discovery will open the browser login flow automatically on first connection.)*

---

## Available Tools (`17` Tools · `58+` Datasets)

### Free Tier (`20` requests/day · `6` Core Tools)
| Tool | Coverage |
| :--- | :--- |
| `mcp_search_catalog` | Search available datasets, public FRED series, CFTC contracts, SEC funds, and central banks |
| `mcp_batch_series_snapshot` | Pull latest values and changes for multiple macro series in one call |
| `mcp_us_macro` | Public FRED indicators (CPI, PCE, GDP, Payrolls, Yields, Industrial Production) + macro news metadata |
| `mcp_central_banks` | Policy rates, target corridors, meeting schedules (8 central banks), and G5 aggregate balance sheets |
| `mcp_energy_and_commodities` | EIA weekly petroleum/SPR stocks, natural gas 5-year storage range, UN FAO food indices, USDA WASDE |
| `mcp_real_economy_and_housing` | US Census housing & core capex orders, NY Fed household debt & consumer expectations |

### Supporter Tier (`1,000` requests/day · All `17` Tools)
Includes all Free tools plus **11 additional tools**:
| Tool | Coverage |
| :--- | :--- |
| `mcp_macro_regime_snapshot` | Cross-domain summary across growth, inflation, liquidity, and positioning |
| `mcp_liquidity_and_money_markets` | Fed Net Domestic Liquidity (`WALCL - TGA - ON RRP`), NY Fed repo operations, SOFR percentiles, FDIC banking health |
| `mcp_yield_curve_and_debt` | NY Fed ACM term premium, FRB GSW nominal/TIPS curves, US Treasury auctions, Fed GZ credit spreads, Foreign TIC flows, Treasury fiscal/debt data |
| `mcp_cot_positioning` | Weekly CFTC Commitments of Traders positioning and historical percentiles across 29 futures contracts |
| `mcp_sec_13f_holdings` | Quarterly SEC Form 13F portfolio disclosures and consensus across tracked funds |
| `mcp_sec_insider_and_activists` | SEC Form 4 corporate insider transactions and Schedule 13D/G activist filings |
| `mcp_us_labor_dynamics` | BLS JOLTS (openings, hires, quits, layoffs), Beveridge Curve matching, and Employment Cost Index (ECI) |
| `mcp_freight_and_supply_chain` | BTS Freight TSI, US container port throughput, USMCA transborder freight, and multimodal tonnage |
| `mcp_fedwatch_regulatory` | Federal Register proposed/final rulings and banking/market notices |
| `mcp_global_macro` | Sovereign external debt and World Bank country indicators |
| `mcp_geopolitical_intel` | Curated policy and geopolitical research metadata (ISW, CSIS, RAND, CFR, Atlantic Council) |

---

## Built-In Resources & Prompts

- **Resources:** `macro://catalog`, `macro://snapshot/regime`, `macro://calendar/central-banks`
- **Templates:** `macro://data/{module}/{sub_type}`, `macro://fred/series/{series_name}`
- **Prompts:** `/macro-regime-brief`, `/liquidity-and-rates-audit`, `/labor-and-inflation-crosscheck`

---

## Example Prompts

- *"Check the latest US CPI, 10Y Treasury yield, and Fed policy rate using MacroINT and include official source citations."*
- *"Pull EIA weekly crude oil stocks and natural gas storage compared to the 5-year seasonal range."*
- *"Summarize current Fed Net Liquidity, SOFR percentiles, and ACM 10Y term premium."*

---

## Data Sources & Contact

- Full data sources and attribution: [https://macroint.site/sources](https://macroint.site/sources)
- Contact: `admin@macroint.site`
