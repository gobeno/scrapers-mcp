# Poliaris scrapers: MCP server

Five web scrapers as MCP tools for Claude, Cursor, ChatGPT and any MCP client:

| Tool | What it returns | Price per 1,000 (Apify Scale plan) |
|---|---|---|
| `gobeno77--google-maps-places` | Google Maps businesses: phone, website, rating, hours, claimed profile | $1.50 per place |
| `gobeno77--youtube-scraper` | Videos, Shorts, streams, comments | $1.95 per video, $0.90 per comment |
| `gobeno77--google-search-results` | Google results pages with AI Overview and sources | $1.4625 per page |
| `gobeno77--google-ads-transparency` | Ads from Google's Ads Transparency Center | $0.975 per ad |
| `gobeno77--instagram-posts-scraper` | Posts and reels of business and creator accounts | $0.975 per post |

The tools run on Apify's hosted MCP server. You need an Apify account (the free plan includes monthly credit). Results are billed per item to that account.

## Server URL

```
https://mcp.apify.com/?tools=gobeno77/google-maps-places,gobeno77/youtube-scraper,gobeno77/google-search-results,gobeno77/google-ads-transparency,gobeno77/instagram-posts-scraper
```

OAuth clients sign in to Apify on first use. Others send `Authorization: Bearer <APIFY_TOKEN>`.

## Claude Code

```bash
claude mcp add --transport http poliaris-scrapers "https://mcp.apify.com/?tools=gobeno77/google-maps-places,gobeno77/youtube-scraper,gobeno77/google-search-results,gobeno77/google-ads-transparency,gobeno77/instagram-posts-scraper"
```

## Cursor, Windsurf, VS Code (JSON config)

```json
{
  "mcpServers": {
    "poliaris-scrapers": {
      "url": "https://mcp.apify.com/?tools=gobeno77/google-maps-places,gobeno77/youtube-scraper,gobeno77/google-search-results,gobeno77/google-ads-transparency,gobeno77/instagram-posts-scraper",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

## Claude.ai / desktop

Settings > Connectors > Add custom connector, paste the server URL.

Website: https://poliaris.com/mcp/ · Scrapers on Apify: https://apify.com/gobeno77

Not affiliated with Google, YouTube, Instagram or Meta. Public data only.
