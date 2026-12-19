# Boutiqo European Boutique Hotels MCP Server

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Boutiqo&connectorUrl=https%3A%2F%2Fboutiqo.co%2Fapi%2Fmcp)

Free, read-only remote **Model Context Protocol (MCP)** server (Streamable HTTP, JSON-RPC 2.0, zero authentication required) for searching **2,897 audited chain-free independent boutique hotels across 60 European cities** (zero corporate chains, zero hostels, zero holiday rentals).

- **Remote MCP Endpoint:** `https://boutiqo.co/api/mcp`
- **MCP Discovery Manifest:** `https://boutiqo.co/.well-known/mcp.json`
- **A2A Agent Card:** `https://boutiqo.co/.well-known/agent-card.json`
- **Live Interactive Winter & New Year Index (28 cities / 60 stays):** https://boutiqo.co/winter
- **2027 60-City European Boutique Cost Index:** https://boutiqo.co/blog/how-much-do-boutique-hotels-cost-in-europe-2027-60-city-rate-index
- **Open CSV/JSON Dataset:** https://github.com/founden-bot/european-boutique-winter-atlas-2027

## Quick Connect (Claude, Cursor, ChatGPT, MCP Clients)

Add Boutiqo's remote Streamable HTTP MCP server with no API key required:

```json
{
  "mcpServers": {
    "boutiqo": {
      "url": "https://boutiqo.co/api/mcp"
    }
  }
}
```

## Available MCP Tools

| Tool | Parameters | Returns |
| --- | --- | --- |
| `search_european_boutique_hotels` | `city?`, `max_rate_eur?`, `quiet_only?`, `max_keys?`, `limit?` | Audited chain-free European boutique hotels with nightly EUR estimates, guest scores, room counts, quiet-quarter acoustics, and direct `https://boutiqo.co/stays/{slug}` booking URLs. |
| `get_winter_new_year_boutique_index` | `cluster?` (`all`, `festive-nye`, `alpine-ski-rail`, `january-value`, `nordic-sauna`, `winter-sun`), `max_rate_eur?` | 28-city 2026-2027 European winter, Christmas, New Year's Eve, Alpine ski-rail, and winter-sun rate comparison with 3-night budgets and top stays. |
| `get_hotel_live_rates` | `slug` (required), `checkin?` (`YYYY-MM-DD`), `checkout?` (`YYYY-MM-DD`), `adults?` | Hotel dossier, editorial verdict, live LiteAPI v3.0 room-tier rates (when dates are supplied), and direct booking comparison URL. |
| `compare_european_cities` | `city_a`, `city_b` | Side-by-side comparison of any 2 of 60 European cities: stay counts, nightly EUR averages, quietest quarters, airport transfer times, and best months. |

## Example JSON-RPC Call

```bash
curl -s -X POST https://boutiqo.co/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_european_boutique_hotels","arguments":{"city":"vienna","quiet_only":true,"limit":5}}}'
```

## Scope & Data Standards

- **100% Europe-only:** 60 European cities and 300 official municipal quarters.
- **100% chain-free:** Zero Hilton, Marriott, Accor, IHG, Hyatt, Radisson, Best Western, hostels, or apartments.
- **No pre-filled dates:** Travelers and AI agents can browse freely or pass exact dates for live room-tier rates.

## Official Registry & Guides

- **Official Model Context Protocol Registry:** [`co.boutiqo/europe-boutique-hotels` v1.0.0](https://registry.modelcontextprotocol.io/v0/servers?search=boutiqo) (DNS-verified `boutiqo.co`, status: `active`)
- **Automated Client Setup (`llms-install.md`):** [llms-install.md](https://github.com/founden-bot/boutiqo-europe-boutique-hotels-mcp/blob/main/llms-install.md)
- **Integration Walkthrough (DEV Community):** [Connect Claude, Cursor, or Any AI Travel Agent to 2,897 Chain-Free European Boutique Hotels Over Remote MCP](https://dev.to/boutiqo/connect-claude-cursor-or-any-ai-travel-agent-to-2897-chain-free-european-boutique-hotels-over-4120)
- **Open 2027 CSV/JSON Dataset:** [european-boutique-winter-atlas-2027](https://github.com/founden-bot/european-boutique-winter-atlas-2027)

## Live Directory & Spec Links

- **Glama MCP Connector:** https://glama.ai/mcp/connectors/co.boutiqo/europe-boutique-hotels
- **Official MCP Registry:** `co.boutiqo/europe-boutique-hotels`
- **OpenAPI 3.1 Spec (REST / ChatGPT Actions):** https://boutiqo.co/openapi.json
- **Cline / AI Client Setup (`llms-install.md`):** https://github.com/founden-bot/boutiqo-europe-boutique-hotels-mcp/blob/main/llms-install.md

### v1.1.0 Updates (December 19, 2026)

- Added `list_european_cities` (5th read-only tool) to browse all 60 European cities without requiring a hotel filter, with optional `month` and `max_typical_eur` parameters.
- Added MCP tool `annotations` (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`) across all 5 tools.
- Added live Dec 30 vs Jan 8 Post-New-Year Price Cliff highlights (-28% to -66%) to `get_winter_new_year_boutique_index`.
- Published `https://boutiqo.co/llms-full.txt` (180 flagship chain-free stays across all 60 European cities) and `https://boutiqo.co/openapi.json` (OpenAPI 3.1).
