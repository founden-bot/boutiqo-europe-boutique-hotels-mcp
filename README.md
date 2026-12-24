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
- **How to find a boutique hotel's real price:** https://boutiqo.co/blog/how-much-do-boutique-hotels-cost-in-europe-2027-60-city-rate-index
- **Wheelchair & No-Stairs Small Hotels (60 Cities, in Hotels' Own Words):** https://boutiqo.co/wheelchair-accessible-hotels
- **Open Wheelchair Access Dataset (2,380 Hotels, CSV/JSON):** https://github.com/founden-bot/wheelchair-accessible-small-hotels-europe
- **Dog-Friendly Small Hotels (7 Cities, 595 Hotels Audited, EN/DE/FR/NL):** https://boutiqo.co/dog-friendly-hotels ([CSV](./datasets/dog-friendly-cities.csv))
- **One Room for a Family of 5 or 6 (19 Cities Audited, EN/DE/FR/NL):** https://boutiqo.co/family-rooms ([CSV](./datasets/family-of-five-cities.csv))
- **Small Hotels One Party Can Book Whole (89 Hotels, 39 Cities, EN/DE/FR/NL):** https://boutiqo.co/exclusive-use-hotels
- **Small Hotels Where a Team Can Sleep and Work (767 Hotels, 60 Cities, EN/DE/FR/NL):** https://boutiqo.co/team-offsite-hotels ([CSV](https://github.com/founden-bot/small-hotels-with-a-meeting-room-europe))
- **Open Whole-Hotel Dataset (Rooms, Beds, Published Prices, Own Words, CSV):** https://github.com/founden-bot/small-hotels-you-can-book-whole-europe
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

## Available MCP Tools (Strictly Read-Only)

All five tools carry explicit MCP behavior hints (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`).

| Tool | Annotations | Parameters | Returns |
| --- | --- | --- | --- |
| `list_european_cities` | `readOnlyHint: true`, `openWorldHint: false` | `month?` | Browse all 60 European boutique hotel cities with stay counts, quietest municipal quarter, airport transfer times, and clickable `https://boutiqo.co/cities/*` URLs. |
| `search_european_boutique_hotels` | `readOnlyHint: true`, `openWorldHint: false` | `city?`, `near?`, `access?` (`wheelchair` or `no_stairs`), `with_dog?`, `family_of_five?`, `whole_hotel?`, `meeting_room?`, `people?`, `max_rate_eur?`, `quiet_only?`, `max_keys?`, `limit?` | Find European boutique hotels by city, for a team offsite or retreat (`meeting_room` with `people`: hotels whose own website says a group can meet there, with bedrooms and seats), by wheelchair or step-free access read strictly from each hotel's own website (verbatim quotes, stated entrance/lift/doors/bathroom points, and what to ask before paying), by quiet evening quarters, or near a venue, sight or station. Room counts are on record for only a few hotels, so `max_keys` finds only those. With a budget, the answer adds a page that opens a booking site's rooms up to that price. With direct `https://boutiqo.co/stays/{slug}` links. |
| `get_winter_new_year_boutique_index` | `readOnlyHint: true`, `openWorldHint: false` | `cluster?` (`all`, `festive-nye`, `alpine-ski-rail`, `january-value`, `nordic-sauna`, `winter-sun`) | European winter and New Year hotel picks across 30 cities, without prices. |
| `get_hotel_live_rates` | `readOnlyHint: true`, `openWorldHint: true` | `slug` (required), `checkin?`, `checkout?`, `adults?` | Hotel details and a booking link for the selected dates and guests. Only production quotes qualify as availability. An empty result means no quote could be confirmed. |
| `compare_european_cities` | `readOnlyHint: true`, `openWorldHint: false` | `city_a` (required), `city_b` (required) | Side-by-side comparison of two European cities: hotel counts, quietest quarter, primary airport transfer times, and best travel months. |

## Correction, 22 December 2026

The typical nightly prices this server returned before were our own estimates, not prices a hotel asked. They are withdrawn: from 23 December 2026 answers no longer carry them. Check the exact stay on the booking site.

## Correction, 20 December 2026

We withdrew our comparison of 30 December to 2 January and 8 to 11 January. The earlier prices and availability came from a test environment. Please discard downloaded copies of that comparison.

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
