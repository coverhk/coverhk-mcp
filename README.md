# CoverHK MCP server

A hosted [Model Context Protocol](https://modelcontextprotocol.io) server for Hong Kong insurance and MPF. AI agents
can look up [CoverHK](https://coverhk.com/en)'s clause-level records (VHIS, medical, critical illness, life, savings,
annuities/QDAP, ILAS and MPF funds) and book a consultation with a CoverHK consultant in Hong Kong.

- **Endpoint:** `https://coverhk.com/mcp`
- **Transport:** Streamable HTTP (stateless, JSON responses)
- **Auth:** none
- **Registry name:** `com.coverhk/coverhk` in the [official MCP Registry](https://registry.modelcontextprotocol.io)

## Connect

| Client | How |
|---|---|
| Claude (web, desktop) | Settings > Connectors > Add custom connector, URL `https://coverhk.com/mcp` |
| Claude Code | `claude mcp add --transport http coverhk https://coverhk.com/mcp` |
| ChatGPT | Settings > Apps & Connectors > developer mode, add a connector with URL `https://coverhk.com/mcp` |
| Cursor, VS Code and other clients | `{"mcpServers": {"coverhk": {"url": "https://coverhk.com/mcp"}}}` |

## Tools

| Tool | Arguments | Returns |
|---|---|---|
| `search_coverhk` | `query` (required), `locale` | Up to 5 self-contained records, each with its coverhk.com URL and source dates |
| `list_plans` | `category` (required): `vhis`, `medical`, `critical-illness`, `life`, `savings`, `annuity`, `ilas`, `mpf`; `locale` | Every published plan or MPF scheme in the category with headline figures and `lastVerified` |
| `get_consultation_slots` | `date` (optional, `YYYY-MM-DD`, Hong Kong) | Open one-hour, in-person consultation times in HKT |
| `book_consultation` | `slot_start`, `name`, `email`, `topic`, `venue` (required); `phone`, `notes`, `locale` | Booking confirmation; the user gets a confirmation email and replies to it to change or cancel |

`locale` is `en` (default), `zh-HK` (Traditional Chinese) or `zh-CN` (Simplified Chinese).

Agents should call `book_consultation` only after the user has confirmed the time, their name, email, topic and venue.

## Try it

```sh
curl -s https://coverhk.com/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_coverhk","arguments":{"query":"VHIS tax deduction"}}}'
```

Or interactively: `npx @modelcontextprotocol/inspector`, transport Streamable HTTP, URL `https://coverhk.com/mcp`.

## Data

Every plan and fund record traces to official sources (Health Bureau VHIS listings, insurer brochures and policy
wordings, the MPFA Fund Platform) and carries the date it was last checked. The VHIS and MPF datasets are also
published as open data in [coverhk/hk-open-data](https://github.com/coverhk/hk-open-data).

The information is for comparison and general reference only. It is not insurance, tax or investment advice; the
insurer's policy documents and MPFA disclosures prevail.

## Limits and privacy

Per connection: 120 calls per 10 minutes and 3 booking attempts per hour. Booking details are used only to arrange
the consultation; see the [privacy policy](https://coverhk.com/en/privacy) and [terms](https://coverhk.com/en/terms).

## Source and support

The server runs inside the CoverHK website, whose code is not public; this repository documents the hosted server.
Report a problem or ask for a tool by opening an issue here, or email hello@coverhk.com.
