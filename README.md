# Boutiqo European Boutique Hotels MCP Server

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Boutiqo&connectorUrl=https%3A%2F%2Fboutiqo.co%2Fapi%2Fmcp)
[![Glama Verified MCP](https://img.shields.io/badge/Glama-Verified_Connector-111111)](https://glama.ai/mcp/connectors/co.boutiqo/europe-boutique-hotels)
[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-co.boutiqo%2Feurope--boutique--hotels-111111)](https://registry.modelcontextprotocol.io/v0/servers?search=boutiqo)

A read-only Model Context Protocol server for finding European boutique hotels and comparing stays across 60 cities. It uses Streamable HTTP and JSON-RPC 2.0. No account is needed.

- **Remote MCP Endpoint:** `https://boutiqo.co/api/mcp`
- **AI Assistants & Docs:** https://boutiqo.co/ai-assistants
- **OpenAPI 3.1 Spec:** https://boutiqo.co/openapi.json
- **MCP Discovery Manifest:** `https://boutiqo.co/.well-known/mcp.json`
- **A2A Agent Card:** `https://boutiqo.co/.well-known/agent-card.json`
- [European winter hotel guide](https://boutiqo.co/winter)
- [Check New Year dates](https://boutiqo.co/winter/new-years-eve)
- **2027 60-City European Boutique Cost Index:** https://boutiqo.co/blog/how-much-do-boutique-hotels-cost-in-europe-2027-60-city-rate-index
- **Open CSV/JSON Dataset:** https://github.com/founden-bot/european-boutique-winter-atlas-2027

## Quick Connect (Claude, ChatGPT, Cursor, Cline, Windsurf)

No API key, OAuth flow, or local build required. Connect directly over Streamable HTTP:

```json
{
  "mcpServers": {
    "boutiqo": {
      "url": "https://boutiqo.co/api/mcp"
    }
  }
}
```

## Available MCP Tools (v1.1.0, Strictly Read-Only)

All five tools carry explicit MCP behavior hints (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`).

| Tool | Annotations | Parameters | Returns |
| --- | --- | --- | --- |
| `list_european_cities` | `readOnlyHint: true`, `openWorldHint: false` | `month?`, `max_typical_eur?` | Browse all 60 European boutique hotel cities with stay counts, typical nightly EUR ranges, quietest municipal quarter, airport transfer times, and clickable `https://boutiqo.co/cities/*` URLs. |
| `search_european_boutique_hotels` | `readOnlyHint: true`, `openWorldHint: false` | `city?`, `max_rate_eur?`, `quiet_only?`, `max_keys?`, `limit?` | Filter 2,897 strictly chain-free European boutique hotels by city, budget, room count, and quiet evening quarter acoustics, with direct `https://boutiqo.co/stays/{slug}` links. |
| `get_winter_new_year_boutique_index` | `readOnlyHint: true`, `openWorldHint: false` | `cluster?` (`all`, `festive-nye`, `alpine-ski-rail`, `january-value`, `nordic-sauna`, `winter-sun`), `max_rate_eur?` | 2026-2027 European Winter & New Year rate index across 28 cities. |
| `get_hotel_live_rates` | `readOnlyHint: true`, `openWorldHint: true` | `slug` (required), `checkin?`, `checkout?`, `adults?` | Hotel details and a booking link for the selected dates and guests. Only production quotes qualify as availability. An empty result means no quote could be confirmed. |
| `compare_european_cities` | `readOnlyHint: true`, `openWorldHint: false` | `city_a` (required), `city_b` (required) | Side-by-side comparison of two European cities: chain-free counts, typical nightly EUR range, quietest quarter, primary airport transfer times, and best travel months. |

## Correction, 20 December 2026

We withdrew our comparison of 30 December to 2 January and 8 to 11 January. The earlier prices and availability came from a test environment. Please discard downloaded copies of that comparison. Catalog figures are planning estimates. Check the exact stay on the booking site.

## Verify Live with cURL

```bash
curl -s -X POST https://boutiqo.co/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Privacy & Support

- Privacy Policy: https://boutiqo.co/legal/privacy
- Terms of Service: https://boutiqo.co/legal/terms
- Support: hello@boutiqo.co
