# Local SEO skill for Claude, and the PinHeat MCP server

[![PinHeat MCP connector](https://glama.ai/mcp/connectors/com.pinheat/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.pinheat/mcp)

**A local SEO skill for Claude that looks up where a business ranks on Google Maps in different parts of town, and who
ranks above it.** It works with real Google Maps searches from a grid of spots, run by [PinHeat](https://pinheat.com),
a geo-grid rank tracker. This repository holds the skill (`local-rank-audit`) and the address of the hosted MCP server
behind it, which also works in Cursor and other MCP clients.

```bash
claude plugin install pinheat@anthropic-plugin-directory
```

**1. Try it without an account.** A finished scan can be read by anyone who has its id:

```text
Read PinHeat scan 74fb9767a52f9639. Where does this business rank well, where is it weak, and who wins there instead?
```

**2. Sign in once for your own business.** Type `/mcp` in Claude Code, choose pinheat and sign in, or create a free
account there. It starts with 100 points, no card needed. Claude Code shows the plugin as "Connected" before that,
because prices and shared scans need no account.

**3. Ask.** "Where does [business, street, city] rank on Google Maps for '[what customers type]'?" Claude finds the
listing, tells you what the scan costs and waits for your yes. A 3×3 grid costs 9 points, 5×5 costs 25, 7×7 costs 49.

Step by step, with a real audit and the skill's full text: [Local SEO skill for Claude](https://pinheat.com/local-seo-skill-for-claude)

## The MCP server

Connect Claude, Cursor or any MCP client to [PinHeat](https://pinheat.com), a geo-grid Google Maps rank tracker.
Ask your assistant to find a business on Google Maps, run a rank scan on a grid around it, and read where it ranks
at every grid point and which competitors beat it most often. It can also ask ChatGPT, Gemini and
Google AI Mode which businesses they recommend, and compare how fast the business and its map leaders collect Google
reviews and what their profiles hold.

The server is hosted, so there is nothing to install: `https://pinheat.com/api/mcp` (Streamable HTTP). It is listed
in the official MCP Registry as `com.pinheat/mcp`.

## Tools

| Tool | What it returns | Needs a key |
| --- | --- | --- |
| `get_pricing` | Point packs, their prices, and what each grid size costs (3×3 = 9 points, 7×7 = 49, 15×15 = 225) | No |
| `get_scan` | One scan: status, average rank, share of top-3 points, the competitors that rank above the business most often, and the rank at every grid point | No |
| `get_account` | Your email, points balance and sign-up date | Yes |
| `find_business` | Up to 8 Google Maps matches with Maps id, address, category, coordinates, rating and review count. Free, capped per account per day | Yes |
| `run_scan` | Starts a scan: one keyword, a grid of 3×3 to 15×15 points, 0.5 to 5 km apart, ranks down to #100. Optional `center` moves the grid onto a service area (within 300 km of the pin). Spends grid × grid points | Yes |
| `list_scans` | Your 50 newest scans with keyword, business, grid, progress and points in the top 3 | Yes |
| `check_ai_answers` | Asks ChatGPT, Gemini and Google AI Mode a customer's question (default: best <keyword> in <city>) and records which businesses each names and which sites it read. Spends 30 points | Yes |
| `get_ai_answers` | The newest AI answers for a scan: whether each names the business, in what place, the map rivals among them, and the sources | No |
| `check_review_pace` | Reads the newest 50 Google reviews of the business and its top map rivals: new reviews a month, last 90 days, owner reply rate, plus each profile's description, services, attributes, review topics and latest post. Spends 10 points per business | Yes |
| `get_review_pace` | The review pace and profile details fetched for a scan | No |
| `find_prospects` | Lead list: up to 100 businesses Google Maps shows for a kind of business in an area, with what each listing lacks (unclaimed, no website, under 20 reviews, under 10 photos, no hours), phone and website. Each one can go straight to `run_scan` for a pitch. Spends 10 points | Yes |
| `get_prospects` | A saved prospect list, optionally only the businesses with one gap, e.g. `noSite` | Yes |

`run_scan`, `find_prospects`, `check_ai_answers` and `check_review_pace` are the only tools that spend anything, taken when they start. Searches that fail are
refunded point by point. Results arrive in 1 to 5 minutes; the assistant calls `get_scan` with the returned id.
Most MCP clients ask you to approve each tool call, so a scan never runs without your say.

A scan id works like its share link: anyone who has it can read that scan with `get_scan` or at
`https://pinheat.com/s/<id>`. Don't paste ids you want to keep private.

## Try it on Glama

PinHeat is listed on Glama as a [hosted MCP connector](https://glama.ai/mcp/connectors/com.pinheat/mcp). From that
page you can see its health checks and tool descriptions, and call the tools that need no key, such as
`get_pricing`, from Glama's inspector before you connect your own client.

## API key

Create a key under **API keys** in the [dashboard](https://pinheat.com/dashboard/api). Keys start with `ph_live_`.
New accounts get 100 free points, enough for two 7×7 scans. Revoke a key in the same place if it leaks.

## Connect

Claude (claude.ai and the desktop app): add the **PinHeat** connector from the Claude connector directory, then
**Connect** and sign in to PinHeat. No key to copy: signing in creates one named "Claude" on the API page of the
dashboard, where you can revoke it.

Claude Code: install this repository as a plugin. It brings the connector and a local rank audit skill.

```
/plugin marketplace add pinheat/mcp
/plugin install pinheat@pinheat
```

Cursor, Windsurf and other MCP clients: setup for each one is on [pinheat.com/docs/api](https://pinheat.com/docs/api#mcp).

## Skill

`skills/local-rank-audit` guides Claude through a rank check: find the business, agree the grid and its cost
before spending points, then report the top-3 share, the weak directions on the map and who wins instead.

## Hosts contacted

The plugin talks to `https://pinheat.com/api/mcp` only. The skill makes no other requests.

## Example prompts

- "Find Joe's Pizza in Brooklyn and run a 7×7 scan for `pizza`, 1 km apart."
- "Read scan 9f8ae8f984144de3 and tell me which competitors outrank the business, and where."
- "List my scans and compare the two newest for the same keyword."

## Pricing

Points are one-time packs and never expire: $9 for 2,000, $19 for 5,000, $49 for 15,000, $99 for 35,000. No
subscription. One point is one Google Maps search from one grid point. Current prices: `get_pricing` or
[pinheat.com/pricing](https://pinheat.com/pricing).

## Links

- [PinHeat](https://pinheat.com)
- [REST API and MCP docs](https://pinheat.com/docs/api)
- [Free 3×3 check, no account](https://pinheat.com/#check)
- [Privacy](https://pinheat.com/privacy)
- Support: support@pinheat.com

## About PinHeat

PinHeat is a Google Maps rank tracker (geo-grid) for agencies and local businesses: https://pinheat.com

- **White-label reports on every account, the free one included.** Your agency's name and logo go on the PDF and PNG of
  any scan and on the live page your client opens, in place of PinHeat's. That page's address stays pinheat.com.
  [White-label reports](https://pinheat.com/white-label-reports)
- **One-time packs, no subscription.** From $9 for 2,000 points, and points never expire. A 7×7 scan costs $0.14 to
  $0.22, depending on the pack. [Pricing](https://pinheat.com/pricing)
- **The same features on every pack:** grids from 3×3 to 15×15, ranks checked to #100, scheduled scans, CSV export,
  share links, API and MCP server.
- **Prospects:** up to 100 businesses in an area, with what each listing lacks, such as a website or reviews.
- **AI answers:** whether ChatGPT, Gemini and Google AI Mode name the business.
- **Free check without signup:** a 3×3 grid, 3 a day. [Free rank checker](https://pinheat.com/free-google-maps-rank-checker)

## License

MIT
