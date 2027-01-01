# RouteAnyDay Travel — MCP Server & Agent Skill

[![mcptry](https://mcptry.com/badge/com.routeanyday/travel)](https://mcptry.com/servers/com.routeanyday/travel) [![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=RouteAnyDay&connectorUrl=https%3A%2F%2Frouteanyday.com%2Fmcp)

**Free real-time worldwide travel search for AI agents.** Search live flights (one-way, round-trip, multi-city, flexible dates, or specific flight numbers), hotels/Airbnb stays, local tours/attractions, restaurants/bars, and prepaid travel eSIM plans across 200+ countries with verified booking links — **no API key required**.

- **Remote MCP (Streamable HTTP):** `https://routeanyday.com/mcp`
- **Agent Setup (`llms.txt` / `llms-full.txt`):** `https://routeanyday.com/llms.txt` · `https://routeanyday.com/llms-full.txt`
- **Discovery Manifests:** `/.well-known/mcp.json` · `/.well-known/agent-skills/index.json` · `/.well-known/agent-card.json` · `/.well-known/api-catalog`
- **OpenAPI 3.1 Spec:** `https://routeanyday.com/v1/openapi.json`
- **Live Web Search:** `https://routeanyday.com`

---

## Quick Install

### Universal Skill (`skills.sh` — Antigravity, Codex, OpenClaw, Cursor, Claude Code, Windsurf)

```bash
npx skills add routeanyday/travel
```

### Claude.ai / Claude Desktop (1-Click Install)

[![Add to Claude](https://img.shields.io/badge/Claude-Add%20RouteAnyDay%20MCP-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=RouteAnyDay&connectorUrl=https%3A%2F%2Frouteanyday.com%2Fmcp)

Or manually in **Claude → Settings → Connectors → Add custom connector**: `https://routeanyday.com/mcp`

### Claude Code (Plugin + Remote MCP + Skill)

```bash
/plugin marketplace add routeanyday/travel
/plugin install routeanyday-travel@routeanyday
```

Or add the remote MCP server directly:

```bash
claude mcp add --transport http routeanyday https://routeanyday.com/mcp
```

### Cursor (1-Click Install)

[![Add to Cursor](https://img.shields.io/badge/Cursor-Add%20RouteAnyDay%20MCP-09090b?style=for-the-badge)](cursor://anysphere.cursor-deeplink/mcp/install?name=routeanyday&config=eyJ1cmwiOiJodHRwczovL3JvdXRlYW55ZGF5LmNvbS9tY3AifQ==)

Or add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "routeanyday": {
      "url": "https://routeanyday.com/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot (1-Click Install)

[![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20RouteAnyDay%20MCP-007ACC?style=for-the-badge)](vscode:mcp/install?%7B%22name%22%3A%22routeanyday%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Frouteanyday.com%2Fmcp%22%7D)

### Gemini CLI (Extension)

```bash
gemini extensions install https://github.com/routeanyday/travel
```

### OpenAI Codex (Plugin / MCP)

Includes `.codex-plugin/plugin.json`, `.mcp.json`, and `skills/routeanyday-travel/SKILL.md`. Or add the remote MCP directly:

```bash
codex mcp add routeanyday --url https://routeanyday.com/mcp
```

### Claude Desktop / Claude.ai / ChatGPT / Windsurf / Cline / Goose / OpenClaw

Add a remote Streamable HTTP MCP server pointing to:

```text
https://routeanyday.com/mcp
```

### Custom GPT Actions (OpenAPI)

Import the OpenAPI 3.1 spec directly in Custom GPT Actions:

```text
https://routeanyday.com/v1/openapi.json
```

---

## Available Tools

| Tool | Description |
|---|---|
| `search_places` | Resolve city names, airports, IATA codes, and coordinates |
| `search_flights` | Real-time one-way, round-trip, and multi-city/open-jaw (`segments`) flights with optional `flight_number` filter, stops, duration, baggage, price insights, and fare comparison |
| `search_cheapest_dates` | Scan daily lowest one-way or round-trip fares across a flexible window (up to 62 days) with `low`/`typical`/`high` price ratings and clickable booking links |
| `search_hotels` | Live hotels, vacation rentals, and Airbnb listings with `area` (`"near beach"`, `"city center"`), `preferences` (`["sea view", "pool"]`), star rating, full-stay budget, guest rating, and cursor pagination |
| `search_attractions` | Real-time tours, tickets, and local landmarks with date availability, ratings, reviews, and free-entry detection |
| `search_restaurants` | Worldwide restaurants, cafes, bakeries, street food, and bars filtered by cuisine, budget (`price_level` / `max_price_per_person`), rating, and direct table reservation links |
| `search_esim` | Live prepaid travel eSIM plans across 200+ countries, multi-country regions (`Europe`, `Asia`, etc.), and `Global` packages with 5G/4G speeds, daily FUP, smart `trip_days` filtering, and multi-currency pricing |
| `get_offer_details` | Inspect live seller quotes, structured guest reviews (hotels, Airbnb, tours, and restaurants), and room/fare metadata for a shortlisted `offer_id` |
| `get_booking_link` | Resolve verified booking links to official partner checkouts for shortlisted offers |

---

## Bot & Agent Sign-In (OAuth 2.0 Device Flow — Free Higher Limits)

Anonymous searches work with no key up to **30/day**. To unlock **120 searches/day (1,500/month)** free without asking the user to manually copy/paste an API key, run RFC 8628 Device Flow:

1. `POST https://routeanyday.com/v1/auth/device` with `{"client_name": "Your Agent"}` → returns `device_code` and `verification_uri_complete`.
2. Send `verification_uri_complete` to the user — they sign in with **Google or GitHub** and approve in 1 click.
3. Poll `POST https://routeanyday.com/v1/auth/device/token` with `{"device_code": "..."}` every 5 seconds until `200 OK` returns `api_key` (`Authorization: Bearer ...`) and `mcp_url`.

Or get a key manually at [routeanyday.com/account](https://routeanyday.com/account).

---

## Example Prompts

- *"Find direct flights from London to Barcelona next month for 2 adults under $300 and 4-star hotels near the beach."*
- *"Plan a multi-city Japan trip: London to Tokyo on Mar 10, Osaka to London on Mar 20, plus top-rated ramen spots in Kyoto under $20/person."*
- *"Compare the cheapest round-trip flights from New York to Lisbon with carry-on included."*
- *"Find the best 5G travel eSIM for a 10-day trip to Tokyo (compare fixed GB vs unlimited)."*

---

## Privacy & Disclosure

RouteAnyDay is free to use with no account or API key required. When travelers book via partner handoff links, RouteAnyDay may earn an affiliate commission at no extra cost to the traveler. See [Disclosure](https://routeanyday.com/disclosure) and [Privacy Policy](https://routeanyday.com/privacy).

## License

MIT
