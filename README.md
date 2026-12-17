# PinHeat MCP server

[![PinHeat MCP connector](https://glama.ai/mcp/connectors/com.pinheat/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.pinheat/mcp)

Connect Claude, Cursor or any MCP client to [PinHeat](https://pinheat.com), a geo-grid Google Maps rank tracker.
Ask your assistant to find a business on Google Maps, run a rank scan on a grid around it, and read where it ranks
at every grid point and which competitors beat it most often. It can also ask ChatGPT and Gemini which businesses
they recommend, and compare how fast the business and its map leaders collect Google reviews.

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
| `check_ai_answers` | Asks ChatGPT and Gemini a customer's question (default: best <keyword> in <city>) and records which businesses each names and which sites it read. Spends 20 points | Yes |
| `get_ai_answers` | The newest AI answers for a scan: whether each names the business, in what place, the map rivals among them, and the sources | No |
| `check_review_pace` | Reads the newest 50 Google reviews of the business and its top map rivals: new reviews a month, last 90 days, owner reply rate. Spends 10 points per business | Yes |
| `get_review_pace` | The review pace fetched for a scan | No |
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

Claude (claude.ai and the desktop app): open **Settings → Connectors → Add custom connector**, paste
`https://pinheat.com/api/mcp`, then **Connect** and sign in to PinHeat. No key to copy: signing in creates one named
"Claude" on the API page, where you can revoke it.

Claude Code, as a plugin with the server and a local rank audit skill:

```
/plugin marketplace add pinheat/mcp
/plugin install pinheat@pinheat
```

Or the server alone; run `/mcp` once to sign in:

```bash
claude mcp add --transport http pinheat https://pinheat.com/api/mcp
```

Cursor (`~/.cursor/mcp.json`), Windsurf and other clients that speak Streamable HTTP:

```json
{
  "mcpServers": {
    "pinheat": {
      "url": "https://pinheat.com/api/mcp",
      "headers": { "Authorization": "Bearer ph_live_YOUR_KEY" }
    }
  }
}
```

Claude Desktop (`claude_desktop_config.json`), through `mcp-remote`:

```json
{
  "mcpServers": {
    "pinheat": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://pinheat.com/api/mcp", "--header", "Authorization:${AUTH}"],
      "env": { "AUTH": "Bearer ph_live_YOUR_KEY" }
    }
  }
}
```

Leave the key out to try `get_pricing` and `get_scan` first.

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

## License

MIT
