# shopify-reviews-mcp

MCP server for Shopify reviews across Judge.me, Loox, Yotpo, Okendo, and Stamped.io via Apify.

- Actor page & pricing: [jvon/shopify-reviews-scraper](https://apify.com/jvon/shopify-reviews-scraper)
- Transport: Apify Standby HTTP with async run fallback

## Prerequisites

- Node.js 18+
- `APIFY_TOKEN` from [Apify](https://apify.com?fpr=jvon) (Console -> Settings -> Integrations)

## Installation (Claude Desktop, Cursor, Claude Code)

```json
{
  "mcpServers": {
    "shopify-reviews-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "shopify-reviews-mcp"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

## Remote HTTP MCP Endpoint

Clients supporting remote Streamable HTTP MCP servers can connect directly without local Node execution:

- URL: `https://jvon--shopify-reviews-scraper.apify.actor/mcp`
- Header: `Authorization: Bearer <YOUR_APIFY_TOKEN>`

## Tools

### `scrape_shopify_reviews`

Extract Shopify product reviews, verified buyer flags, media URLs, and VOC intelligence across Judge.me, Loox, Yotpo, Okendo, and Stamped.io.

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :---: | :--- | :--- |
| `storeUrl` | `string` | Yes | - | Shopify storefront URL |
| `maxReviews` | `integer` | No | `40` | Maximum reviews to return |
| `verifiedOnly` | `boolean` | No | `false` | Only return verified buyer reviews |

## License

MIT
