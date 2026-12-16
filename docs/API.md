# API: tools of the three public MCP servers

Checked on 16 Dec 2026 against the live servers' tool lists (Studio and Wellness) and the server code (DivineAI, Wellness).
This repository has no server code; the servers are released from their own repositories by the owner. All tools are
read-only, anonymous and need no sign-in. Transport: streamable HTTP.

## DharmikStudio — `https://studio.dharmikvibes.com/mcp`

| Tool | Arguments | Returns |
|---|---|---|
| `search` | `query` | Ids, titles and page URLs. |
| `fetch` | `id` (search id such as `series/<slug>`, page URL or slug) | Full public record of a work or place. |
| `search_catalogue` | `query`, `language?`, `type?` (audio, video, series, course, article, book, reel), `category?`, `limit` 1-25 | Ranked search with filters. |
| `get_item` | `id` | Episodes or lessons with links, length, access, sources, language versions, podcast RSS. |
| `new_releases` | `days` 1-30, `section?` (listen, watch, read, learn), `limit` 1-60 | Newest works first. |
| `list_categories` | none | Categories and subcategories with counts. |
| `search_manuscripts` | `query`, `language?`, `script?`, `subject?`, `limit` 1-25 | Manuscripts and partner-archive cards. |
| `get_manuscript` | `id` | Facts, approved text layers, IIIF manifest, licence, citation. |

OpenAPI (REST twin): https://studio.dharmikvibes.com/ai/openapi.json

## DivineAI — `https://divineai-mcp.dharmikvibes.com/divineai` (Claude: `/claude/divineai`)

| Tool | Arguments | Returns |
|---|---|---|
| `get_panchang` | `city?` (fixed list), `date?` | Panchang for one named city and day. |
| `get_festival_dates` | `from_date?`, `to_date?`, `days?`, `limit?` | Festivals from the verified calendar; `date_to_be_confirmed` items have no date yet. |
| `get_vrat_guide` | `vrat?`, `from_date?`, `to_date?`, `include_weekly?` | Vrat dates. |
| `search_pujas` | `query?`, `on_or_after?`, `limit` | Bookable pujas from the DharmikVibes catalogue with links; `listed_price_inr` only when published. |
| `search_darshan` | `query?`, `limit` | Temples and darshan from the same catalogue. |

## DharmikVibes Wellness — `https://wellness.dharmikvibes.com/mcp/full` (ChatGPT travel door: `/mcp`)

| Tool | Arguments | Returns |
|---|---|---|
| `search` | `query` | Ids, titles, URLs, snippets. |
| `fetch` | `id` (id or wellness.dharmikvibes.com URL) | Full public text of one page. |
| `list_trips` | `type?` (journey, retreat, experience, session) | Every offering with price label, `price_kind`, booking field and URL. |
| `get_trip_details` | `id` | Itinerary, inclusions and exclusions, how to book or ask. |
| `booking_contact` | none | WhatsApp, email and enquiry page. Nothing is booked here. |
| `list_travel_articles` | none | Recent pilgrimage and travel articles. |

REST twins (GET): `/ai/search`, `/ai/fetch`, `/ai/offerings`, `/ai/offering`, `/ai/contact`, `/ai/blog`.
OpenAPI: https://wellness.dharmikvibes.com/ai/openapi.json

Environment variables: none in this repository (it holds manifests, plugins and skills only).
