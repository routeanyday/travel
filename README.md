# RouteAnyDay Travel — MCP Server & Agent Skill

[![mcptry](https://mcptry.com/badge/com.routeanyday/travel)](https://mcptry.com/servers/com.routeanyday/travel)

**Free real-time worldwide travel search for AI agents.** Search live flights, hotels, Airbnb stays, and local tours/attractions across 1,000+ airlines, stays, and travel providers with interactive MCP App cards and verified booking links — **no API key required** (30 free searches/day anonymously, or [sign in for a free 200/day API key](https://routeanyday.com/account)).

- **Remote MCP (Streamable HTTP + MCP App UI):** `https://routeanyday.com/mcp`
- **Agent Setup (`llms.txt`):** `https://routeanyday.com/llms.txt`
- **Agent Skill (`SKILL.md`):** `https://routeanyday.com/SKILL.md`
- **OpenAPI 3.1 Spec:** `https://routeanyday.com/v1/openapi.json`
- **Live Web Search & Free API Key:** `https://routeanyday.com`

---

## Quick Install

### Universal Skill (`skills.sh` — Antigravity, Codex, OpenClaw, Cursor, Claude Code, Windsurf)

```bash
npx skills add routeanyday/travel
```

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

### Claude Desktop / Claude.ai / Windsurf / Cline / Goose

Add a remote Streamable HTTP MCP server pointing to:

```text
https://routeanyday.com/mcp
```

### ChatGPT / Custom GPT Actions

Import the OpenAPI 3.1 spec directly in Custom GPT Actions:

```text
https://routeanyday.com/v1/openapi.json
```

*(For ChatGPT MCP connectors requiring direct merchant domains, use `https://routeanyday.com/mcp?link_mode=direct`.)*

---

## Available Tools

| Tool | Description |
|---|---|
| `search_places` | Resolve city names, airports, IATA codes, and coordinates |
| `search_flights` | Real-time one-way & round-trip flights with departure/arrival times, stops, duration, baggage weights/counts, airline/alliance filters, `market` POS alignment, and `deep_search` for low-cost carriers |
| `search_hotels` | Live hotels, vacation rentals, and **Airbnb stays** (`property_type: "hotel" \| "vacation_rental" \| "airbnb"`) with `area`, `preferences` (`ocean view`, `beach access`, `pool`, `pet-friendly`, `free breakfast`), stars, full-stay budget, child ages, `market` alignment, `reviews_url`, and cursor pagination |
| `search_attractions` | Real-time bookable tours, tickets, and free landmarks with `query`, `date_from`/`date_to`, `guests` (auto-excludes adults-only tours for families), `categories`, `scope` (`in_city`/`outside_city`), `guided`, `guide_language`, `group_type`, `transfer_included`, `skip_the_line`, `free_cancellation`, and `reviews_url` |
| `get_offer_details` | Inspect live seller quotes and room/fare metadata for a shortlisted `offer_id` |
| `get_booking_link` | Resolve verified booking links to official partner checkouts for shortlisted offers |

### Built-In MCP App UI (`ui://routeanyday/results.html`)

In MCP hosts supporting MCP Apps (e.g. Claude, Antigravity), search results render as interactive cards with multi-photo carousels, expandable flight stop timelines, client-side filtering & sorting, direct booking handoff buttons, and clickable guest review links.

---

## Example Prompts

- *"Find direct flights from London to Barcelona next month for 2 adults under $300 and Airbnb stays in Eixample with free cancellation."*
- *"Plan a 5-night trip to Bangkok in January from Tokyo with riverside 5-star hotels and English-guided food tours."*
- *"Compare the cheapest round-trip flights from New York to Lisbon with carry-on included."*

---

## Privacy & Disclosure

RouteAnyDay is free to use with no account or API key required (30 searches/day anonymously; free 200 searches/day key at [routeanyday.com/account](https://routeanyday.com/account)). When travelers book via partner handoff links, RouteAnyDay may earn an affiliate commission at no extra cost to the traveler. See [Disclosure](https://routeanyday.com/disclosure) and [Privacy Policy](https://routeanyday.com/privacy).

## License

MIT
