# Shoomaii Real-Time Data MCP Servers

Eleven **Streamable HTTP** [Model Context Protocol (MCP)](https://modelcontextprotocol.io) servers on Apify. Three run as always-on Apify Standby servers; the other eight run through [Apify's MCP server](https://docs.apify.com/mcp) as batch runs. Connect Claude, Cursor, Windsurf, VS Code, or any MCP-compatible AI agent to live structured data with **zero third-party API keys, zero cookies, and zero proxies** — only your Apify API token.

> This repository hosts the official documentation, client setup snippets, and [Official MCP Registry](https://registry.modelcontextprotocol.io) manifests (`server.json`) for Shoomaii's live remote MCP servers on Apify.

> **Need an MCP server for your own API?** I build them to order. See [Custom MCP servers](#custom-mcp-servers-for-your-api).

## Live Remote MCP Servers

Eight servers have their direct Standby endpoint paused. They connect through Apify's MCP server instead, where each one is a single tool named `shoomaii--<actor-name>` that runs the Actor as a batch run with its normal input. You can also run any of them as a regular Actor run from its Apify Store page or the Apify API.

| Server | MCP Endpoint (Streamable HTTP) | MCP Tool(s) | Apify Store | Registry Manifest |
|---|---|---|---|---|
| **Company Jobs & Salaries (6 ATS Platforms)** | `https://mcp.apify.com/?tools=shoomaii/ats-jobs-actor` | `shoomaii--ats-jobs-actor` (batch run) | [Apify Store](https://apify.com/shoomaii/ats-jobs-actor) | [`servers/ats-jobs`](./servers/ats-jobs/) |
| **Prediction Markets: Polymarket & Kalshi Odds** | `https://mcp.apify.com/?tools=shoomaii/prediction-markets-odds` | `shoomaii--prediction-markets-odds` (batch run) | [Apify Store](https://apify.com/shoomaii/prediction-markets-odds) | [`servers/prediction-markets-odds`](./servers/prediction-markets-odds/) |
| **Prediction Markets Arbitrage & L2 Slippage** | `https://mcp.apify.com/?tools=shoomaii/prediction-markets-arb` | `shoomaii--prediction-markets-arb` (batch run) | [Apify Store](https://apify.com/shoomaii/prediction-markets-arb) | [`servers/prediction-markets-arb`](./servers/prediction-markets-arb/) |
| **Company Hiring Intelligence & Tech Stack** | `https://mcp.apify.com/?tools=shoomaii/company-hiring-intelligence` | `shoomaii--company-hiring-intelligence` (batch run) | [Apify Store](https://apify.com/shoomaii/company-hiring-intelligence) | [`servers/company-hiring-intelligence`](./servers/company-hiring-intelligence/) |
| **Podcast & Newsletter Sponsor Intelligence** | `https://mcp.apify.com/?tools=shoomaii/podcast-newsletter-sponsor-intel` | `shoomaii--podcast-newsletter-sponsor-intel` (batch run) | [Apify Store](https://apify.com/shoomaii/podcast-newsletter-sponsor-intel) | [`servers/podcast-newsletter-sponsors`](./servers/podcast-newsletter-sponsors/) |
| **US WARN Act Layoff Tracker** | `https://mcp.apify.com/?tools=shoomaii/us-warn-act-layoffs` | `shoomaii--us-warn-act-layoffs` (batch run) | [Apify Store](https://apify.com/shoomaii/us-warn-act-layoffs) | [`servers/us-warn-act-layoffs`](./servers/us-warn-act-layoffs/) |
| **Company Dossier & Signals API** | `https://mcp.apify.com/?tools=shoomaii/company-dossier` | `shoomaii--company-dossier` (batch run) | [Apify Store](https://apify.com/shoomaii/company-dossier) | [`servers/company-dossier`](./servers/company-dossier/) |
| **B2B SaaS Pricing Extractor & Change Monitor** | `https://mcp.apify.com/?tools=shoomaii/saas-pricing-monitor` | `shoomaii--saas-pricing-monitor` (batch run) | [Apify Store](https://apify.com/shoomaii/saas-pricing-monitor) | [`servers/saas-pricing-monitor`](./servers/saas-pricing-monitor/) |
| **Perspective API Alternative: Toxicity & Moderation API** | `https://shoomaii--perspective-api-alternative.apify.actor/mcp` | `analyze_comments_toxicity` | [Apify Store](https://apify.com/shoomaii/perspective-api-alternative) | [`servers/perspective-api-alternative`](./servers/perspective-api-alternative/) |
| **Website Contact Details, Email & Company Dossier Extractor** | `https://shoomaii--contact-info-dossier.apify.actor/mcp` | `extract_website_contacts_and_dossier` | [Apify Store](https://apify.com/shoomaii/contact-info-dossier) | [`servers/contact-info-dossier`](./servers/contact-info-dossier/) |
| **Store Return & Shipping Policy Extractor** | `https://shoomaii--store-return-shipping-policy-extractor.apify.actor/mcp` | `get_store_policies` | [Apify Store](https://apify.com/shoomaii/store-return-shipping-policy-extractor) | [`servers/store-return-shipping-policy-extractor`](./servers/store-return-shipping-policy-extractor/) |

---

## Quick Start

### 1. Get an Apify Token (Free Tier Available)
Create or sign in to an Apify account and copy your Personal API Token from **Settings → API & Integrations** (`https://console.apify.com/settings/integrations`).

### 2. Choose the configuration for your client

#### VS Code and Copilot

- For editor-managed VS Code workspaces, merge [vscode-mcp.json](./vscode-mcp.json) into `.vscode/mcp.json`. Enter the token at the password prompt.
- For native Copilot, merge [copilot-mcp.json](./copilot-mcp.json) into `~/.copilot/mcp-config.json`. Set `APIFY_TOKEN` in your local environment before launching the client.

Keep any existing entries and select just the servers you need. See the [VS Code configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration). Keep credentials out of version control.

To check Company Dossier, verify that `https://mcp.apify.com/?tools=shoomaii/company-dossier` lists `shoomaii--company-dossier`. Calling the tool for a company can incur Apify usage charges.

#### Clients accepting the streamable-http transport alias

Copy the full config from [`mcp-servers.json`](./mcp-servers.json), or add any single server:

```json
{
  "mcpServers": {
    "company-jobs-salaries": {
      "type": "streamable-http",
      "url": "https://mcp.apify.com/?tools=shoomaii/ats-jobs-actor",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

#### Claude Code CLI
```bash
claude mcp add --transport http company-jobs-salaries \
  "https://mcp.apify.com/?tools=shoomaii/ats-jobs-actor" \
  --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

#### Unified Apify MCP Gateway (OAuth — No Token Required in Config)
Prefer one OAuth connection for all eleven Actors through Apify's hosted gateway?

```
https://mcp.apify.com/?actors=shoomaii/ats-jobs-actor,shoomaii/prediction-markets-odds,shoomaii/prediction-markets-arb,shoomaii/company-hiring-intelligence,shoomaii/podcast-newsletter-sponsor-intel,shoomaii/us-warn-act-layoffs,shoomaii/company-dossier,shoomaii/saas-pricing-monitor,shoomaii/perspective-api-alternative,shoomaii/contact-info-dossier,shoomaii/store-return-shipping-policy-extractor
```

---

## For AI Agents: Pay Per Use Without an Apify Account (Experimental)

An AI agent can run all eleven Actors without signing up for Apify or having a person set up billing. It pays once through [Apify AGI](https://agi.apify.com) and gets a prepaid, spend-capped Apify API token that works like a regular one. All eleven Actors use limited permissions, which prepaid tokens require.

1. **Read the current terms** at [agi.apify.com](https://agi.apify.com), then list the payment methods: `GET https://agi.apify.com/protocols`. Apify currently accepts x402 (USDC on Base or Solana), MPP (stablecoins on Tempo or Solana), a US-issued card sent over MPP, and Skyfire.
2. **Buy a token** for $1 or more, for example `GET https://agi.apify.com/protocols/x402/prepaid-tokens?amount=1&currency=usd`. AGI answers with a payment challenge; pay it and repeat the request with the signed credential to receive the token. Agents with a Coinbase Agentic Wallet can follow Apify's [x402 skill](https://raw.githubusercontent.com/apify/awesome-skills/refs/heads/main/skills/apify-x402-agentic-wallet/SKILL.md).
3. **Connect through Apify's MCP server** with the token as a Bearer header. Each Actor becomes its own tool, named like `shoomaii--company-dossier`:

   ```json
   {
     "mcpServers": {
       "shoomaii-data": {
         "url": "https://mcp.apify.com/?tools=shoomaii/ats-jobs-actor,shoomaii/prediction-markets-odds,shoomaii/prediction-markets-arb,shoomaii/company-hiring-intelligence,shoomaii/podcast-newsletter-sponsor-intel,shoomaii/us-warn-act-layoffs,shoomaii/company-dossier,shoomaii/saas-pricing-monitor,shoomaii/perspective-api-alternative,shoomaii/contact-info-dossier,shoomaii/store-return-shipping-policy-extractor",
         "headers": {
           "Authorization": "Bearer YOUR_PREPAID_TOKEN"
         }
       }
     }
   }
   ```

   Or call the REST API with the same header, for example `POST https://api.apify.com/v2/actors/shoomaii~contact-info-dossier/run-sync-get-dataset-items` with the Actor input as the JSON body. Each Actor's input is described at `https://apify.com/shoomaii/<actor-name>.md`.
4. **Check the balance** any time: `GET https://agi.apify.com/prepaid-tokens/balance` with the same header.

Each run is charged at the Actor's normal pay-per-event price, taken from the token's balance. Per [Apify's agentic payments docs](https://docs.apify.com/agents/payments) (checked December 2026): the balance is a hard spending cap, the token expires 14 days after purchase, unused balance is non-refundable, and a prepaid account is also capped at 1,000 compute units. Apify labels the feature experimental and may change it, so check those docs and AGI's own terms before paying. Treat the token like a password.

---

## What Each Server Does

### 1. Company Jobs & Salaries (`io.github.Shoomaii/ats-jobs`)
Query live open roles across **Greenhouse, Lever, Ashby, SmartRecruiters, Recruitee, and Personio** in one normalized schema: job title, seniority, ISO-2 country, location, remote flag, extracted salary range, posted date, apply link, and job description.
- **Tool:** `shoomaii--ats-jobs-actor` via Apify's MCP server (batch run; direct server mode paused)
- **Store:** https://apify.com/shoomaii/ats-jobs-actor

### 2. Prediction Markets Odds (`io.github.Shoomaii/prediction-markets-odds`)
Fetch live normalized probabilities, bid/ask spreads, 24h USD volume, and close dates across **Polymarket and Kalshi** with sub-second cached responses and keyword/category/volume filters.
- **Tool:** `shoomaii--prediction-markets-odds` via Apify's MCP server (batch run; direct server mode paused)
- **Store:** https://apify.com/shoomaii/prediction-markets-odds

### 3. Prediction Markets Arbitrage & L2 Slippage (`io.github.Shoomaii/prediction-markets-arb`)
Match equivalent binary markets across **Polymarket and Kalshi**, walk live L2 orderbooks, calculate fee-adjusted net arbitrage percentage and executable VWAP slippage at $100 / $1,000 / $10,000, and flag UMA vs. CFTC resolution rule risk.
- **Tool:** `shoomaii--prediction-markets-arb` via Apify's MCP server (batch run; direct server mode paused)
- **Store:** https://apify.com/shoomaii/prediction-markets-arb

### 4. Company Hiring Intelligence & Tech Stack (`io.github.Shoomaii/company-hiring-intelligence`)
Turn company domains into Clay/RevOps-ready hiring intelligence: auto-discovers ATS boards and returns open role counts, Engineering / GTM / AI headcount mix, seniority distribution, USD salary medians, and 80+ internal tech stack tools mined from live job descriptions.
- **Tool:** `shoomaii--company-hiring-intelligence` via Apify's MCP server (batch run; direct server mode paused)
- **Store:** https://apify.com/shoomaii/company-hiring-intelligence

### 5. Podcast & Newsletter Sponsor Intelligence (`io.github.Shoomaii/podcast-newsletter-sponsors`)
Pass podcast show names, Apple Podcasts URLs, RSS feeds, or Substack/Beehiiv newsletters to extract active brand sponsors, promo codes, vanity/UTM links, placement dates, and repeat-sponsor counts.
- **Tool:** `shoomaii--podcast-newsletter-sponsor-intel` via Apify's MCP server (batch run; direct server mode paused)
- **Store:** https://apify.com/shoomaii/podcast-newsletter-sponsor-intel

### 6. US WARN Act Layoff Tracker (`io.github.Shoomaii/us-warn-act-layoffs`)
Query official US state WARN Act mass-layoff and facility closure filings across **CA, NY, WA, MD, OR, WI, and IN** in one normalized schema with public stock ticker and domain mapping.
- **Tool:** `shoomaii--us-warn-act-layoffs` via Apify's MCP server (batch run; direct server mode paused)
- **Store:** https://apify.com/shoomaii/us-warn-act-layoffs

### 7. Company Dossier & Signals API (`io.github.Shoomaii/company-dossier`)
Assemble a complete company intelligence dossier in `<3s` per domain: site summary & key links, Cloudflare DoH MX/SPF/DMARC security grade, tech stack, Trust Center vendor, `llms.txt`, live ATS headcount, and GitHub pulse.
- **Tool:** `shoomaii--company-dossier` via Apify's MCP server (batch run; direct server mode paused)
- **Store:** https://apify.com/shoomaii/company-dossier

### 8. B2B SaaS Pricing Extractor & Change Monitor (`io.github.Shoomaii/saas-pricing-monitor`)
Auto-discover SaaS `/pricing` pages and deterministically extract structured plan tiers (monthly/annual price, seat vs. usage, free tier, trial, Contact Sales, and Enterprise SSO paywall).
- **Tool:** `shoomaii--saas-pricing-monitor` via Apify's MCP server (batch run; direct server mode paused)
- **Store:** https://apify.com/shoomaii/saas-pricing-monitor

### 9. Perspective API Alternative: Toxicity & Moderation API (`io.github.Shoomaii/perspective-api-alternative`)
Score comments for toxicity with the same attributes and response shape as Google's Perspective API, which shuts down on December 31, 2026. Seven attributes come from a multilingual model; the rest of Perspective's attributes are approximate English-only scores, flagged as such. $0.25 per 1,000 scored comments.
- **Tool:** `analyze_comments_toxicity`
- **Store:** https://apify.com/shoomaii/perspective-api-alternative

### 10. Website Contact Details, Email & Company Dossier Extractor (`io.github.Shoomaii/contact-info-dossier`)
Emails, phones, social profiles, mail setup (MX, SPF, DMARC), tech stack and contact, pricing and careers links for any list of company websites. One flat $0.002 per domain, however many pages are read. No browser or proxies.
- **Tool:** `extract_website_contacts_and_dossier`
- **Store:** https://apify.com/shoomaii/contact-info-dossier

### 11. Store Return & Shipping Policy Extractor (`io.github.Shoomaii/store-return-shipping-policy-extractor`)
Return and shipping terms from any online store as fields: return window, exchanges, who pays return shipping, restocking fee, refund method, free-shipping threshold and delivery days, each with the sentence it was read from. Also fills ChatGPT and Google Merchant Center return fields. $0.006 per store read; unreadable stores are free.
- **Tool:** `get_store_policies`
- **Store:** https://apify.com/shoomaii/store-return-shipping-policy-extractor

---

## Custom MCP Servers for Your API

The servers above are built and run by the same person who will build yours. If you want Claude, ChatGPT, Cursor or another AI agent to use your own API, database or internal tool, I can build the MCP server for it.

| Package | Price | What you get |
|---|---|---|
| **Starter server** | $80 | One server for one API or database, up to 3 read-only tools, runs locally, tested in one AI client |
| **Hosted server** | $240 | Up to 6 tools, API key or token auth, hosted on your own Cloudflare or Apify account, tested in 2 AI clients, walkthrough video |
| **Launch & earn** | $520 | Up to 10 tools, an Official MCP Registry listing under your name, and pay-per-call billing so others can pay to use it |

Every build includes:
- TypeScript (official MCP SDK) or Python, with full source you own
- Read-only tools by default; write actions only where you approve them
- Credentials kept in environment variables, never in code
- A test report covering each tool, a setup guide and config snippets for your clients
- 7 days of free fixes after delivery (14 days for Launch & earn)

**To start:** [open a custom build request](https://github.com/Shoomaii/shoomaii-mcp-servers/issues/new?template=custom-mcp-server.yml) describing what the AI should connect to and do. The issue is public, so leave out keys and confidential details; we'll agree scope there and move the rest to a private channel. You can pay through Fiverr, Contra or a direct invoice.

## Authentication & Billing

All servers run remotely on Apify, three on Standby and eight through Apify's MCP server. Calls authenticate with the caller's own Apify account (Bearer token or Apify MCP OAuth) and use transparent **Pay-Per-Event** pricing directly on the [Apify Store](https://apify.com/shoomaii). AI agents without an Apify account can pay with a prepaid token instead; see [For AI Agents](#for-ai-agents-pay-per-use-without-an-apify-account-experimental).

## License

Documentation and registry manifests in this repository are released under the [MIT License](./LICENSE).
