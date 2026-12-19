# Installing the Boutiqo European Boutique Hotels MCP Server

Boutiqo exposes a free, read-only remote Model Context Protocol (MCP) server over Streamable HTTP with zero authentication and no API key required.

## Endpoint

- Streamable HTTP MCP URL: `https://boutiqo.co/api/mcp`
- Discovery manifest: `https://boutiqo.co/.well-known/mcp.json`
- A2A Agent Card: `https://boutiqo.co/.well-known/agent-card.json`

## Cline / Claude Desktop / Cursor Configuration

Add this server block to your MCP client configuration (`cline_mcp_settings.json`, `claude_desktop_config.json`, or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "boutiqo": {
      "url": "https://boutiqo.co/api/mcp",
      "transport": "streamable-http"
    }
  }
}
```

No environment variables, API keys, or local packages are required.

## Available Read-Only Tools

1. `search_european_boutique_hotels`: Filter 2,897 strictly chain-free independent European boutique hotels across 60 cities by `city`, `max_rate_eur`, `quiet_only`, `max_keys`, and `limit`.
2. `get_winter_new_year_boutique_index`: Retrieve Boutiqo's 28-city 2026-2027 European Winter, New Year's Eve, Alpine Ski-Rail, Nordic Sauna, and Winter Sun boutique rate index.
3. `get_hotel_live_rates`: Retrieve a stay's neighborhood dossier plus live LiteAPI v3.0 room-tier pricing when `checkin` and `checkout` dates are provided.
4. `compare_european_cities`: Compare any two of Boutiqo's 60 European cities side by side on stay counts, typical nightly EUR rates, quietest mapped municipal quarters, and airport transfer times.

## Verification

```bash
curl -s -X POST https://boutiqo.co/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```
