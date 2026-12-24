# Poliaris scrapers: MCP server

Ten scrapers as MCP tools for Claude, Codex, Cursor, ChatGPT and any MCP client.

| Tool | What it returns | Price per 1,000 results |
|---|---|---|
| `get_posts` | Latest posts of an account on TikTok, Instagram, Threads, X, Pinterest, Facebook or LinkedIn, or X posts by ID | $0.975 to $5.00 by platform |
| `search_videos` | TikTok videos or Instagram reels for a keyword or hashtag | $1.725 TikTok, $0.95 Instagram |
| `get_meta_ads` | A brand's ads from Meta's Ad Library, by country, active or past, video or image | $3.15 |
| `youtube` | YouTube videos by keyword or channel (views, likes, comment counts), or a video's comments | $1.95 search, $0.60 channel, $0.90 comments |
| `google_maps` | Businesses from a Google Maps search, with filters (no website, unclaimed profile, rating) | $1.50 per place, +$0.56 per filter |
| `google_ads` | A company's ads from Google's Ads Transparency Center | $0.975 |
| `google_search` | Google results pages with AI Overview and sources; returns a job ID, collect with a second call | $1.4625 (2-3 min), $2.50 fast |
| `get_balance` | Credit left on your key | free |

Prices: https://poliaris.com/api/v1/prices. Every data page read costs at least $0.004.

## Key

Buy prepaid credit ($10, $25 or $100) at https://poliaris.com/api-keys/ and get a key (`pol_...`). No subscription; credit does not expire.

## Server URL

```
https://poliaris.com/api/mcp
```

Send `Authorization: Bearer pol_...`. Clients that only take a URL (claude.ai, ChatGPT) can use `https://poliaris.com/api/mcp?key=pol_...`; treat that URL like a password.

## Claude Code

```bash
claude mcp add --transport http poliaris https://poliaris.com/api/mcp --header "Authorization: Bearer pol_..."
```

## Codex

```bash
export POLIARIS_KEY=pol_...
codex mcp add poliaris --url https://poliaris.com/api/mcp --bearer-token-env-var POLIARIS_KEY
```

## Cursor, Windsurf, VS Code (JSON config)

```json
{
  "mcpServers": {
    "poliaris": {
      "url": "https://poliaris.com/api/mcp",
      "headers": { "Authorization": "Bearer pol_..." }
    }
  }
}
```

## Claude.ai / desktop

Settings > Connectors > Add custom connector, paste the server URL with `?key=pol_...`.

Website: https://poliaris.com/mcp/

Not affiliated with Google, YouTube, TikTok, Instagram, Threads, X, Pinterest, Meta or LinkedIn. Public data only.
