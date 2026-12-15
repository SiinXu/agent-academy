# TikTok Shop Products MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-tiktok-shop-products/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-tiktok-shop-products) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-tiktok-shop-products%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-tiktok-shop-products&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-tiktok-shop-products)](https://www.npmjs.com/package/@mambalabsdev/mcp-tiktok-shop-products) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-tiktok-shop-products)](https://www.npmjs.com/package/@mambalabsdev/mcp-tiktok-shop-products) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-tiktok-shop-products)](https://github.com/mambalabsdev/mcp-tiktok-shop-products/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-tiktok-shop-products) <a href="https://serverdex.io/server/com-mambabuilt-mcp-tiktok-shop-products?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="TikTok Shop Products: listed on Serverdex" width="123" height="40" loading="lazy"></a>

An MCP server for the Mamba Labs TikTok Shop Products actor on Apify. TikTok Shop products as rows.

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Takes keywords or TikTok Shop category links and returns one row per product with price, discount, rating, reviews, units sold, estimated gross sales (`est_gross_sales`, price times units sold), and shop, sorted by units sold.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-tiktok-shop-products": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-tiktok-shop-products"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `search_tiktok_shop_products` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Find the best selling lipsticks on TikTok Shop with prices and units sold."
- "List the products on the TikTok Shop pet supplies category page with their units sold."

## Tool

`search_tiktok_shop_products`. One tool. Example arguments:

```json
{
  "keywords": [
    "lipstick"
  ],
  "sort": "best_sellers",
  "max_products_per_search": 30
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `keywords` | array | no | What to search for on TikTok Shop US, for example lipstick or air fryer. One search per keyword; each returns up to 30 products from the first page TikTok Shop shows. |
| `category_urls` | array | no | Optional. US TikTok Shop category pages, such as https://shop.tiktok.com/us/c/pet-supplies/602118. A category page lists 10 to 15 products, and TikTok Shop shows a different set on each read. |
| `sort` | string | no | Order of the products from each search or category page: best_sellers (default, most units sold first), relevance (TikTok Shop's order), price_low, or price_high. |
| `max_products_per_search` | number | no | Products to return for each keyword, after sorting. Default 30, which is the most a search page holds. |
| `category_reads` | number | no | How many times to read each category page. Each read can show different products; repeats are skipped and free. Default 1, maximum 5. |
| `dedupe` | boolean | no | yes (default) returns each product once per run, so a product found twice is charged once. no returns it again. |
| `max_charge_usd` | number | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `product-row`, one product from a search or category page | $0.0045 | $0.004275 | $0.00405 | $0.003825 |
| `apify-actor-start`, per run start | $0.005 | $0.005 | $0.005 | $0.005 |

Repeats, unmatched searches, summaries, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/tiktok-shop-products](https://apify.com/mambalabs/tiktok-shop-products)

## License

MIT. See [LICENSE](LICENSE).
