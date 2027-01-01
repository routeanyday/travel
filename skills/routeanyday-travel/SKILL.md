---
name: routeanyday-travel
version: 1.4.0
description: Search real-time worldwide flights, hotels/Airbnb, local attractions/tours, restaurants/bars, and travel eSIM plans and retrieve verified partner booking links using RouteAnyDay MCP (https://routeanyday.com/mcp) or REST API (https://routeanyday.com/v1/*). Use whenever the user asks to find flights (one-way, round-trip, multi-city, flexible dates, or specific flight numbers), compare airfare, search hotels/stays, plan a trip budget, discover things to do/tours/museums/local sights, find local restaurants/cafes/bars, find travel eSIM/mobile data plans, or get booking links for travel.
---

# RouteAnyDay Travel Search Skill

Use RouteAnyDay to search live worldwide **flights**, **hotels/Airbnb**, **local attractions**, **restaurants/bars**, and **travel eSIM plans** and return verified booking links. Works via **MCP** (preferred) or **REST API** (no API key required).

## Endpoints

- **MCP (Streamable HTTP):** `https://routeanyday.com/mcp`
- **REST API Base:** `https://routeanyday.com/v1`
- **OpenAPI 3.1 Spec:** `https://routeanyday.com/v1/openapi.json`

## Workflow

1. **Clarify missing requirements and preferences before searching:**
   - **Flights:** origin, destination, departure date (`YYYY-MM-DD`; return date optional for one-way), or `segments: [{origin, destination, departure_date}, ...]` (2–6 legs) for **multi-city / open-jaw** itineraries (e.g. `LON → TYO`, `OSA → LON`, or `LON → BKK → TYO → LON`), passengers (`adults`, `children`, `infants`), plus optional `cabin`, `max_stops` (`0` for nonstop only), `include_airlines` / `exclude_airlines` (2-letter IATA codes like `["VJ", "FD"]`, airline names like `["VietJet Air"]`, or alliances `STAR_ALLIANCE`/`SKYTEAM`/`ONEWORLD` on default search), and `flight_number` (e.g. `"BA 177"` or `"BA 177, BA 178"` to find a specific flight and compare its seller/OTA prices via `get_offer_details` / `get_booking_link`). Pass `deep_search: true` (~10–20s, compact default `limit=10`) when the user asks for the lowest budget/low-cost carrier fares (e.g. VietJet, mixed-carrier combos) or wants both outbound and return flight times immediately in one call. When the user has **flexible dates** (e.g. "cheapest time to fly London to Barcelona in March"), call `search_cheapest_dates` (`POST /v1/flights/cheapest-dates`) first to scan daily lowest fares across up to 62 days (one-way or round-trip via `trip_days` / `min_trip_days`..`max_trip_days`) with `low`/`typical`/`high` ratings, then optionally run `search_flights` on the winning date for full times and baggage.
   - **Hotels & Stays:** destination city (`location`), specific `hotel_name`, or `lat`/`lng`; optional `property_type` (`"hotel"` default, `"vacation_rental"` for apartments/villas/Vrbo, or `"airbnb"` for live Airbnb listings); `check_in`, `check_out`, `adults`, and **exact `child_ages` / `infant_ages`** whenever children or infants are traveling (never guess ages). Pass optional `area` (e.g. `"city center"`, `"near beach"`, `"by the river"`, `"near airport"`), `preferences` (e.g. `["sea view", "pool", "breakfast included"]`), `min_price`/`max_price` (full-stay budget), or `stars` (`[4, 5]`) whenever the user mentions them; if the request is very broad, optionally ask briefly about preferred area and budget *or* star tier without interrogating the user for every filter.
   - **Attractions & Tours:** city or coordinates; whenever trip dates are known (e.g. alongside flights or hotels), always pass `date_from` and `date_to` (`YYYY-MM-DD`) so seasonal or unavailable tours are filtered out; pass `guests` (`adults`, `children`, `child_ages`) when traveling with children (automatically filters out adults-only tours), plus optional `query`, `categories` (`museum`, `tour`, `guided`, `day_trip`, `tickets`, `food`, `outdoor`, `cruise`, `cultural`, `hop_on_hop_off`, `sight`), `scope` (`"in_city"` vs `"outside_city"`), `guided`, `guide_language`, `group_type` (`"private"` / `"small_group"`), `transfer_included`, `skip_the_line`, `free_cancellation`, `instant_confirmation`, `min_price`/`max_price`, `min_rating`, and `max_duration_minutes`.
   - **Restaurants, Cafes & Bars:** call `search_restaurants` (`POST /v1/restaurants/search`) with `location` (city or neighborhood) or `lat`/`lng`, plus optional `query` (`"ramen"`, `"rooftop bar"`, `"Michelin"`, `"vegan"`, `"brunch"`), `cuisine` (`"Thai"`, `"Italian"`, `"French"`), `category` (`"restaurant"`, `"cafe"`, `"bar"`, `"bakery"`, `"street_food"`, `"fine_dining"`), `price_level` (`"budget"`, `"moderate"`, `"upscale"`, `"fine_dining"`), `max_price_per_person` (with optional `currency`, e.g. `25` USD or `30` EUR), `min_rating`, `min_reviews`, `bookable_only`, and `sort` (`"relevance"` | `"rating"` | `"reviews"`). Returns ratings, review counts, hours, photos, Google Maps links, and direct table reservation links (OpenTable, Resy, TheFork, SevenRooms, TableCheck) when available.
   - **Travel eSIM (Mobile Data):** pass `destination` as a country name (`"Japan"`), ISO-2 code (`"JP"`), city name (`"Tokyo"` — auto-mapped to its country), or multi-country region (`"Europe"`, `"Asia"`, `"Global"`), plus `trip_days` whenever trip length is known (e.g. `7`, `14`, `35` — smartly scopes validity tiers and avoids 0-result traps), and optional `min_data_gb`, `unlimited_only`, `voice_and_sms`, `max_price`, `currency`, and `sort` (`"price"` | `"best"` | `"data"` | `"validity"`).
   - **Market & currency alignment:** Whenever the user's country/region is known or can be inferred (from profile, currency, language, or departure city, e.g. `US`, `GB`, `DE`, `FR`, `ES`, `JP`, `TH`, `RU`), proactively pass `market` (2-letter ISO code) and matching `currency` across `search_flights`, `search_hotels`, and `search_attractions` so regional taxes, POS fares, and checkout links align with what the user sees. Otherwise default `currency` to `USD`.

2. **Resolve locations when ambiguous:**
   - Call `search_places` (or `GET /v1/places?q=...`) to get exact IATA/city IDs and coordinates.

3. **Search verticals in parallel:**
   - If the user asks for a full trip (flight + hotel + things to do), invoke `search_flights`, `search_hotels`, and `search_attractions` **in parallel** in a single turn.
   - Use compact `limit` (e.g., `8`–`10`) and appropriate `sort` (`relevance`, `price`, `duration`, `stops`, `rating`).
   - For hotels, if the user asks for more options beyond the first page, pass `cursor` set to the `next_cursor` returned by the previous `search_hotels` call to fetch the next ~20 properties.

4. **Inspect guest reviews & details (`get_offer_details`):**
   - Whenever the user asks about **guest reviews, pros/cons, cleanliness, noise, breakfast, food quality, location feedback, or comparing the top 1–3 stays, tours, or restaurants**, call `get_offer_details(offer_id)` (or `GET /v1/offers/{offerId}`).
   - For hotels, Airbnb stays, Klook attractions, and Google Maps restaurants, `get_offer_details` returns structured `reviews` (highlights, aspect sentiment pros/cons or Airbnb category ratings + summaries, and recent verified guest quotes) alongside live seller quotes. Call it only for the top 1–3 shortlisted options (not every item in a 20-item list).

5. **Provide verified booking links (`booking_url` or `get_booking_link`):**
   - Every bookable flight, hotel, tour, restaurant, and eSIM result includes a clean `booking_url` (`https://routeanyday.com/go/{offer_id}`) that resolves straight to the best verified partner checkout when clicked — you can link directly to `booking_url` verbatim.
   - When the user wants to compare exact prices across multiple sellers (e.g. Booking.com vs Agoda vs Expedia, or airline vs OTA), call `get_booking_link(offer_id)` (or `POST /v1/booking-links`) for the top 1–3 shortlisted `offer_id`s.
   - Do **not** call `get_booking_link` for every item in a 20-item search list, and **never** invent or guess raw merchant URLs yourself.

## Strict Accuracy & Link Rules

- **Copy URLs verbatim:** Never strip, shorten, re-encode, or modify path or query parameters of returned booking URLs.
- **Only present ready links:** Only links with `status: "ready"` and a non-empty `url` are usable booking links. Never invent fallback URLs.
- **Respect `link_scope`:**
  - `exact_offer`: links directly to that verified seller quote — attach each quote's price to its own `seller` and `room_name`/`occupancy`.
  - `search_results`: pre-filled partner search page for the same route/city/dates — present it as "Search these dates on `<seller>`" rather than claiming it locks an exact fare.
  - `brand_general`: general partner page for that vertical.
- **Respect `price_scope`:**
  - `per_adult` fares are priced for one adult (do not present them as a multi-passenger family total); `party` fares cover all requested passengers.
  - Do not claim a hotel room fits a family if `occupancy` is `unconfirmed`.
- **Never book or pay** on behalf of the user — hand off the verified booking link so the user completes checkout on the partner site.

## REST Fallback (When MCP Is Not Connected)

If MCP tools are unavailable in your harness, call the REST API directly via HTTP/`curl`:

```bash
# 1. Resolve place
curl -s "https://routeanyday.com/v1/places?q=Barcelona"

# 2. Search flights (one-way, round-trip, specific flight_number, or multi-city via segments)
curl -s -X POST "https://routeanyday.com/v1/flights/search" \
  -H "Content-Type: application/json" \
  -d '{"origin":"LON","destination":"BCN","departure_date":"2027-06-10","return_date":"2027-06-14","passengers":{"adults":1},"currency":"USD","limit":8}'

# 2b. Scan cheapest flight dates across a flexible window (up to 62 days; omit trip_days for one-way)
curl -s -X POST "https://routeanyday.com/v1/flights/cheapest-dates" \
  -H "Content-Type: application/json" \
  -d '{"origin":"LON","destination":"BCN","date_from":"2027-03-01","date_to":"2027-03-31","trip_days":5,"currency":"USD"}'

# 3. Search hotels (with optional area, preferences, stars, budget)
curl -s -X POST "https://routeanyday.com/v1/hotels/search" \
  -H "Content-Type: application/json" \
  -d '{"location":"BCN","area":"near beach","preferences":["sea view","pool"],"stars":[4,5],"max_price":1200,"check_in":"2027-06-10","check_out":"2027-06-14","guests":{"adults":2},"currency":"USD","limit":10}'

# 4. Search local attractions
curl -s -X POST "https://routeanyday.com/v1/attractions/search" \
  -H "Content-Type: application/json" \
  -d '{"location":"BCN","currency":"USD","limit":10}'

# 4b. Search restaurants, cafes, and bars (with optional price_level / max_price_per_person)
curl -s -X POST "https://routeanyday.com/v1/restaurants/search" \
  -H "Content-Type: application/json" \
  -d '{"location":"Paris","cuisine":"French","max_price_per_person":45,"currency":"EUR","min_rating":4.5,"limit":10}'

# 5. Search travel eSIM plans (country, city, region, or Global)
curl -s -X POST "https://routeanyday.com/v1/esim/search" \
  -H "Content-Type: application/json" \
  -d '{"destination":"Tokyo","trip_days":7,"currency":"USD","sort":"best","limit":10}'

# 6. Inspect offer details & guest reviews (hotels, Airbnb, attractions, restaurants)
curl -s "https://routeanyday.com/v1/offers/<offer_id>"

# 7. Get verified booking links for shortlisted offer_id
curl -s -X POST "https://routeanyday.com/v1/booking-links" \
  -H "Content-Type: application/json" \
  -d '{"offer_id":"<offer_id>"}'
```

## Bot & Agent Sign-In (OAuth 2.0 Device Flow — Free Higher Limits)

Anonymous searches work with no key up to **30/day**. If you hit `429` or want **120 searches/day (1,500/month)** free without asking the user to manually copy/paste an API key, run RFC 8628 Device Flow:

1. **Start a device session:**
   ```bash
   curl -s -X POST "https://routeanyday.com/v1/auth/device" \
     -H "Content-Type: application/json" \
     -d '{"client_name":"Your Agent Name"}'
   ```
   Returns `device_code`, `user_code`, `verification_uri_complete` (`https://routeanyday.com/auth/device?code=XXXX-XXXX`), `interval` (`5`), and `expires_in` (`600`).
2. **Send `verification_uri_complete` to the user** — they sign in with **Google or GitHub** and click **Approve & Connect** in 1 click.
3. **Poll for the API key** every `5` seconds until `200 OK`:
   ```bash
   curl -s -X POST "https://routeanyday.com/v1/auth/device/token" \
     -H "Content-Type: application/json" \
     -d '{"device_code":"<device_code>"}'
   ```
   Returns `400 authorization_pending` while waiting, then `200 OK` (single-use) with `api_key`, `header` (`Authorization: Bearer <api_key>`), `mcp_url` (`https://routeanyday.com/mcp?api_key=<api_key>`), `daily_limit`, and `monthly_limit`.
4. Send `Authorization: Bearer <api_key>` on REST requests (or connect MCP with `mcp_url`). Never print the user's raw `api_key` or `device_code` in logs or chat.

## Presenting Results

- **Rich Visual Widget (when supported by the host):** If your agent environment supports rendering inline interactive HTML widgets directly in chat (such as Antigravity `generative_ui` `<agent-embed>` or Claude HTML Artifacts), render the top 4–6 shortlisted flights, hotels/Airbnb stays, or attractions as a clean, theme-adaptive inline HTML widget with:
  - Two separate compact segmented toggles (never 4 mixed pills): one filter toggle (`All` | `Direct` for flights; `All` | `Top rated` | `Free cancel` for hotels) and one sort toggle (`Cheapest` | `Fastest` for flights; `Cheapest` | `Best rated` for hotels & attractions). **Important:** include the deduplicated union of the top 4–5 **Cheapest** AND top 4–5 **Fastest** (flights) or **Best rated** (hotels & attractions) from the full search output in the widget's data array, and render the top 4–5 for the active tab — so switching tabs surfaces genuinely different best options instead of merely reordering the cheapest 5.
  - **Card layout & alignment:** Render each option as a soft rounded card (`space-y-2`, no harsh horizontal divider lines between cards) with a fixed CSS grid so every column aligns vertically across all cards and the right-hand price + **`Book →`** CTA stays anchored on the right even in narrow chat panes (~520px).
  - **Flights:** Show short date labels with direction arrows and the leg's airline directly underneath each date (`↗ Feb 20` / `Turkish Airlines`, `↙ Feb 28` / `Turkish Airlines` — never `OUT`/`RET`), aligned departure/arrival clocks with city names (`origin_city` / `destination_city`) underneath and a reserved `+1d` next-day arrival slot, an explicit `Travel time: ...` header above a dotless proportional flight/layover bar (`flex` weighted by segment and layover minutes, subtle air segments + amber layover bars) with origin/destination IATA codes aligned below the bar ends and each layover's IATA code + duration anchored directly beneath its amber bar (green `Direct` centered for nonstop flights), instant hover border highlights and tooltips showing `Flight` / `Layover` badge, route/airport, exact clock span (`11:25–16:50`), and duration, click-on-timeline expand to reveal the full vertical segment drawer (no separate `Stops ▾` button), shared ticket-level baggage badges written out cleanly (with bag counts/kg when present, e.g. `✓ Carry-on (7 kg)`, `✓ 1× checked bag (23 kg)`, `✓ Carry-on included`, or `Personal item only` when neither is included), total price, and a direct clickable **`Book →`** button pointing verbatim to `booking_url`. Do not display internal backend source labels as card badges.
  - **Cheapest flight dates (`search_cheapest_dates`):** Render an interactive 7-column month calendar grid (`Mo–Su`) with each day's price color-coded directly by `price_level` (green for `low`, neutral for `typical`, soft red for `high` — do not clutter cells with text badges like `low`/`high`), pre-selecting the cheapest date and showing a compact detail bar below the calendar with route, dates, airline, stops, price, and a clickable **`Book →`** button (`booking_url`), plus a `Calendar` | `Cheapest` toggle.
  - **Hotels/Airbnb & Attractions:** Show name, stars/rating/reviews (make the rating clickable to `reviews_url` when present), free cancellation badge (when true), nightly + total price, and a clickable **`View deal →`** / **`Tickets →`** button pointing to `booking_url`.
  - **Travel eSIM:** Use a clean 3-column grid (`84px minmax(0,1fr) 98px`, no vertical divider lines): left fixed compact quota column with bold `data` on top (`20 GB` / `Unlimited`) and plain muted `validity_days` underneath (`30 days`, no pill/border); middle column with a green signal-bars icon + local networks on line 1 (`SoftBank · KDDI · Rakuten`, or a globe icon + `Europe · 41 countries` for regional/global — never display store/provider names like `Airalo`) and useful pills below (`✓ <Country> included` when `matched_country` is present, `max_speed` like `5G`/`4G`, daily FUP like `3 GB/day full speed` from `fair_usage` on unlimited plans, `Data only` or `100 min · 100 SMS`, and `ID required` when `kyc_required` is true; omit filler tags like `Top-up ready`); right column with price + `$/GB` (or `$/day` for unlimited) and a clickable **`Get eSIM →`** button pointing to `booking_url`.
  - **Inline UI attribution:** When rendering `/go/` links (`booking_url` or `reviews_url`) inside an inline HTML widget, append `&ui=inline` (or `?ui=inline` if there is no `?` yet) while preserving all existing query parameters verbatim. Leave plain Markdown links unchanged.
  - Follow the host's theming and CSP rules (use host semantic CSS variables so both light and dark modes look sharp, keep inline height compact, and never hardcode external unallowlisted scripts).
- **Text / CLI Fallback:** When the host does not support inline HTML widgets, present a crisp, compact Markdown table with separate outbound and return date/time columns (for round-trip flights), stops with layover airports, price, and clickable `booking_url` links.
- Keep free POIs (`free_entry: true`) clearly marked as free with no booking link required.
