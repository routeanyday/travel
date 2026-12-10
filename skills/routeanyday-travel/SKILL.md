---
name: routeanyday-travel
description: Search real-time worldwide flights, hotels, and local attractions/tours and retrieve verified partner booking links using RouteAnyDay MCP (https://routeanyday.com/mcp) or REST API (https://routeanyday.com/v1/*). Use whenever the user asks to find flights, compare airfare, search hotels/stays, plan a trip budget, discover things to do/tours/museums/local sights, or get booking links for travel.
---

# RouteAnyDay Travel Search Skill

Use RouteAnyDay to search live worldwide **flights**, **hotels**, and **local attractions** and return verified booking links. Works via **MCP** (preferred) or **REST API** (free, no API key required).

## Endpoints

- **MCP (Streamable HTTP):** `https://routeanyday.com/mcp` (for ChatGPT use `https://routeanyday.com/mcp?link_mode=direct`)
- **REST API Base:** `https://routeanyday.com/v1`
- **OpenAPI 3.1 Spec:** `https://routeanyday.com/v1/openapi.json`

## Workflow

1. **Clarify missing requirements and preferences before searching:**
   - **Flights:** origin, destination, departure date (`YYYY-MM-DD`; return date optional for one-way), passengers (`adults`, `children`, `infants`), plus cabin/direct preference when relevant.
   - **Hotels:** destination city (or `lat`/`lng`), `check_in`, `check_out`, `adults`, and **exact `child_ages` / `infant_ages`** whenever children or infants are traveling (never guess ages). Pass optional `area` (e.g. `"city center"`, `"near beach"`, `"by the river"`, `"near airport"`), `preferences` (e.g. `["sea view", "pool", "breakfast included"]`), `min_price`/`max_price` (full-stay budget), or `stars` (`[4, 5]`) whenever the user mentions them; if the request is very broad, optionally ask briefly about preferred area and budget *or* star tier without interrogating the user for every filter.
   - **Attractions:** city or coordinates (dates optional).
   - Default currency to the user's currency (`USD`, `EUR`, `GBP`, etc.) when known, otherwise `USD`.

2. **Resolve locations when ambiguous:**
   - Call `search_places` (or `GET /v1/places?q=...`) to get exact IATA/city IDs and coordinates.

3. **Search verticals in parallel:**
   - If the user asks for a full trip (flight + hotel + things to do), invoke `search_flights`, `search_hotels`, and `search_attractions` **in parallel** in a single turn.
   - Use compact `limit` (e.g., `8`–`10`) and appropriate `sort` (`relevance`, `price`, `duration`, `stops`, `rating`).
   - For hotels, if the user asks for more options beyond the first page, pass `cursor` set to the `next_cursor` returned by the previous `search_hotels` call to fetch the next ~20 properties.

4. **Provide verified booking links (Phase 1 `booking_url` or Phase 2 `get_booking_link`):**
   - Every bookable flight, hotel, and tour result includes a clean `booking_url` (`https://routeanyday.com/go/{offer_id}`) that resolves straight to the best verified partner checkout when clicked — you can link directly to `booking_url` verbatim.
   - When the user wants to compare exact prices across multiple sellers (e.g. Booking.com vs Agoda vs Expedia, or airline vs Kiwi.com), call `get_booking_link(offer_id)` (or `POST /v1/booking-links`) for the top 1–3 shortlisted `offer_id`s.
   - Do **not** call `get_booking_link` for every item in a 20-item search list, and **never** invent or guess raw merchant URLs yourself.

## Strict Accuracy & Link Rules

- **Copy URLs verbatim:** Never strip, shorten, re-encode, or modify path or query parameters of returned booking URLs.
- **Only present ready links:** Only links with `status: "ready"` and a non-empty `url` are usable booking links. Never invent fallback URLs.
- **Respect `link_scope`:**
  - `exact_offer`: links directly to that verified seller quote — attach each quote's price to its own `seller` and `room_name`/`occupancy`.
  - `search_results`: pre-filled partner search page for the same route/city/dates — present it as "Search these dates on `<seller>`" rather than claiming it locks an exact fare.
  - `brand_general`: general partner page for that vertical.
- **Respect `price_scope` and `observed_at`:**
  - `single_adult_cached` (e.g., Aviasales 48h cache) is a single-adult historical benchmark — **never** multiply it into a family total or claim it is a live guaranteed fare.
  - Do not claim a hotel room fits a family if `occupancy` is `unconfirmed`.
- **Never book or pay** on behalf of the user — hand off the verified booking link so the user completes checkout on the partner site.

## REST Fallback (When MCP Is Not Connected)

If MCP tools are unavailable in your harness, call the REST API directly via HTTP/`curl`:

```bash
# 1. Resolve place
curl -s "https://routeanyday.com/v1/places?q=Barcelona"

# 2. Search flights (one-way or round-trip)
curl -s -X POST "https://routeanyday.com/v1/flights/search" \
  -H "Content-Type: application/json" \
  -d '{"origin":"LON","destination":"BCN","departure_date":"2027-06-10","return_date":"2027-06-14","passengers":{"adults":1},"currency":"USD","limit":8}'

# 3. Search hotels (with optional area, preferences, stars, budget)
curl -s -X POST "https://routeanyday.com/v1/hotels/search" \
  -H "Content-Type: application/json" \
  -d '{"location":"BCN","area":"near beach","preferences":["sea view","pool"],"stars":[4,5],"max_price":1200,"check_in":"2027-06-10","check_out":"2027-06-14","guests":{"adults":2},"currency":"USD","limit":10}'

# 4. Search local attractions
curl -s -X POST "https://routeanyday.com/v1/attractions/search" \
  -H "Content-Type: application/json" \
  -d '{"location":"BCN","currency":"USD","limit":10}'

# 5. Get verified booking links for shortlisted offer_id
curl -s -X POST "https://routeanyday.com/v1/booking-links" \
  -H "Content-Type: application/json" \
  -d '{"offer_id":"<offer_id>"}'
```

## Presenting Results

- Present a concise comparison (price, airlines/stops or rating/nights, duration/category) and include the verified booking link next to each recommended option.
- Keep free POIs (`free_entry: true`) clearly marked as free with no booking link required.
