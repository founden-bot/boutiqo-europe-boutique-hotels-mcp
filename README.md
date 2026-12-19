# Boutiqo European Boutique Hotels MCP Server

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Boutiqo&connectorUrl=https%3A%2F%2Fboutiqo.co%2Fapi%2Fmcp)
[![Glama Verified MCP](https://img.shields.io/badge/Glama-Verified_Connector-111111)](https://glama.ai/mcp/connectors/co.boutiqo/europe-boutique-hotels)
[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-co.boutiqo%2Feurope--boutique--hotels-111111)](https://registry.modelcontextprotocol.io/v0/servers?search=boutiqo)

Free, read-only remote **Model Context Protocol (MCP)** server (Streamable HTTP, JSON-RPC 2.0, zero authentication required) for searching **2,897 audited chain-free independent boutique hotels across 60 European cities** and **300 mapped municipal quarters** (zero corporate chains, zero hostels, zero holiday rentals).

- **Remote MCP Endpoint:** `https://boutiqo.co/api/mcp`
- **AI Assistants & Docs:** https://boutiqo.co/ai-assistants
- **OpenAPI 3.1 Spec:** https://boutiqo.co/openapi.json
- **MCP Discovery Manifest:** `https://boutiqo.co/.well-known/mcp.json`
- **A2A Agent Card:** `https://boutiqo.co/.well-known/agent-card.json`
- **Live 2026-2027 European Winter & New Year Rate Index:** https://boutiqo.co/winter
- **Post-New-Year Jan 8 Price Cliff Study (up to 66% off):** https://boutiqo.co/blog/european-boutique-hotel-new-year-vs-january-price-cliff-2027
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
| `get_winter_new_year_boutique_index` | `readOnlyHint: true`, `openWorldHint: false` | `cluster?` (`all`, `festive-nye`, `alpine-ski-rail`, `january-value`, `nordic-sauna`, `winter-sun`), `max_rate_eur?` | 2026-2027 European Winter & New Year rate index across 28 cities plus live Dec 30 vs Jan 8 Post-New-Year Price Cliff savings (up to 66% off). |
| `get_hotel_live_rates` | `readOnlyHint: true`, `openWorldHint: true` | `slug` (required), `checkin?`, `checkout?`, `adults?` | Full hotel dossier plus live LiteAPI v3.0 room-tier availability and EUR totals for specific dates, linking to the hotel's date-parameterized booking dossier. |
| `compare_european_cities` | `readOnlyHint: true`, `openWorldHint: false` | `city_a` (required), `city_b` (required) | Side-by-side comparison of two European cities: chain-free counts, typical nightly EUR range, quietest quarter, primary airport transfer times, and best travel months. |

## Live Dec 30 NYE vs Jan 8 2027 Price Cliff Snapshot

| City | Independent Boutique Hotel | Rating | Dec 30 NYE/nt | Jan 8/nt | Drop |
| --- | --- | --- | ---: | ---: | ---: |
| Krakow | [Hotel Krupnicza 30](https://boutiqo.co/stays/hotel-krupnicza-30-krakow) | 9.8 | EUR 185 | EUR 63 | -66% |
| Salzburg | [Das Edlinger](https://boutiqo.co/stays/das-edlinger-salzburg) | 10.0 | EUR 229 | EUR 82 | -64% |
| Budapest | [Hotel Collect - Adults Only](https://boutiqo.co/stays/hotel-collect-adults-only-budapest) | 9.8 | EUR 449 | EUR 190 | -58% |
| Florence | [Ponte Vecchio Suites & Spa](https://boutiqo.co/stays/ponte-vecchio-suites-spa-florence) | 10.0 | EUR 451 | EUR 196 | -57% |
| Amsterdam | [Chasse Residency Hotel](https://boutiqo.co/stays/chasse-residency-hotel-amsterdam) | 9.8 | EUR 189 | EUR 84 | -56% |
| Lisbon | [Hotel Principe Avila](https://boutiqo.co/stays/hotel-principe-avila-lisbon) | 10.0 | EUR 165 | EUR 78 | -53% |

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
