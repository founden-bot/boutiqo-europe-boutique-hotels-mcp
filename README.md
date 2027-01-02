# Boutiqo European Boutique Hotels MCP Server

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Boutiqo&connectorUrl=https%3A%2F%2Fboutiqo.co%2Fapi%2Fmcp)
[![Glama Verified MCP](https://img.shields.io/badge/Glama-Verified_Connector-111111)](https://glama.ai/mcp/connectors/co.boutiqo/europe-boutique-hotels)
[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-co.boutiqo%2Feurope--boutique--hotels-111111)](https://registry.modelcontextprotocol.io/v0/servers?search=boutiqo)

A read-only Model Context Protocol server that finds small and boutique hotels in 60 European cities by what each hotel says on its own website. It uses Streamable HTTP and JSON-RPC 2.0. No account is needed.

Ask for one thing or several together with `must_have`, and every hotel comes back with its own words:

| Ask for | `must_have` |
| --- | --- |
| A dog, with the fee | `dogs` |
| One room for five, or connecting rooms | `room_for_five`, `connecting_rooms` |
| A wheelchair, or no stairs | `wheelchair`, `no_stairs` |
| A hot tub, sauna or pool of the room's own | `hot_tub_in_room`, `sauna_in_room`, `pool_in_room` |
| A pool, indoors or on the roof | `pool`, `indoor_pool`, `rooftop_pool` |
| Parking, or parking that is free | `parking`, `free_parking` |
| A view from the room | `room_with_view`, with `view_of` ("Grand Canal", "sea") |
| Adults only | `adults_only` |
| The whole house, or a meeting room | `whole_hotel`, `meeting_room` with `people` |

`cities` takes several cities at once, so one search covers a country or a region. Where no hotel says all of it, the answer holds the hotels that say the most and what to ask them. A city whose hotels have not been read for something yet is named as such.

In clients that show [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview), the hotels appear as a list with a button to each hotel's page.

- **Remote MCP Endpoint:** `https://boutiqo.co/api/mcp`
- **AI Assistants & Docs:** https://boutiqo.co/ai-assistants
- **OpenAPI 3.1 Spec:** https://boutiqo.co/openapi.json
- **MCP Discovery Manifest:** `https://boutiqo.co/.well-known/mcp.json`
- **A2A Agent Card:** `https://boutiqo.co/.well-known/agent-card.json`
- [European winter hotel guide](https://boutiqo.co/winter)
- [Check New Year dates](https://boutiqo.co/winter/new-years-eve)
- **How to find a boutique hotel's real price:** https://boutiqo.co/blog/how-much-do-boutique-hotels-cost-in-europe-2027-60-city-rate-index
- **The same lists as web pages, in English, German, French and Dutch:** [dogs](https://boutiqo.co/dog-friendly-hotels), [a room for five](https://boutiqo.co/family-rooms), [connecting rooms](https://boutiqo.co/hotels-with-connecting-rooms), [wheelchair or no stairs](https://boutiqo.co/wheelchair-accessible-hotels), [hot tub in the room](https://boutiqo.co/hotels-with-hot-tub-in-room), [pool](https://boutiqo.co/hotels-with-pool), [parking](https://boutiqo.co/hotels-with-parking), [a view from the room](https://boutiqo.co/hotel-rooms-with-a-view), [adults only](https://boutiqo.co/adults-only-hotels), [the whole house](https://boutiqo.co/exclusive-use-hotels), [a meeting room](https://boutiqo.co/team-offsite-hotels)
- **Open data (CSV):** [wheelchair access, 2,380 hotels](https://github.com/founden-bot/wheelchair-accessible-small-hotels-europe), [hotels to book whole](https://github.com/founden-bot/small-hotels-you-can-book-whole-europe), [hotels with a meeting room](https://github.com/founden-bot/small-hotels-with-a-meeting-room-europe), [dogs by city](./datasets/dog-friendly-cities.csv), [rooms for five by city](./datasets/family-of-five-cities.csv)
- **Open CSV/JSON Dataset:** https://github.com/founden-bot/european-boutique-winter-atlas-2027
- **2027 European City-Break & Wellness Citation Table (165 curated stays across 33 cities, 125 with website-verified private sauna/hot tub or pool traits):** [CSV](https://github.com/founden-bot/european-boutique-winter-atlas-2027/blob/main/data/europe-2027-city-break-boutique-hotels.csv) | [JSON](https://github.com/founden-bot/european-boutique-winter-atlas-2027/blob/main/data/europe-2027-city-break-boutique-hotels.json) | [Interactive Finder](https://boutiqo.co/finder)
- Parking, breakfast, dogs, lifts and more for 2,036 small hotels, by city and as CSV: https://founden-bot.github.io/small-hotels-europe-open-data/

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
| `search_european_boutique_hotels` | `readOnlyHint: true`, `openWorldHint: false` | `city?`, `cities?`, `near?`, `must_have?`, `view_of?`, `people?`, `quiet_only?`, `independent_only?`, `max_rate_eur?`, `max_keys?`, `checkin?`, `checkout?`, `adults?`, `limit?` | Hotels by what their own websites say, by city, over several cities (a whole country or region), by quiet quarter, or near a venue, sight or station. Each comes with its own words, where they were read, and its `https://boutiqo.co/stays/{slug}` page. With a budget, the answer adds a page that opens a booking site's rooms up to that price. Room counts are on record for only a few hotels, so `max_keys` finds only those. |
| `get_winter_new_year_boutique_index` | `readOnlyHint: true`, `openWorldHint: false` | `cluster?` (`all`, `festive-nye`, `alpine-ski-rail`, `january-value`, `nordic-sauna`, `winter-sun`) | European winter and New Year hotel picks across 30 cities, without prices. |
| `get_hotel_live_rates` | `readOnlyHint: true`, `openWorldHint: true` | `slug` (required), `checkin?`, `checkout?`, `adults?` | One hotel's details, everything its website says that guests ask about, and a booking link for the selected dates and guests. Only production quotes qualify as availability. An empty result means no quote could be confirmed. |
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


## Valentine's Weekend 2027 (Feb 12 to 15, 2027) & 5-Language European Editions

- **Valentine's 2027 Citation API (JSON / CSV / Markdown):** `GET https://boutiqo.co/api/atlas/valentines-2027?format=json|csv|markdown&city=&tub=1&checked=1`
- **Interactive 5-Language Planners:** [English](https://boutiqo.co/valentines-2027) | [Deutsch](https://boutiqo.co/de/valentinstag-2027) | [Français](https://boutiqo.co/fr/saint-valentin-2027) | [Nederlands](https://boutiqo.co/nl/valentijnsdag-2027) | [Español](https://boutiqo.co/es/san-valentin-2027)
- **Spanish 60-City Edition:** https://boutiqo.co/es
- **10 Visual Shortlists (6 January + 4 Valentine's 2027) & Media RSS:** https://boutiqo.co/shortlists and https://boutiqo.co/feeds/shortlists.xml

## Live 2027 European Hotel Benchmarks & Event Availability (Updated Dec 26, 2026)

- **European Hotel Weekend Extra-Cost Map (25 cities + 42-city CSV):** Median 2-night parking + breakfast costs from EUR 264 in Copenhagen to EUR 100 in Budapest ([Interactive map](https://boutiqo.co/hotel-weekend-costs) | [CSV](https://boutiqo.co/hotel-weekend-costs/data.csv))
- **Six Nations 2027 (all 15 match weekends):** Cardiff down to 23 hotels for Wales v England and 27 for Wales v Ireland; Dublin down to 96 for Ireland v France on St Patrick's Festival weekend ([Full 15-match table](https://boutiqo.co/blog/six-nations-2027-hotels-every-match-weekend))
- **2027 Total Solar Eclipse in Spain (Aug 2):** 26 towns on the path of totality ([Totality & room table](https://boutiqo.co/events/solar-eclipse-2027-spain))
- **Ryder Cup 2027 Adare & The Open 2027 St Andrews:** Only 9 hotels left across both ([Ryder Cup 20 towns](https://boutiqo.co/blog/ryder-cup-2027-adare-where-to-stay) | [The Open 22 towns](https://boutiqo.co/blog/the-open-2027-st-andrews-where-to-stay))

## New in v1.5.0: `calculate_europe_hotel_city_tax_2027`

Compute exact official 2027 municipal hotel tourist taxes across 30 major European cities (verified 26 Dec 2026: Amsterdam 16% from 1 Jan 2027, Vienna 5% to 8%, Paris EUR 8.45/night, Barcelona EUR 8.40/night, Edinburgh 5%, Salzburg EUR 4.05 to 4.65, Krakow PLN 5, and 7 zero-tax capitals) paired with audited hotel parking and breakfast medians.

- Interactive 5-language calculators: [English](https://boutiqo.co/europe-hotel-tax-calculator?utm_source=github&utm_medium=mcp-repo&utm_campaign=city-taxes-2027) · [Deutsch](https://boutiqo.co/de/hotelsteuer-rechner?utm_source=github&utm_medium=mcp-repo&utm_campaign=city-taxes-2027) · [Français](https://boutiqo.co/fr/calculateur-taxe-sejour?utm_source=github&utm_medium=mcp-repo&utm_campaign=city-taxes-2027) · [Nederlands](https://boutiqo.co/nl/toeristenbelasting-hotel-rekenhulp?utm_source=github&utm_medium=mcp-repo&utm_campaign=city-taxes-2027) · [Español](https://boutiqo.co/es/calculadora-tasa-turistica?utm_source=github&utm_medium=mcp-repo&utm_campaign=city-taxes-2027)
- Live `<6 KB` Markdown briefs: `/ai/europe-hotel-tax-calculator.md`, `/ai/de-hotelsteuer-2027.md`, `/ai/fr-taxe-sejour-2027.md`, `/ai/nl-toeristenbelasting-2027.md`, `/ai/es-tasa-turistica-2027.md`.

## Live January, Valentine's & Alpine Ski-Train Stopovers (2027)

Checked directly on Booking.com in late December 2026 across Boutiqo's 60-city Europe-only catalog (2,897 chain-free properties):

- **January 2027 weekends (15 to 17 Jan 2027):** Verified open rooms and sub-EUR 250 counts across 24 European cities (Prague 429/501 under EUR 250, Rome 260/660, Vienna 234/350, Lisbon 226/334, London 140/704, Paris 115/1,201): [January 2027 boutique hotel comparison](https://boutiqo.co/january-2027?utm_source=github&utm_medium=mcp-repo&utm_campaign=winter-2027)
- **Valentine's Weekend (12 to 14 Feb 2027):** 119 of 127 checked independent European hotels still open, including 46 with a private in-room hot tub, sauna, steam bath, or spa bath: [Valentine's 2027 boutique stays](https://boutiqo.co/valentines-2027?utm_source=github&utm_medium=mcp-repo&utm_campaign=winter-2027)
- **Alpine ski-train gateway stopovers (Jan to Mar 2027):** 30 verified open station-side boutique hotels within walking distance of Zurich HB, Geneva-Cornavin, Munich Hbf, Salzburg Hbf, Milano Centrale, and Lyon Part-Dieu: [Ski-city stopovers 2027](https://boutiqo.co/ski-stopovers-2027?utm_source=github&utm_medium=mcp-repo&utm_campaign=winter-2027)
- **Core winter city atlases:** [Paris (101 hotels)](https://boutiqo.co/cities/paris?utm_source=github&utm_medium=mcp-repo&utm_campaign=winter-2027) · [London (91 hotels)](https://boutiqo.co/cities/london?utm_source=github&utm_medium=mcp-repo&utm_campaign=winter-2027) · [Rome (99 hotels)](https://boutiqo.co/cities/rome?utm_source=github&utm_medium=mcp-repo&utm_campaign=winter-2027)


## Q1 2027 Seasonal Collections, Rail Planners & Markdown Twins (MCP v1.8.1)

Every flagship page below also returns a concise `<6 KB` Markdown brief when fetched with `Accept: text/markdown` and links directly into live 6-rail hotel comparisons (Booking.com/Stay22, Expedia, Hotels.com, Trip.com, ZenHotels, Vrbo):

- **Valentine's Weekend 2027 (Feb 12 to 14):** [Design & Private-Spa Collection](https://boutiqo.co/collections/valentines-weekend-2027-design-hotels-europe?utm_source=github&utm_medium=mcp_readme&utm_campaign=q1_2027_stays) | [5-Language Hub](https://boutiqo.co/valentines-2027?utm_source=github&utm_medium=mcp_readme&utm_campaign=q1_2027_stays) | [Markdown Brief](https://boutiqo.co/ai/collections/valentines-weekend-2027-design-hotels-europe.md)
- **Alpine Ski-Lodge & Winter Wellness 2027:** [Alpine Collection](https://boutiqo.co/collections/alpine-ski-lodge-winter-wellness-hotels-europe?utm_source=github&utm_medium=mcp_readme&utm_campaign=q1_2027_stays) | [6 Ski-Train Stopover Gateways](https://boutiqo.co/ski-stopovers-2027?utm_source=github&utm_medium=mcp_readme&utm_campaign=q1_2027_stays) | [106 Ski Villages](https://boutiqo.co/ski-weekends-2027?utm_source=github&utm_medium=mcp_readme&utm_campaign=q1_2027_stays)
- **Southern Europe Winter Sun 2027 (17 Cities):** [Pools & Balconies Collection](https://boutiqo.co/collections/winter-sun-heated-pool-balcony-hotels-europe?utm_source=github&utm_medium=mcp_readme&utm_campaign=q1_2027_stays) | [17-City Table](https://boutiqo.co/winter-sun-2027?utm_source=github&utm_medium=mcp_readme&utm_campaign=q1_2027_stays)
- **European Rail Overnight Planners:** [After-Midnight Late-Train Hotels](https://boutiqo.co/late-train-hotels?utm_source=github&utm_medium=mcp_readme&utm_campaign=q1_2027_stays) | [Split-Hub Overnight Connections](https://boutiqo.co/overnight-connections?utm_source=github&utm_medium=mcp_readme&utm_campaign=q1_2027_stays) | [Early Eurostar Hotels](https://boutiqo.co/early-eurostar-hotels?utm_source=github&utm_medium=mcp_readme&utm_campaign=q1_2027_stays)
- **Discovery Manifests:** `https://boutiqo.co/llms.txt` (30 KB), `https://boutiqo.co/.well-known/ai-catalog.json`, `https://boutiqo.co/.well-known/mcp.json`, `https://boutiqo.co/.well-known/agent-card.json`, `https://boutiqo.co/openapi.json`.

## Verified AI-Assistant & Agent Registries (Jan 2027)

- **Official MCP Registry:** `co.boutiqo/europe-boutique-hotels` (https://registry.modelcontextprotocol.io/v0/servers?search=boutiqo)
- **Glama Verified MCP Connector:** https://glama.ai/mcp/connectors/co.boutiqo/europe-boutique-hotels
- **Global A2A Agent Registry:** https://www.a2a-registry.org/agent/co.boutiqo.boutiqo (`/.well-known/agent-card.json`)
- **IP402 Agent Registry:** `agt_f1518af1-270e-449c-bf1e-747b85873ce9` (`https://registry.ip402.xyz/mcp`)
- **MCP Directory & Product Launch:** Submitted on `mcp.directory` | Live product page at https://www.uneed.best/tool/boutiqo

## Valentine's Weekend 2027 (Feb 12-15) Worked Comparison Itineraries
- 32 verified open European boutique hotels across Paris, Venice, Amsterdam, Vienna, Rome, Florence, Bruges, and Barcelona with official 2027 municipal tourist tax calculations and direct Boutiqo live rate comparisons (zero unpaid exits):
  - Markdown Atlas: https://github.com/founden-bot/european-boutique-winter-atlas-2027/blob/main/VALENTINES-2027-WORKED-ITINERARIES.md
  - Live HTML: [EN](https://founden-bot.github.io/small-hotels-europe-open-data/valentines-2027-worked-itineraries.html) | [DE](https://founden-bot.github.io/small-hotels-europe-open-data/de-valentinstag-2027-itineraries.html) | [FR](https://founden-bot.github.io/small-hotels-europe-open-data/fr-saint-valentin-2027-itineraries.html) | [NL](https://founden-bot.github.io/small-hotels-europe-open-data/nl-valentijnsdag-2027-itineraries.html)
