# DataToll Commercial Intelligence · Official MCP Server (`datatoll-mcp`)

[![Live Sandbox](https://img.shields.io/badge/Live_Sandbox-Try_in_Browser_(Free)-10b981)](https://datatoll.app/#sandbox)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-app.datatoll%2Fcommercial--intel-0f766e)](https://registry.modelcontextprotocol.io/v0/servers?search=app.datatoll/commercial-intel)
[![ByKite/datatoll-mcp MCP server](https://glama.ai/mcp/servers/ByKite/datatoll-mcp/badges/score.svg)](https://glama.ai/mcp/servers/ByKite/datatoll-mcp)
[![Glama MCP Connector](https://glama.ai/mcp/connectors/app.datatoll/commercial-intel/badges/score.svg)](https://glama.ai/mcp/connectors/app.datatoll/commercial-intel)
[![npm version](https://img.shields.io/npm/v/datatoll-mcp?color=2563eb)](https://www.npmjs.com/package/datatoll-mcp)
[![Node.js](https://img.shields.io/badge/node-%3E%3D20.0.0-339933)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate)](https://opensource.org/licenses/MIT)

Query live public **Google Ads Transparency creatives**, **ATS job postings** (Ashby, Greenhouse, Lever & SmartRecruiters), **Shopify products, variants & stock**, **YouTube transcripts & chapters**, and **App Store & Google Play reviews** through MCP. DataToll validates each batch against its data contract.

- **Try in Browser (Zero Login)**: Test all five extractors in the [live sandbox](https://datatoll.app/#sandbox).
- **Free live preview (`stdio` / HTTP)**: Run `npx -y datatoll-mcp` without a wallet or API key. Call any `extract_*` tool with its usual selectors for up to 25 validated records per call (5 for YouTube), with 100 free calls per IP per 24 hours.
- **Billing**: Paid requests follow `Verify -> Extract -> SchemaGuard Validate -> Persist -> Settle -> Deliver`. Empty results, upstream anti-bot blocks, and layout drift cost **`$0.00`**.
- **Optional Base Mainnet `x402` Auto-Signing**: Configure a dedicated Base USDC key (`DATATOLL_EVM_PRIVATE_KEY`) to sign gasless EIP-3009 `TransferWithAuthorization` quotes locally (`$0.005–$0.008 USDC/call`), protected by a hard client-side per-call cap (`DATATOLL_MAX_USDC`, default `$0.01`).

---

## Available MCP Tools

| Tool Name | Data Source | Pricing | Max Items / Call | Validated Key Fields |
| :--- | :--- | :--- | :--- | :--- |
| `preview_datatoll_sample` | All five sources | **Free (`$0.00`)** | 25 items (5 for YouTube) | Live sample matching full contract schema (zero auth) |
| `extract_shopify_intel` | Public Shopify Storefronts | **`$0.005 USDC`** (`x402`) | 100 products | `product_id`, `title`, `price_min`, `discount_pct`, `in_stock`, `variant_count`, `product_url` |
| `extract_google_ads_intel` | Google Ads Transparency RPC | **`$0.006 USDC`** (`x402`) | 100 creatives | `creative_id`, `advertiser_name`, `ad_format`, `days_active`, `first_shown`, `last_shown`, `transparency_url` |
| `extract_ats_jobs_radar` | Ashby, Greenhouse, Lever, SmartRecruiters | **`$0.008 USDC`** (`x402`) | 100 postings | `job_id`, `ats_provider`, `company_slug`, `title`, `department`, `location`, `is_remote`, `salary_summary`, `job_url` |
| `extract_youtube_transcript_intel` | Public YouTube captions and chapters | **`$0.006 USDC`** (`x402`) | 10 videos | `video_id`, `channel_name`, `language_code`, `transcript_text`, `segments`, `chapters` |
| `extract_app_reviews_intel` | App Store & Google Play | **`$0.005 USDC`** (`x402`) | 100 records | `record_id`, `rating`, `content`, `developer_reply`, `app_version` |

For YouTube, pass `{"video":"aircAruvnKk","language":"en"}`. `video` accepts an 11-character ID, a YouTube URL, or a comma-separated list. `language` defaults to `en` and falls back to an available caption track.

> All tools declare MCP `annotations: { "readOnlyHint": true, "destructiveHint": false }` and return both human-readable JSON and typed `structuredContent` matching `outputSchema`.

---

## Quickstart

### Option 1: Remote Streamable HTTP (Zero Install — Cursor, Claude Code, VS Code, Windsurf)

If your MCP client supports remote Streamable HTTP, connect to `/mcp/free` for automatic previews on unsigned `extract_*` calls:

```json
{
  "mcpServers": {
    "datatoll": {
      "type": "http",
      "url": "https://datatoll.app/mcp/free"
    }
  }
}
```

The standard `https://datatoll.app/mcp` endpoint returns an HTTP 402 quote for unsigned `extract_*` calls. Both endpoints accept x402 authorizations for full batches.

### Option 2: Stdio Bridge — Free Preview Mode (Claude Desktop & Stdio Clients)

No environment variables are required. When an `extract_*` call receives an HTTP 402 quote, the bridge calls `preview_datatoll_sample` with the same selectors. Both preview modes share the same daily quota. When it runs out, the tool returns `preview_rate_limit_exceeded` with links for paid access.

```json
{
  "mcpServers": {
    "datatoll": {
      "command": "npx",
      "args": ["-y", "datatoll-mcp"]
    }
  }
}
```

### Option 3: Autonomous `x402` Auto-Pay Mode

Install globally (so optional `viem` signing support is present) and attach a dedicated low-balance Base Mainnet wallet funded with `$1–$5 USDC` (EIP-3009 signatures are gasless — no ETH required):

```bash
npm install -g datatoll-mcp
```

```json
{
  "mcpServers": {
    "datatoll": {
      "command": "datatoll-mcp",
      "env": {
        "DATATOLL_EVM_PRIVATE_KEY": "0xYOUR_DEDICATED_AGENT_WALLET_KEY",
        "DATATOLL_MAX_USDC": "0.01"
      }
    }
  }
}
```

---

## Environment Variables & Safety Controls

| Variable | Default | Description |
| :--- | :--- | :--- |
| `DATATOLL_MCP_URL` | `https://datatoll.app/mcp` | Upstream Streamable HTTP MCP endpoint |
| `DATATOLL_EVM_PRIVATE_KEY` | *(unset)* | Optional dedicated Base Mainnet private key for gasless EIP-3009 USDC signing. Never transmitted over the network — only bounded `X-PAYMENT` headers are sent |
| `DATATOLL_MAX_USDC` | `0.01` | Hard client-side per-call ceiling in USDC (`0 < value <= 1.0`). Quotes exceeding this limit are rejected locally before signing |

### Verify Locally

```bash
npx -y datatoll-mcp --self-test
```

---

## Bulk Exports (No Crypto Wallet Required)

Need 1,000+ rows on a recurring schedule or inside n8n / Make / Zapier? Run the same `SchemaGuard`-enforced extractors on Apify Store with a **`$0.00` start fee**:

- **Shopify Products, Prices & Inventory (`$0.80 / 1,000 items`)**: [`apify.com/tokenkite/shopify-intel`](https://apify.com/tokenkite/shopify-intel)
- **Google Ads Transparency Creatives (`$1.20 / 1,000 items`)**: [`apify.com/tokenkite/google-ads-intel`](https://apify.com/tokenkite/google-ads-intel)
- **Multi-ATS Job Postings Radar (`$1.50 / 1,000 items`)**: [`apify.com/tokenkite/ats-jobs-radar`](https://apify.com/tokenkite/ats-jobs-radar)
- **YouTube Transcripts & Chapters (`$1.20 / 1,000 items`)**: [`apify.com/tokenkite/youtube-transcript-intel`](https://apify.com/tokenkite/youtube-transcript-intel)
- **App Store & Google Play Reviews (`$0.35 / 1,000 items`)**: [`apify.com/tokenkite/app-reviews-intel`](https://apify.com/tokenkite/app-reviews-intel)

---

## Single-Tool Vertical MCP Packages (Lean Context Window)

Prefer installing only one specific tool so your agent's tool list stays ultra-lean? Each DataToll extractor is also available as a standalone zero-key npm & Official MCP Registry package:

| npm Package (`npx -y <pkg>`) | Official MCP Registry ID | Dedicated Tool |
| :--- | :--- | :--- |
| [`mcp-youtube-transcripts`](https://www.npmjs.com/package/mcp-youtube-transcripts) | `app.datatoll/youtube-transcripts` | `extract_youtube_transcript_intel` |
| [`ats-job-boards-mcp`](https://www.npmjs.com/package/ats-job-boards-mcp) | `app.datatoll/ats-job-boards` | `extract_ats_jobs_radar` |
| [`google-ads-transparency-mcp`](https://www.npmjs.com/package/google-ads-transparency-mcp) | `app.datatoll/google-ads-transparency` | `extract_google_ads_intel` |
| [`shopify-storefront-mcp`](https://www.npmjs.com/package/shopify-storefront-mcp) | `app.datatoll/shopify-storefront` | `extract_shopify_intel` |
| [`app-store-reviews-mcp`](https://www.npmjs.com/package/app-store-reviews-mcp) | `app.datatoll/app-store-reviews` | `extract_app_reviews_intel` |

---

## Machine Discovery & Protocol Endpoints

- **Gateway & Pricing Docs**: [`https://datatoll.app/`](https://datatoll.app/)
- **Live Contract Catalog (`JSON`)**: [`https://datatoll.app/v1/catalog`](https://datatoll.app/v1/catalog)
- **x402 / Bazaar Discovery Manifest**: [`https://datatoll.app/.well-known/x402`](https://datatoll.app/.well-known/x402)
- **LLM Context (`llms.txt`)**: [`https://datatoll.app/llms.txt`](https://datatoll.app/llms.txt)
