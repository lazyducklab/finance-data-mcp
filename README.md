# LazyDuckLab Finance Data MCP

Free, keyless, read-only remote MCP server for structured finance, crypto, and regulatory facts—covering 253 entities, 1,876 facts, 26 jurisdictions, and 8 categories, linked to 691 source URLs. Every fact carries its sources, the date it was last checked, and a check status: 1,525 are `verified` and 351 are `needs-recheck` (as of 29 December 2026).

**Categories:** `agent-payment-rails`, `blockchain-in-finance`, `regulation-eu`, `regulation-us`, `stablecoin-cards-offramps`, `stablecoins`, `tokenized-property`, `tokenized-stocks`.

**Market Maps built on this data:**
- [AI Agent Payment Rails & Wallets](https://www.lazyducklab.com/ai-agent-payment-rails-wallets/) (`agent-payment-rails`)
- [Stablecoin Cards & Off-Ramps by Region](https://www.lazyducklab.com/stablecoin-cards-offramps-by-region/) (`stablecoin-cards-offramps`)
- [Tokenized Stocks: What "1:1 Backed" Hides](https://www.lazyducklab.com/quack-check-tokenized-stocks-what-1-1-backed-hides/) (`tokenized-stocks`)

- **Remote MCP Endpoint:** `https://api.lazyducklab.com/mcp` (Streamable HTTP, no API key required)
- **Docs & Reference:** [lazyducklab.com/api](https://www.lazyducklab.com/api/)
- **Glama Listing:** [Glama connector page](https://glama.ai/mcp/connectors/com.lazyducklab/finance-data)
- **Live Counts & Health:** [api.lazyducklab.com/api/v1/health](https://api.lazyducklab.com/api/v1/health)
- **LLM Guide:** [api.lazyducklab.com/llms.txt](https://api.lazyducklab.com/llms.txt)

---

## Quick Setup

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "lazyducklab-finance-data": {
      "url": "https://api.lazyducklab.com/mcp"
    }
  }
}
```

### Claude (Claude.ai / Claude Desktop)

Add a Custom Connector with the remote URL:

```text
https://api.lazyducklab.com/mcp
```

No OAuth or API key is required.

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "lazyducklab-finance-data": {
      "type": "http",
      "url": "https://api.lazyducklab.com/mcp"
    }
  }
}
```

### Windsurf (`mcp_config.json`)

```json
{
  "mcpServers": {
    "lazyducklab-finance-data": {
      "serverUrl": "https://api.lazyducklab.com/mcp"
    }
  }
}
```

---

## Available Tools (Read-Only)

All 5 tools are read-only (`readOnlyHint: true`) and return structured JSON with source URLs. Facts include `last_checked` dates and a `check_status` of `verified` or `needs-recheck`.

| Tool | Title | Description |
| --- | --- | --- |
| `list_catalog` | List Catalog | List available categories, jurisdictions, and live entity/fact counts. |
| `search_entities` | Search Entities | Search stablecoin issuers, exchanges, payment rails, networks, regulators, and tokenized funds. |
| `get_entity` | Get Entity | Fetch the complete fact sheet and source citations for a specific entity. |
| `query_facts` | Query Facts | Filter facts by category, jurisdiction, entity, status, effective date, or free text. |
| `list_recent_changes` | List Recent Changes | Inspect the most recently checked facts across the dataset. |

---

## Example Prompts

Once connected, ask your AI assistant:

1. **"Use LazyDuckLab to list the available categories and jurisdictions in the dataset."** → calls `list_catalog`
2. **"Search LazyDuckLab for Circle and pull its facts and MiCA / EU licensing status."** → calls `search_entities` and `get_entity`
3. **"Check LazyDuckLab for the most recent changes across stablecoins and exchanges."** → calls `list_recent_changes`

---

## Coverage & Freshness

- **Coverage:** Stablecoins, crypto exchanges, payment rails, tokenized treasuries & RWAs, blockchain networks, and regulatory frameworks across 26 jurisdictions.
- **Live numbers:** Entity and fact counts change over time; call `list_catalog` or check [`/api/v1/health`](https://api.lazyducklab.com/api/v1/health).
- **Privacy:** Read-only and keyless. No cookies, no user accounts, and no query text or IP addresses stored in the usage statistics. Hosting providers may keep short-lived access logs. See the [Privacy Notice](https://www.lazyducklab.com/about/#privacy).
- **License & Use:** Informational reference data with source citations, each marked primary or secondary. Not financial, tax, or legal advice.
