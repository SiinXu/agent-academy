# TikTok Creative Center MCP Server

[![TikTok Creative Center MCP server](https://glama.ai/mcp/servers/dstore69/tiktok-creative-center-mcp/badges/score.svg)](https://glama.ai/mcp/servers/dstore69/tiktok-creative-center-mcp)

Zero-dependency **Model Context Protocol (MCP)** server that lets AI agents (Claude Desktop, Cursor, Windsurf, custom agents) query live **TikTok Creative Center** data:

- **Top 100 Trending Hashtags by Country** (27 markets including the US, 7/30/90-day windows)
- **Hashtag Audience Analytics** (age split, top countries with TGI score, sample videos)
- **Top-Performing TikTok Ads** (28 countries, CTR rank, industry/objective filters, landing pages)
- **Top 100 Trending Videos** (US, JP, ID, TH, VN — ranked by views, engagement or 6-second hook rate)
- **Video Details** (stats + direct no-watermark video URLs from any TikTok URL)

## Get an API Key

Subscribe on RapidAPI (free tier includes 300 requests/month):
- [TikTok Ads & Creative Center API on RapidAPI](https://rapidapi.com/dstore69/api/tiktok-ads-creative-center-api1)
- Documentation & live country rankings: [d-store.org](https://www.d-store.org/)

## Claude Desktop / Cursor Configuration

Requires Node.js 20+. Add to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "tiktok-creative-center": {
      "command": "npx",
      "args": ["-y", "tiktok-creative-center-mcp"],
      "env": {
        "RAPIDAPI_KEY": "YOUR_RAPIDAPI_KEY"
      }
    }
  }
}
```

Or clone and run from source (no `npm install` needed):

```bash
git clone https://github.com/dstore69/tiktok-creative-center-mcp.git
# then use "command": "node", "args": ["/absolute/path/to/tiktok-creative-center-mcp/src/index.js"]
```

## Tools

| Tool | Description |
| --- | --- |
| `get_trending_hashtags` | Full top 100 trending hashtags for a country (20 per page) |
| `get_hashtag_analytics` | Age split, top countries, and sample videos for a hashtag ID |
| `get_top_ads` | Top-performing TikTok ads by country, industry, objective, and CTR |
| `get_ad_detail` | Landing page, keywords, targeting countries, and comments of one ad |
| `get_trending_videos` | Top 100 trending TikTok videos for US, JP, ID, TH, or VN |
| `get_video_detail` | Video stats and direct no-watermark URLs from a TikTok video URL |

## No-code alternative on Apify

Prefer pay-per-result pricing, CSV/Excel export or scheduled runs without a subscription? The same data is available as Apify Actors, which also work through the Apify MCP server:

- [TikTok Trending Hashtags API](https://apify.com/dstore/tiktok-trending-hashtags-api) — full top 100 hashtags across 27 markets
- [TikTok Top Ads API](https://apify.com/dstore/tiktok-top-ads-api) — top ads across 28 countries with CTR and landing pages
- [TikTok Trending Videos API](https://apify.com/dstore/tiktok-trending-videos-api) — top 100 videos for US, JP, ID, TH and VN

## License

MIT
