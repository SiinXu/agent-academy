# DataToll MCP and live API

[![Glama MCP connector](https://glama.ai/mcp/connectors/app.datatoll/commercial-intel/badges/score.svg)](https://glama.ai/mcp/connectors/app.datatoll/commercial-intel) [![ByKite/datatoll-mcp MCP server](https://glama.ai/mcp/servers/ByKite/datatoll-mcp/badges/score.svg)](https://glama.ai/mcp/servers/ByKite/datatoll-mcp)

Version 0.6.0 connects MCP clients to all eight free DataToll extractors over Streamable HTTP or local stdio: Google Ads, ATS job boards, Shopify storefronts, YouTube transcripts, App Store and Google Play reviews, Google Patents, public Telegram channels and UK Companies House. Try `GET https://datatoll.app/v1/extract/ats-jobs-radar?provider=ashby&company=linear` to inspect live JSON without an MCP client.

## Connect

Connect a Streamable HTTP client to `https://datatoll.app/mcp` for all eight tools. No registration or API key is required.

For a local stdio client, use Node.js 20 or later and run `npx -y datatoll-mcp`. The bridge has no third-party dependencies:

```json
{
  "mcpServers": {
    "datatoll": { "command": "npx", "args": ["-y", "datatoll-mcp"] }
  }
}
```

Call `tools/list` to read the input schemas. For example, call `extract_ats_jobs_radar` with `{"provider":"ashby","company":"linear"}`. Each tool is free ($0.00). SchemaGuard validates up to 20 records per call, or 2 full video transcripts with available chapters for YouTube. MCP and REST share 20 calls per IP per rolling 24 hours and 8 per minute, with a global limit of 500 calls per rolling 24 hours.

## Tools, bulk exports and n8n templates

For a client that needs just one tool, replace `datatoll-mcp` in the stdio configuration with its single-tool npm package name.

| Tool | Single-tool npm package | Apify Store price per 1,000 | Apify $5/mo free credit covers | n8n template |
|---|---|---:|---:|---|
| [`extract_youtube_transcript_intel`](https://datatoll.app/youtube-transcript) | [mcp-youtube-transcripts](https://www.npmjs.com/package/mcp-youtube-transcripts) | [$0.60 / 1,000 videos](https://apify.com/tokenkite/youtube-transcript-intel) | ~8,300 videos | [Download JSON](https://datatoll.app/templates/n8n/youtube-transcript-chapters-briefing.json) |
| [`extract_ats_jobs_radar`](https://datatoll.app/tech-jobs) | [ats-job-boards-mcp](https://www.npmjs.com/package/ats-job-boards-mcp) | [$0.90 / 1,000 jobs](https://apify.com/tokenkite/ats-jobs-radar) | ~5,500 jobs | [Download JSON](https://datatoll.app/templates/n8n/ats-hiring-intent-radar.json) |
| [`extract_google_ads_intel`](https://datatoll.app/google-ads) | [google-ads-transparency-mcp](https://www.npmjs.com/package/google-ads-transparency-mcp) | [$0.60 / 1,000 ads](https://apify.com/tokenkite/google-ads-intel) | ~8,300 ads | [Download JSON](https://datatoll.app/templates/n8n/google-ads-competitor-spy-slack.json) |
| [`extract_shopify_intel`](https://datatoll.app/shopify-spy) | [shopify-storefront-mcp](https://www.npmjs.com/package/shopify-storefront-mcp) | [$0.50 / 1,000 products](https://apify.com/tokenkite/shopify-intel) | ~10,000 products | [Download JSON](https://datatoll.app/templates/n8n/shopify-price-drop-restock-monitor.json) |
| [`extract_app_reviews_intel`](https://datatoll.app/app-reviews) | [app-store-reviews-mcp](https://www.npmjs.com/package/app-store-reviews-mcp) | [$0.06 / 1,000 items](https://apify.com/tokenkite/app-reviews-intel) | ~83,000 reviews | [Download JSON](https://datatoll.app/templates/n8n/app-reviews-pain-point-alert.json) |
| [`extract_google_patents_intel`](https://datatoll.app/google-patents) | [google-patents-mcp](https://www.npmjs.com/package/google-patents-mcp) | [$0.80 / 1,000 patents](https://apify.com/tokenkite/google-patents-intel) | ~6,200 patents | [Download JSON](https://datatoll.app/templates/n8n/google-patents-prior-art-radar.json) |
| [`extract_telegram_channel_intel`](https://datatoll.app/telegram-channels) | [telegram-public-channel-mcp](https://www.npmjs.com/package/telegram-public-channel-mcp) | [$0.35 / 1,000 messages](https://apify.com/tokenkite/telegram-channel-intel) | ~14,200 messages | [Download JSON](https://datatoll.app/templates/n8n/telegram-channel-signal-monitor.json) |
| [`extract_uk_companies_house`](https://datatoll.app/uk-companies) | [uk-companies-house-mcp](https://www.npmjs.com/package/uk-companies-house-mcp) | [$0.90 / 1,000 companies](https://apify.com/tokenkite/uk-companies-house) | ~5,500 companies | [Download JSON](https://datatoll.app/templates/n8n/uk-companies-house-kyb-lookup.json) |

A combined free MCP starter workflow is also included at `n8n/zero-auth-mcp-free-radar.json`.

For a bulk export beyond 20 records or a scheduled job, open the corresponding Apify Store Actor above. All eight Actors use Pay-Per-Event pricing with a $0 start fee, charge only for validated rows and run inside the free Apify monthly credit tier. A free MCP call never starts a paid Actor.

[Website](https://datatoll.app/) · [Developer guide](https://datatoll.app/developers) · [Apify Actors](https://datatoll.app/apify) · [JSON catalog](https://datatoll.app/v1/catalog) · [llms.txt](https://datatoll.app/llms.txt)
