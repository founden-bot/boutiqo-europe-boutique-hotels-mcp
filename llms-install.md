# Installing Boutiqo European Boutique Hotels MCP Server in Cline

Boutiqo (`co.boutiqo/europe-boutique-hotels`) is a hosted, zero-auth, read-only remote Streamable HTTP MCP server covering 2,897 verified chain-free independent European boutique hotels across 60 European cities.

No local build, Node/Python runtime, or API key is required.

## Step 1: Add the Remote MCP Server to `cline_mcp_settings.json`

Add the following entry under `mcpServers` in Cline's MCP settings file (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "boutiqo-europe-boutique-hotels": {
      "url": "https://boutiqo.co/api/mcp",
      "type": "streamableHttp",
      "disabled": false,
      "autoApprove": [
        "search_european_boutique_hotels",
        "get_winter_new_year_boutique_index",
        "get_hotel_live_rates",
        "compare_european_cities"
      ]
    }
  }
}
```

## Step 2: Verify the Connection

Confirm the remote endpoint responds to `tools/list`:

```bash
curl -sS -X POST https://boutiqo.co/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Available Read-Only Tools

1. `search_european_boutique_hotels`: Filter 2,897 audited chain-free European boutique hotels by city, country, rating, nightly budget, and season.
2. `get_winter_new_year_boutique_index`: Return live 2026-2027 European winter and New Year city-tier rates and Alpine ski-rail gateway comparisons.
3. `get_hotel_live_rates`: Query live LiteAPI room-tier availability and nightly rates for specific check-in/check-out dates and adult counts.
4. `compare_european_cities`: Compare boutique hotel counts, ratings, and seasonal prices across up to 5 European cities side by side.

## Links

- Official MCP Registry: `co.boutiqo/europe-boutique-hotels`
- OpenAPI 3.1 Spec: `https://boutiqo.co/openapi.json`
- A2A Agent Card: `https://boutiqo.co/.well-known/agent-card.json`
- Live Website: `https://boutiqo.co/winter`
