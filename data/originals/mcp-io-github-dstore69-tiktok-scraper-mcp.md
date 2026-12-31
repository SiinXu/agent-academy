# TikTok Scraper MCP Server

[![TikTok Scraper MCP server](https://glama.ai/mcp/servers/dstore69/tiktok-scraper-mcp/badges/score.svg)](https://glama.ai/mcp/servers/dstore69/tiktok-scraper-mcp)

Zero-dependency **Model Context Protocol (MCP)** server that lets AI agents (Claude Desktop, Cursor, Windsurf, custom agents) pull public **TikTok** data as clean JSON:

- **User profiles & posts** — profile stats and recent videos by username or secUid
- **Video detail & comments** — stats, no-watermark URLs, top-level comments and replies
- **For You feed** — trending videos for a chosen country (25 countries)
- **Hashtags & music** — hashtag info and videos, sound info and videos
- **Search** — videos, users and hashtags by keyword, plus keyword suggestions by country

For TikTok **Creative Center** data (trending hashtags, top ads, trending videos), use the companion [tiktok-creative-center-mcp](https://github.com/dstore69/tiktok-creative-center-mcp), or the no-code Apify Actors: [Trending Hashtags](https://apify.com/dstore/tiktok-trending-hashtags-api), [Top Ads](https://apify.com/dstore/tiktok-top-ads-api) and [Trending Videos](https://apify.com/dstore/tiktok-trending-videos-api).

## Get an API Key

Subscribe on RapidAPI (free tier includes 300 requests/month):

- [TikTok Scraper API on RapidAPI](https://rapidapi.com/dstore69/api/tiktok-scraper49)
- Documentation: [d-store.org](https://www.d-store.org/)

## Claude Desktop / Cursor Configuration

Requires Node.js 20+. Add to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "tiktok-scraper": {
      "command": "npx",
      "args": ["-y", "@dstore69/tiktok-scraper-mcp"],
      "env": {
        "RAPIDAPI_KEY": "YOUR_RAPIDAPI_KEY"
      }
    }
  }
}
```

Or clone and run from source:

```bash
git clone https://github.com/dstore69/tiktok-scraper-mcp.git
# then point "command": "node", "args": ["/absolute/path/to/tiktok-scraper-mcp/src/index.js"]
```

## Tools

| Tool | Description |
| --- | --- |
| `get_user_info` | Public profile (stats, secUid, bio) by username or secUid |
| `get_user_posts` | Recent public videos of an account |
| `check_username` | Verify a username exists and get its display name |
| `get_video_detail` | Video stats, music and no-watermark URLs by URL or id |
| `get_video_comments` | Top-level comments of a video |
| `get_comment_replies` | Replies to one comment |
| `get_playlist_videos` | Videos inside a playlist (mix) |
| `get_trending_feed` | For You feed videos for a country (25 countries) |
| `get_search_suggestions` | Keyword suggestions for a country |
| `search_videos` | Videos matching a keyword, with stats and video URLs |
| `search_users` | Accounts matching a keyword, with follower and video counts |
| `search_hashtags` | Hashtags matching a keyword, with video and view counts |
| `get_hashtag_info` | Hashtag id, description, video count and views |
| `get_hashtag_videos` | Videos under a hashtag (7 countries) |
| `get_music_info` | Sound title, author, duration and usage count |
| `get_music_videos` | Videos using a given sound |

## License

MIT
