# DataToll MCP and live API

[![Glama MCP connector](https://glama.ai/mcp/connectors/app.datatoll/commercial-intel/badges/score.svg)](https://glama.ai/mcp/connectors/app.datatoll/commercial-intel) [![ByKite/datatoll-mcp MCP server](https://glama.ai/mcp/servers/ByKite/datatoll-mcp/badges/score.svg)](https://glama.ai/mcp/servers/ByKite/datatoll-mcp)

The v0.5.0 stdio bridge connects to the same free gateway as the REST API. Try `GET https://datatoll.app/v1/extract/ats-jobs-radar?provider=ashby&company=linear` for JSON without an MCP client.

## Connect

Connect a Streamable HTTP client to `https://datatoll.app/mcp` for all five tools. No registration or API key is required.

For a local stdio client, use Node.js 20 or later and run `npx -y datatoll-mcp`. The bridge has no third-party dependencies:

```json
{
  "mcpServers": {
    "datatoll": { "command": "npx", "args": ["-y", "datatoll-mcp"] }
  }
}
```

Call `tools/list` to read the input schemas. For example, call `extract_ats_jobs_radar` with `{"provider":"ashby","company":"linear"}`. Each tool is free ($0.00). SchemaGuard validates up to 20 records per call, or 2 full video transcripts with available chapters for YouTube. MCP and REST share 20 calls per IP per rolling 24 hours and 8 per minute, with a global limit of 500 calls per rolling 24 hours.

## Tools and bulk exports

For a client that needs just one tool, replace `datatoll-mcp` in the stdio configuration with its package name.

| Tool | Single-tool npm package | Apify Store price per 1,000 | n8n template |
|---|---|---:|---|
| `extract_youtube_transcript_intel` | [mcp-youtube-transcripts](https://www.npmjs.com/package/mcp-youtube-transcripts) | [$1.20 / 1,000 videos](https://apify.com/tokenkite/youtube-transcript-intel) | [Download JSON](https://datatoll.app/templates/n8n/youtube-transcript-chapters-briefing.json) |
| `extract_ats_jobs_radar` | [ats-job-boards-mcp](https://www.npmjs.com/package/ats-job-boards-mcp) | [$1.40 / 1,000 jobs](https://apify.com/tokenkite/ats-jobs-radar) | [Download JSON](https://datatoll.app/templates/n8n/zero-auth-mcp-free-radar.json) |
| `extract_google_ads_intel` | [google-ads-transparency-mcp](https://www.npmjs.com/package/google-ads-transparency-mcp) | [$0.90 / 1,000 ads](https://apify.com/tokenkite/google-ads-intel) | [Download JSON](https://datatoll.app/templates/n8n/google-ads-competitor-spy-slack.json) |
| `extract_shopify_intel` | [shopify-storefront-mcp](https://www.npmjs.com/package/shopify-storefront-mcp) | [$0.50 / 1,000 products](https://apify.com/tokenkite/shopify-intel) | [Download JSON](https://datatoll.app/templates/n8n/shopify-price-drop-restock-monitor.json) |
| `extract_app_reviews_intel` | [app-store-reviews-mcp](https://www.npmjs.com/package/app-store-reviews-mcp) | [$0.35 / 1,000 items](https://apify.com/tokenkite/app-reviews-intel) | [Download JSON](https://datatoll.app/templates/n8n/app-reviews-pain-point-alert.json) |

For a bulk export of 1,000 or more items or a scheduled job, open the corresponding Apify Store Actor above. All five have a $0 start fee. A free MCP call never starts a paid Actor.

[Website](https://datatoll.app/) · [Developer guide](https://datatoll.app/developers) · [JSON catalog](https://datatoll.app/v1/catalog) · [llms.txt](https://datatoll.app/llms.txt)
