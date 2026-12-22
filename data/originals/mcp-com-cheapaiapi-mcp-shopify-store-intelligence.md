# Zero-Antibot B2B Data APIs & Native MCP Servers (`red_homeland` Suite)

**5 Production Actors Live Now on Apify Store** (+ **29 Additional Actors Rolling Out** as monthly Apify publication slots unlock) with **50 production-grade n8n v2 workflows (10 per live actor, verified in Docker n8n)** and Native MCP configs for **Claude, Cursor, LangGraph, n8n, and Make**.

> **Live Interactive Catalog & Guides:** [https://mcp.cheapaiapi.com](https://mcp.cheapaiapi.com)

> **Why Teams Switch to This Suite (Zero-Risk Guarantee)**
> - **Zero Browsers & Zero Proxy Bloat:** Powered by official public APIs, ATS JSON feeds, RDAP/DNS, RSS/Atom, and public registries—responses typically return in **<2 seconds** on **512 MB** containers.
> - **Pure Pay-Per-Event (`$0` Start Fee, Platform Compute Included):** Pay ONLY for valid extracted items. No actor start fees, no hidden compute surcharges.
> - **Zero Charge on 404 / Empty / Skipped Inputs:** Dead domains and invalid URLs never burn your credits.
> - **Limited Permissions Scope:** All Actors run under Apify's `Limited permissions` security model.
> - **Free Testing:** Try any live Actor or MCP server using Apify's `$5/mo` free monthly test credit.

---

## Quickstart (3 Ways to Connect to the 5 Live Actors)

### 1. Native MCP (Claude Desktop / Cursor / LangGraph)
Copy [`mcp-configs/claude_desktop_config.json`](./mcp-configs/claude_desktop_config.json) or [`mcp-configs/cursor_mcp.json`](./mcp-configs/cursor_mcp.json) and replace `YOUR_APIFY_TOKEN` with your Apify API token:

```json
{
  "mcpServers": {
    "red-homeland-live": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=red_homeland/ats-career-jobs-scraper,red_homeland/b2b-domain-email-tech-api,red_homeland/shopify-store-intelligence,red_homeland/app-store-review-intelligence,red_homeland/link-in-bio-creator-enricher",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### 2. Standby REST API (`curl`)
```bash
curl -s -X POST "https://red-homeland--b2b-domain-email-tech-api.apify.actor/enrich" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"domains":["stripe.com","linear.app"],"inspectWebsite":true,"extractContacts":true,"skipUnreachable":true}'
```

### 3. Production-Grade n8n v2 Workflows (50 Ready JSON Pipelines — 10 per Live Actor)
Import any workflow from [`n8n-templates/`](./n8n-templates/) into **n8n v2+**. Every workflow includes **8–11 functional nodes**, **3 color-coded setup notes**, and uses n8n's native **`httpBearerAuth`** credential (create a **Bearer Auth** credential with your Apify API token once—works in n8n Cloud and Self-Hosted with zero `$env` errors).

---

## Live Now on Apify Store (5 Production Actors + 50 n8n Workflows)

### 1. [Multi-ATS Career Site & Hiring Signals API](https://apify.com/red_homeland/ats-career-jobs-scraper) — `POST /jobs` · `$0.002/job + $0.003/board`
- **Replaces:** LinkedIn Recruiter / Clay (`$149–$499/mo`)
<details>
<summary>All 10 Production n8n v2 Workflows (9–11 nodes, Bearer Auth)</summary>

1. [Daily ATS Hiring -> Slack & Sheets](./n8n-templates/n8n-hiring-signals-alerts.json) (`9` nodes)
2. [Cross-Actor: Hiring -> B2B Enrich](./n8n-templates/n8n-ats-hiring-to-b2b-enriched-outbound.json) (`11` nodes)
3. [Recruiting Radar Webhook API](./n8n-templates/n8n-ats-webhook-recruiting-radar.json) (`8` nodes)
4. [3-Way P0/P1/P2 Switch Escalation Router](./n8n-templates/n8n-ats-career-jobs-scraper-04-switch-triage.json) (`9` nodes)
5. [Weekly Executive KPI Digest & Snapshot](./n8n-templates/n8n-ats-career-jobs-scraper-05-weekly-digest.json) (`8` nodes)
6. [Bulk Deduplication & Hygiene Sync](./n8n-templates/n8n-ats-career-jobs-scraper-06-bulk-dedupe.json) (`9` nodes)
7. [LLM-Ready Markdown Brief & Archive](./n8n-templates/n8n-ats-career-jobs-scraper-07-markdown-brief.json) (`8` nodes)
8. [CRM Pipeline Sync & Multi-Channel Alert](./n8n-templates/n8n-ats-career-jobs-scraper-08-crm-sync.json) (`9` nodes)
9. [Inbound Application Tier A/B/C Qualifier](./n8n-templates/n8n-ats-career-jobs-scraper-09-inbound-qualifier.json) (`8` nodes)
10. [Cross-Actor Compound B2B Enrichment](./n8n-templates/n8n-ats-career-jobs-scraper-10-cross-actor.json) (`10` nodes)

</details>

### 2. [B2B Domain, Email Health & Tech Stack API](https://apify.com/red_homeland/b2b-domain-email-tech-api) — `POST /enrich` · `$0.006/domain`
- **Replaces:** BuiltWith / Apollo (`$149–$295/mo`)
<details>
<summary>All 10 Production n8n v2 Workflows (9–11 nodes, Bearer Auth)</summary>

1. [Inbound Lead Scoring & Router](./n8n-templates/n8n-b2b-lead-enrichment.json) (`9` nodes)
2. [Sheets Batch Email Hygiene](./n8n-templates/n8n-b2b-sheets-batch-email-hygiene.json) (`9` nodes)
3. [Tech Stack Qualifier & Gmail](./n8n-templates/n8n-b2b-tech-stack-competitor-qualifier.json) (`8` nodes)
4. [3-Way P0/P1/P2 Switch Escalation Router](./n8n-templates/n8n-b2b-domain-email-tech-api-04-switch-triage.json) (`9` nodes)
5. [Weekly Executive KPI Digest & Snapshot](./n8n-templates/n8n-b2b-domain-email-tech-api-05-weekly-digest.json) (`8` nodes)
6. [Bulk Deduplication & Hygiene Sync](./n8n-templates/n8n-b2b-domain-email-tech-api-06-bulk-dedupe.json) (`9` nodes)
7. [LLM-Ready Markdown Brief & Archive](./n8n-templates/n8n-b2b-domain-email-tech-api-07-markdown-brief.json) (`8` nodes)
8. [CRM Pipeline Sync & Multi-Channel Alert](./n8n-templates/n8n-b2b-domain-email-tech-api-08-crm-sync.json) (`9` nodes)
9. [Inbound Application Tier A/B/C Qualifier](./n8n-templates/n8n-b2b-domain-email-tech-api-09-inbound-qualifier.json) (`8` nodes)
10. [Cross-Actor Compound B2B Enrichment](./n8n-templates/n8n-b2b-domain-email-tech-api-10-cross-actor.json) (`10` nodes)

</details>

### 3. [Shopify Store Intelligence & Tech Stack API](https://apify.com/red_homeland/shopify-store-intelligence) — `POST /enrich` · `$0.007/store`
- **Replaces:** StoreLeads (`$75–$250/mo`)
<details>
<summary>All 10 Production n8n v2 Workflows (10–11 nodes, Bearer Auth)</summary>

1. [Shopify Agency Pain-Signal Audit](./n8n-templates/n8n-shopify-agency-audit.json) (`10` nodes)
2. [Missing Klaviyo/Recharge Drafter](./n8n-templates/n8n-shopify-missing-klaviyo-recharge-outreach.json) (`8` nodes)
3. [Weekly Catalog & Pixel Monitor](./n8n-templates/n8n-shopify-competitor-catalog-monitor.json) (`8` nodes)
4. [3-Way P0/P1/P2 Switch Escalation Router](./n8n-templates/n8n-shopify-store-intelligence-04-switch-triage.json) (`9` nodes)
5. [Weekly Executive KPI Digest & Snapshot](./n8n-templates/n8n-shopify-store-intelligence-05-weekly-digest.json) (`8` nodes)
6. [Bulk Deduplication & Hygiene Sync](./n8n-templates/n8n-shopify-store-intelligence-06-bulk-dedupe.json) (`9` nodes)
7. [LLM-Ready Markdown Brief & Archive](./n8n-templates/n8n-shopify-store-intelligence-07-markdown-brief.json) (`8` nodes)
8. [CRM Pipeline Sync & Multi-Channel Alert](./n8n-templates/n8n-shopify-store-intelligence-08-crm-sync.json) (`9` nodes)
9. [Inbound Application Tier A/B/C Qualifier](./n8n-templates/n8n-shopify-store-intelligence-09-inbound-qualifier.json) (`8` nodes)
10. [Cross-Actor Compound B2B Enrichment](./n8n-templates/n8n-shopify-store-intelligence-10-cross-actor.json) (`10` nodes)

</details>

### 4. [App Store, Google Play & Chrome Store Intel API](https://apify.com/red_homeland/app-store-review-intelligence) — `POST /analyze` · `$0.008/app + $0.0008/review`
- **Replaces:** SensorTower / Appfigures (`$99–$399/mo`)
<details>
<summary>All 10 Production n8n v2 Workflows (10–11 nodes, Bearer Auth)</summary>

1. [3-Store 1-Star Pain Alerts](./n8n-templates/n8n-competitor-review-pain-alerts.json) (`10` nodes)
2. [Own-App Bug & Paywall Triage](./n8n-templates/n8n-app-review-bug-triage-router.json) (`9` nodes)
3. [ASO Niche Opportunity Scanner](./n8n-templates/n8n-aso-niche-opportunity-scanner.json) (`8` nodes)
4. [3-Way P0/P1/P2 Switch Escalation Router](./n8n-templates/n8n-app-store-review-intelligence-04-switch-triage.json) (`9` nodes)
5. [Weekly Executive KPI Digest & Snapshot](./n8n-templates/n8n-app-store-review-intelligence-05-weekly-digest.json) (`8` nodes)
6. [Bulk Deduplication & Hygiene Sync](./n8n-templates/n8n-app-store-review-intelligence-06-bulk-dedupe.json) (`9` nodes)
7. [LLM-Ready Markdown Brief & Archive](./n8n-templates/n8n-app-store-review-intelligence-07-markdown-brief.json) (`8` nodes)
8. [CRM Pipeline Sync & Multi-Channel Alert](./n8n-templates/n8n-app-store-review-intelligence-08-crm-sync.json) (`9` nodes)
9. [Inbound Application Tier A/B/C Qualifier](./n8n-templates/n8n-app-store-review-intelligence-09-inbound-qualifier.json) (`8` nodes)
10. [Cross-Actor Compound B2B Enrichment](./n8n-templates/n8n-app-store-review-intelligence-10-cross-actor.json) (`10` nodes)

</details>

### 5. [Link-in-Bio & Creator Contact Enricher API](https://apify.com/red_homeland/link-in-bio-creator-enricher) — `POST /enrich` · `$0.006/profile`
- **Replaces:** Modash / HypeAuditor (`$199–$399/mo`)
<details>
<summary>All 10 Production n8n v2 Workflows (10–11 nodes, Bearer Auth)</summary>

1. [Bio Enrichment & Sponsor Gmail](./n8n-templates/n8n-creator-bio-enrichment.json) (`10` nodes)
2. [Weekly Brand-Deal Tracker](./n8n-templates/n8n-creator-sponsor-brand-tracker.json) (`9` nodes)
3. [Creator Tier A/B/C Qualifier](./n8n-templates/n8n-creator-inbound-webhook-qualifier.json) (`8` nodes)
4. [3-Way P0/P1/P2 Switch Escalation Router](./n8n-templates/n8n-link-in-bio-creator-enricher-04-switch-triage.json) (`9` nodes)
5. [Weekly Executive KPI Digest & Snapshot](./n8n-templates/n8n-link-in-bio-creator-enricher-05-weekly-digest.json) (`8` nodes)
6. [Bulk Deduplication & Hygiene Sync](./n8n-templates/n8n-link-in-bio-creator-enricher-06-bulk-dedupe.json) (`9` nodes)
7. [LLM-Ready Markdown Brief & Archive](./n8n-templates/n8n-link-in-bio-creator-enricher-07-markdown-brief.json) (`8` nodes)
8. [CRM Pipeline Sync & Multi-Channel Alert](./n8n-templates/n8n-link-in-bio-creator-enricher-08-crm-sync.json) (`9` nodes)
9. [Inbound Application Tier A/B/C Qualifier](./n8n-templates/n8n-link-in-bio-creator-enricher-09-inbound-qualifier.json) (`8` nodes)
10. [Cross-Actor Compound B2B Enrichment](./n8n-templates/n8n-link-in-bio-creator-enricher-10-cross-actor.json) (`10` nodes)

</details>

---

## Upcoming / Rolling Out (29 Additional Actors)

> Coming soon — these 29 Actors and Native MCP servers are built and staged, and will unlock on Apify Store as monthly publication slots open.

| Actor | Planned Pure PPE Price | Replaces SaaS | Status |
| :--- | :--- | :--- | :--- |
| Company Research & Sales Brief AI Agent (MCP) | `$0.015` / company | Clay / Crunchbase (`$149–$499/mo`) | Coming soon |
| SEO, GEO/AEO & llms.txt AI-Search Audit API | `$0.009` / site | Ahrefs / Semrush (`$129–$249/mo`) | Coming soon |
| Google News & B2B Buying Signals API | `$0.0015` / article | Meltwater / Brand24 (`$119–$499/mo`) | Coming soon |
| Domain Availability, RDAP WHOIS & SSL Expiry API | `$0.003` / domain | WhoisXML / DomainTools (`$99–$299/mo`) | Coming soon |
| Shopify App Store Intelligence & Reviews API | `$0.009` / app, `$0.0008` / review | StoreLeads / App Trackers (`$99–$250/mo`) | Coming soon |
| Telegram Public Channel & Post Intel API | `$0.006` / channel, `$0.0006` / post | TGStat Pro / Brand24 (`$99–$249/mo`) | Coming soon |
| Substack & Apple Podcasts Intel API | `$0.007` / feed, `$0.0007` / item | Podchaser Pro / SparkToro (`$99–$299/mo`) | Coming soon |
| URL & PDF to Clean LLM-Markdown Extractor API | `$0.004` / doc | Firecrawl / Jina Pro (`$49–$199/mo`) | Coming soon |
| Website Screenshot, PDF & Brand Kit Extractor | `$0.007` / page, `$0.003` / PDF | ScreenshotOne / Urlbox (`$49–$199/mo`) | Coming soon |
| Audio & Video to Text Transcriber API (Whisper) | `$0.008` / file, `$0.003` / min | AssemblyAI / Deepgram (`$49–$249/mo`) | Coming soon |
| Academic Papers & Citations API (arXiv, CrossRef) | `$0.001` / paper | Scopus / Dimensions (`$199+/mo`) | Coming soon |
| Government Grants, Contracts & Tenders API MCP | `$0.003` / opp | GovWin / HigherGov (`$199–$499/mo`) | Coming soon |
| SEC EDGAR Public Company Filings & Signals API | `$0.006` / co, `$0.0008` / filing | SEC-API.io / BamSEC (`$99–$299/mo`) | Coming soon |
| Travel Destination, Weather & FX Intel (MCP) | `$0.005` / city | Paid Weather + FX APIs (`$99+/mo`) | Coming soon |
| Multi-Board Remote Jobs Aggregator API (6 Boards) | `$0.0015` / job | Job Data Feeds (`$99–$299/mo`) | Coming soon |
| Prediction Markets Odds & Arbitrage API | `$0.0015` / market | Alt-Data Odds Feeds (`$149–$399/mo`) | Coming soon |
| OSV.dev CVE, OpenAPI & GitHub Repo DevSecOps MCP | `$0.005` / pkg | Snyk / Dependabot Pro (`$99–$299/mo`) | Coming soon |
| npm, PyPI, Crates & Docker Hub Health MCP | `$0.003` / pkg | Socket.dev / Snyk (`$99+/mo`) | Coming soon |
| SaaS Pricing & Changelog Diff Monitor MCP | `$0.006` / page | Visualping / Klue (`$99–$399/mo`) | Coming soon |
| Y Combinator Startups, Founders & Jobs MCP | `$0.004` / startup | Harmonic / PitchBook (`$299+/mo`) | Coming soon |
| Hacker News Who-is-Hiring & Show HN MCP | `$0.002` / item | Manual HN Recruiting (`$99+/mo`) | Coming soon |
| EU Business Registry (SIRENE) & GLEIF LEI MCP | `$0.006` / company | D&B / Orbis (`$199–$499/mo`) | Coming soon |
| EU TED Public Procurement Tenders MCP | `$0.004` / tender | EU Procurement Portals (`$149–$399/mo`) | Coming soon |
| US Federal Register & Regulatory Alerts MCP | `$0.003` / doc | LexisNexis / RegTech (`$199+/mo`) | Coming soon |
| Office Docs (DOCX/XLSX/PPTX/PDF) to Markdown MCP | `$0.006` / doc | Unstructured / LlamaParse (`$49–$199/mo`) | Coming soon |
| LLM Pricing, Context & Token Cost Comparison MCP | `$0.002` / model | Manual LLM Rate Tracking | Coming soon |
| App Store Top Charts, ASO & Removed-App MCP | `$0.003` / app | AppTweak / SensorTower (`$99–$299/mo`) | Coming soon |
| US Census Geocoder, FIPS & Census Tract MCP | `$0.004` / addr | Smarty / Google Maps Geo (`$99+/mo`) | Coming soon |
| ESPN Live Sports Scores, Odds & News MCP | `$0.002` / event | Sportradar / Odds API (`$99–$299/mo`) | Coming soon |

---

## License
All n8n workflow templates and MCP configuration examples in this repository are released under the **MIT License**.
