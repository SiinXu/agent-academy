# TikTok Shop US MCP Server

[![Apify Store](https://img.shields.io/badge/Apify%20Store-3%20TikTok%20Shop%20US%20Actors-00aa5b)](https://apify.com/studio001?fpr=fp2m8h)

## 1m 45s Video Walkthrough (n8n 26-Node AI UGC Pipeline · $0.25/run)

[![TikTok Shop US AI UGC Product Feed in n8n ($0.25/run · 26 Nodes · Zero Browser)](https://img.youtube.com/vi/anIcvIb5dTM/hqdefault.jpg)](https://youtu.be/anIcvIb5dTM)

Watch on YouTube: https://youtu.be/anIcvIb5dTM

[![Pricing](https://img.shields.io/badge/Pay--Per--Event-%241.80%E2%80%93%242.40%2F1K%20Gold-blue)](https://studio001.dev/#compare)
[![Transport](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://mcp.apify.com/?tools=fetch-actor-details,studio001/tiktok-shop-products-sellers-api,studio001/tiktok-shop-best-sellers-scraper,studio001/tiktok-shop-seller-store-scraper)
[![n8n Workflow](https://img.shields.io/badge/n8n-26--Node%20AI%20UGC%20Pipeline%20(%240.25%2Frun)-ff6d5a)](https://github.com/studio001inc/studio001-apify-clients/blob/main/n8n/tiktok_shop_ai_ugc_product_feed_pipeline.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-gray)](./LICENSE)

Connect **Claude Code, Claude Desktop, Cursor, VS Code, Windsurf, or n8n** to **TikTok Shop US** product catalogs, Best Sellers GMV velocity rankings, and Seller Storefront audits over one Streamable HTTP MCP URL: no browser, `$0` proxy markup, `$0` on blocked or unavailable targets, and hard `maxTotalChargeUsd` spend caps.

---

## Pinned MCP Endpoint (3 TikTok Shop US Actors)

```text
https://mcp.apify.com/?tools=fetch-actor-details,studio001/tiktok-shop-products-sellers-api,studio001/tiktok-shop-best-sellers-scraper,studio001/tiktok-shop-seller-store-scraper
```

| Actor / MCP Tool | What It Pulls | Free / Gold per 1K | Start Fee |
|---|---|---:|---:|
| [`studio001/tiktok-shop-best-sellers-scraper`](https://apify.com/studio001/tiktok-shop-best-sellers-scraper?fpr=fp2m8h) | Rank TikTok Shop US best sellers across 28 categories or keywords with `sold_count`, estimated GMV, discount %, viral velocity tier & clean `primary_image_url`. | $2.50 / **$1.80** | $0.00005 |
| [`studio001/tiktok-shop-seller-store-scraper`](https://apify.com/studio001/tiktok-shop-seller-store-scraper?fpr=fp2m8h) | Audit TikTok Shop US seller stores: `shop_sold_count`, followers, `shop_rating`, official badge, positive feedback, reply-in-24h and ship-in-48h rates, plus the store's top 50 best sellers with `store_position`. Chain seller IDs from another run and track changes against a previous dataset. | $2.50 / **$1.80** | $0.00005 |
| [`studio001/tiktok-shop-products-sellers-api`](https://apify.com/studio001/tiktok-shop-products-sellers-api?fpr=fp2m8h) | Search TikTok Shop US products by category, keyword, or store with price range, sold counts, ratings, review counts and seller quality. Chain seller IDs from another run and get price, sales and rank changes against a previous dataset. Product pages (SKU stock, star split, delivery days) are not available right now: TikTok answers them with a bot check. | $3.00 / **$2.40** | $0.00005 |

`fetch-actor-details` is included at `$0` so your agent can inspect live input schemas and charged events before running.

---

## Built for AI UGC & Creative Ops (`primary_image_url` + n8n `$0.25/run`)

Every product item returns a clean, high-resolution **`primary_image_url`** (plus full `images[]`), `sold_count`, estimated GMV, and merchant credibility metrics — ready to feed directly into virtual try-on, lifestyle product staging, and short-form AI video creative briefs without manual screenshotting.

- **Ready-to-import 26-node n8n workflow (`<= $0.25/run` combined cap):**
  [`tiktok_shop_ai_ugc_product_feed_pipeline.json`](https://github.com/studio001inc/studio001-apify-clients/blob/main/n8n/tiktok_shop_ai_ugc_product_feed_pipeline.json) in [`studio001inc/studio001-apify-clients`](https://github.com/studio001inc/studio001-apify-clients)
  - Pulls top US Fashion, Accessories, Bags & Home best sellers (`minSoldCount`, `minRating`), blocks regulated categories, verifies seller storefronts, and generates 3-Asset Studio Shot Briefs (`Face Card + Background + Product` via `primary_image_url`) routed to Google Sheets & Slack `#ai-ugc-studio`.
- **Daily Best Sellers + Storefront Diff workflow (24 nodes, `$0.40/run` cap):**
  [`tiktok_shop_us_bestsellers_monitor.json`](https://github.com/studio001inc/studio001-apify-clients/blob/main/n8n/tiktok_shop_us_bestsellers_monitor.json)
- **Technical deep-dive tutorial:**
  [How to Scrape TikTok Shop US Products, Sellers & Reviews Without a Headless Browser](https://github.com/studio001inc/studio001-apify-clients/blob/main/docs/tutorials/tiktok-shop-us-data-without-browser.md)

---

## Open Endpoint (Tool List Without a Token)

```text
https://tiktok-shop-us-mcp.studio001.dev/mcp
```

- `initialize` and `tools/list` answer without credentials, so MCP directories and health checks can read the full tool schemas. This is the URL published to the official MCP Registry as `dev.studio001/tiktok-shop-us-mcp`.
- Running a tool starts the Actor on **your** Apify account. Send your own token as `Authorization: Bearer <APIFY_TOKEN>`; the endpoint relays it to `mcp.apify.com` for that call and stores nothing. `fetch-actor-details` also works without a token.
- Want Apify OAuth sign-in instead of a token? Use the pinned `mcp.apify.com` URL above.
- The endpoint is the small Cloudflare Worker in [`src/`](./src). `npm test` runs its checks, and `npm run sync-tools` refreshes the tool snapshot from `mcp.apify.com` with your `APIFY_TOKEN`.
- [`bin/stdio.mjs`](./bin/stdio.mjs) serves the same handler over stdio for clients that launch a local process (`node bin/stdio.mjs`, Node 20+, no dependencies). Glama's build checks use it. Listing tools needs no token; set `APIFY_TOKEN` in its environment to run the Actors.

---

## Quick Setup (1-Click Copy)

Get an Apify API token from **Apify Console → Settings → API & Integrations** (or authenticate with Apify OAuth in Claude Desktop), then set `export APIFY_TOKEN="apify_api_..."`.

### Claude Code
```bash
claude mcp add --transport http tiktok-shop-us \
  "https://mcp.apify.com/?tools=fetch-actor-details,studio001/tiktok-shop-products-sellers-api,studio001/tiktok-shop-best-sellers-scraper,studio001/tiktok-shop-seller-store-scraper" \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "tiktok-shop-us": {
      "url": "https://mcp.apify.com/?tools=fetch-actor-details,studio001/tiktok-shop-products-sellers-api,studio001/tiktok-shop-best-sellers-scraper,studio001/tiktok-shop-seller-store-scraper",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "apify-token",
      "description": "Apify API token (Console > Settings > API & Integrations)",
      "password": true
    }
  ],
  "servers": {
    "tiktok-shop-us": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=fetch-actor-details,studio001/tiktok-shop-products-sellers-api,studio001/tiktok-shop-best-sellers-scraper,studio001/tiktok-shop-seller-store-scraper",
      "headers": {
        "Authorization": "Bearer ${input:apify-token}"
      }
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)
```json
{
  "mcpServers": {
    "tiktok-shop-us": {
      "serverUrl": "https://mcp.apify.com/?tools=fetch-actor-details,studio001/tiktok-shop-products-sellers-api,studio001/tiktok-shop-best-sellers-scraper,studio001/tiktok-shop-seller-store-scraper",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    }
  }
}
```

### Claude Desktop (OAuth — No Token Needed)
Open **Settings → Connectors → Add custom connector** and paste:
```text
https://mcp.apify.com/?tools=fetch-actor-details,studio001/tiktok-shop-products-sellers-api,studio001/tiktok-shop-best-sellers-scraper,studio001/tiktok-shop-seller-store-scraper
```

---

## Honest Pricing Comparison

Read from the public Apify API on 2026-12-31. The start fee is for one run at the Actor's default memory. Other Actors are compared at [studio001.dev/#compare](https://studio001.dev/#compare).

| Option | Typical Cost | Notes & Honest Trade-offs |
|---|---|---|
| **Studio 001 TikTok Shop US (3 Actors)** | **$1.80–$2.40/1K Gold** ($2.50–$3.00 Free) | `$0.00005` start fee, `$0` on blocks and errors, platform usage included, `primary_image_url`, GMV velocity, store audit, dataset chaining and change tracking. US TikTok Shop only. |
| `pro100chok/tiktok-shop-scraper-usage` | $1.22/1K Gold ($2.00 Free) | Cheaper per row; platform usage is paid by the user on top. `446` users in 30 days, `5.0/5` from 1 review. |
| `trakk/tiktok-shop-search-scraper` | $1.22/1K Gold ($2.00 Free) | Cheaper per row, and a full product row costs the same as a list row. Tracks changes between runs. Platform usage is paid by the user on top. `227` users in 30 days. |
| `harshmaur/tiktok-shop-scraper` | $1.80/1K Gold ($2.00 Free); full details +$1.50/1K | Products, sales, prices and stores. Full details are on by default; turn off `scrapeProductDetails` for the list price. `293` users in 30 days, `5.0/5` from 10 reviews. |
| `lergassy/tiktok-shop-top-products-scraper` | $3.00/1K on every plan + $0.025/run | Top products with revenue and growth in 15 countries. An input that returns data is billed as at least 25 rows; product analytics rows cost $66/1K Gold ($72 Free). `964` users in 30 days, `5.0/5` from 2 reviews. |
| `unseenuser/TikTok-Shop-Scraper` | $4.50/1K on every plan | Products, reviews, shop catalogs and creator showcases. `205` users in 30 days, `5.0/5` from 5 reviews. |
| `pratikdani/tiktok-shop-search-scraper` | $9.00/1K Gold ($15.00 Free) + $0.008/run | Search results, up to 10 products per run. Free plans get 5 products per run and 25 in total. `327` users in 30 days, `3.4/5` from 4 reviews. |

On Free, pro100chok, trakk and harshmaur charge less per list row than any of our three Actors. On Gold, pro100chok and trakk do before platform usage, and harshmaur matches Best Sellers and Seller Store and is below Products & Sellers ($2.40).

> **Spend safety:** Pass `maxTotalChargeUsd` on any Actor call to hard-cap every agent prompt or scheduled cron run to the cent.

---

## More Studio 001 MCP Tools & Workflows

- **All Studio 001 Actors in one MCP URL:** [`studio001inc/studio001-agent-tools`](https://github.com/studio001inc/studio001-agent-tools)
- **Live competitor price audit & interactive MCP builder:** [studio001.dev](https://studio001.dev/)
- **n8n templates (12 workflows), Clay waterfalls & Python pipelines:** [`studio001inc/studio001-apify-clients`](https://github.com/studio001inc/studio001-apify-clients)
- **Coupang Korea MCP Server (쿠팡 MCP):** [`studio001inc/coupang-korea-mcp`](https://github.com/studio001inc/coupang-korea-mcp)

## License

MIT — see [LICENSE](./LICENSE).
