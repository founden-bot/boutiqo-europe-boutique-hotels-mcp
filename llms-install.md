# Installing Boutiqo European Boutique Hotels MCP Server in Cline / MCP Clients

Boutiqo is a hosted, zero-authentication remote MCP server using Streamable HTTP transport. No local npm package, Python runtime, or API key is required.

## Configuration

Add the following entry to your MCP settings (`cline_mcp_settings.json` or `mcp.json`):

```json
{
  "mcpServers": {
    "boutiqo": {
      "url": "https://boutiqo.co/api/mcp",
      "disabled": false,
      "autoApprove": [
        "list_european_cities",
        "search_european_boutique_hotels",
        "get_winter_new_year_boutique_index",
        "get_hotel_live_rates",
        "compare_european_cities"
      ]
    }
  }
}
```

## Verification

After saving the configuration, verify connectivity by calling `list_european_cities` with `{ "month": "january" }` or `search_european_boutique_hotels` with `{ "city": "vienna", "max_rate_eur": 300, "quiet_only": true }`.
