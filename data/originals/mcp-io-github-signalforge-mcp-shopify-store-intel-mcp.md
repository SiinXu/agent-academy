# SignalForge — Open Benchmarks, MCP Configs & Workflow Templates

Deterministic, pure-HTTP data pipelines and Streamable HTTP **Model Context Protocol (MCP)** servers hosted on Apify (`<15s` latency, zero headless browser or proxy overhead, `$0` charge on timeouts/WAF blocks/404s).

---

## Hosted Remote MCP Servers (Streamable HTTP)

All six servers run on Apify Standby (`Streamable HTTP`) and Batch mode. Pass your free or paid Apify API token via `Authorization: Bearer <APIFY_API_TOKEN>`.

| Server | MCP Tool Name | Streamable HTTP Endpoint | Transparent Pricing | Store Page |
|---|---|---|---|---|
| **PDF to Markdown & Text Extractor MCP** | `extract_pdf_markdown` | `https://signalforge-mcp--pdf-to-markdown-mcp.apify.actor/mcp` | `$2.50 / 1,000 PDFs` (`$0` on errors/scanned/encrypted) | [Apify Store](https://apify.com/signalforge_mcp/pdf-to-markdown-mcp) |
| **Greenhouse, Lever & Ashby Jobs Scraper MCP (v0.2)** | `search_ats_jobs` | `https://signalforge-mcp--ats-jobs-scraper-mcp.apify.actor/mcp` | `$2 / 1,000 jobs` (96-board presets, `$0` on errors) | [Apify Store](https://apify.com/signalforge_mcp/ats-jobs-scraper-mcp) |
| **SEO & AI Search Audit (GEO) MCP** | `audit_ai_search_readiness` | `https://signalforge-mcp--ai-search-geo-auditor-mcp.apify.actor/mcp` | `$8 / 1,000` (`$0` on retryable errors) | [Apify Store](https://apify.com/signalforge_mcp/ai-search-geo-auditor-mcp) |
| **Website Contact & Email Extractor MCP** | `verify_b2b_domain` | `https://signalforge-mcp--b2b-domain-verifier-mcp.apify.actor/mcp` | `$3 / 1,000` (`$0` on retryable errors) | [Apify Store](https://apify.com/signalforge_mcp/b2b-domain-verifier-mcp) |
| **Shopify Store Scraper & Analyzer MCP** | `analyze_shopify_store` | `https://signalforge-mcp--shopify-store-intel.apify.actor/mcp` | `$4 / 1,000` (`$0` on non-Shopify/locked) | [Apify Store](https://apify.com/signalforge_mcp/shopify-store-intel) |
| **B2B Trust Center Audit MCP** | `audit_b2b_trust_center` | `https://signalforge-mcp--b2b-trust-center-mcp.apify.actor/mcp` | `$8 / 1,000` (`$0` on retryable errors) | [Apify Store](https://apify.com/signalforge_mcp/b2b-trust-center-mcp) |

---

## Open Datasets (December 2026)

### 1. Top 24 AI & Tech Live Compensation, Remote Rate & Hiring Snapshot (7,381 Jobs)
Untruncated single-day live snapshot (`2026-12-08`) across 24 major AI labs, fintechs, and devtools boards (`47.1s` pure HTTP, `4,063` complete USD annual base ranges + `2` single-bound = `4,065` total USD annual disclosures):
- **CSV Dataset**: [`benchmarks/top24-ai-tech-jobs-2026-12.csv`](./benchmarks/top24-ai-tech-jobs-2026-12.csv)
- **Full 24-Company Report**: [`benchmarks/top24-ai-tech-jobs-benchmark-2026-12.md`](./benchmarks/top24-ai-tech-jobs-benchmark-2026-12.md)
- **Highlights**: **Anthropic** (`$401k` eng base median, `0.3%` entry-level) and **OpenAI** (`$356k`, `1.0%` entry-level) lead disclosed US base pay; only 3 of 24 boards explicitly tag >30% of postings strictly remote (**Linear** `93.5%`, **Coinbase** `83.4%`, **Cohere** `65.8%`; Greenhouse `unspecified_workplace_pct` separated in CSV).

### 2. 20 Iconic AI Papers & Public Specs — Pure-HTTP PDF to Markdown & RAG Benchmark (874 Pages)
Single-run pure-HTTP extraction across 16 landmark arXiv `/abs/` papers (auto-followed to PDF) + 4 direct NIST/IETF specs (`30.87s` wall time, `20/20 ok`, `0` truncated):
- **CSV Dataset**: [`benchmarks/top20-ai-papers-specs-pdf-benchmark-2026-12.csv`](./benchmarks/top20-ai-papers-specs-pdf-benchmark-2026-12.csv)
- **Full 20-Document Report**: [`benchmarks/top20-ai-papers-specs-pdf-benchmark-2026-12.md`](./benchmarks/top20-ai-papers-specs-pdf-benchmark-2026-12.md)
- **Highlights**: `49.27 MiB` raw PDFs compressed to `2.42 MiB` clean Markdown (`20.4x` aggregate, up to `176.8x` on DDPM); `391,960` words and `3,122` page-cited RAG chunks (`1000/150`), including 194-page IETF RFC 9110 (`581` chunks) and 86-page DeepSeek-R1 (`3.16s`).

### 3. Top 50 B2B SaaS AI Search Readiness (GEO) Benchmark
Deterministic HTTP audit across 50 major B2B SaaS, DevTools, and AI homepages (`~11s` wall time, 47 reachable + 3 WAF 403):
- **CSV Dataset**: [`benchmarks/top50-saas-geo-2026-12.csv`](./benchmarks/top50-saas-geo-2026-12.csv)
- **Full 50-Domain Report**: [`benchmarks/top50-saas-geo-2026-12.md`](./benchmarks/top50-saas-geo-2026-12.md)
- **Highlights**: `cal.com` / `cloudflare.com` / `zapier.com` tied at `96/100`; `openai.com` & `anthropic.com` tied last at `55/100`; `80.9%` publish `/llms.txt`; only `12.8%` expose `/.well-known/mcp.json`.

### 4. Top 50 Enterprise SaaS Trust Center Transparency Benchmark (SOC 2, ISO 27001, ISO 42001 & `security.txt`)
Pure-HTTP public-disclosure audit (`2026-12-10`, Build `0.1.2`, `64.8s` wall time, zero browsers/logins/NDA forms) across the exact same 50 B2B SaaS, AI, DevTools, Fintech, and GTM websites (`45` audited `ok` + `5` `error_retryable` at `$0`):
- **CSV Dataset**: [`benchmarks/top50-saas-trust-center-benchmark-2026-12.csv`](./benchmarks/top50-saas-trust-center-benchmark-2026-12.csv)
- **Full 50-Domain Report**: [`benchmarks/top50-saas-trust-center-benchmark-2026-12.md`](./benchmarks/top50-saas-trust-center-benchmark-2026-12.md)
- **Highlights**: `cal.com` (`93/A`) tops both Top 50 benchmarks; `75.6%` expose a pure-HTTP Trust Center (`51.1%` custom, `13.3%` Vanta, `11.1%` Conveyor); `77.8%` disclose SOC 2 (`57.8%` Type II), `60.0%` ISO 27001, `24.4%` ISO 42001; `6` major vendors (`hubspot.com`, `slack.com`, `supabase.com`, `shopify.com`, `openai.com`, `cloudflare.com`) omit RFC 9116 mandatory `Expires:` in `security.txt`.

---

## Quick Start

### Cursor (`.cursor/mcp.json`)
See [`mcp-clients/cursor-mcp.json`](./mcp-clients/cursor-mcp.json) (also [`mcp-clients/claude-code-mcp.json`](./mcp-clients/claude-code-mcp.json), [`mcp-clients/windsurf-mcp.json`](./mcp-clients/windsurf-mcp.json), and legacy [`configs/cursor-mcp.json`](./configs/cursor-mcp.json)):

```json
{
  "mcpServers": {
    "signalforge-pdf-markdown": {
      "url": "https://signalforge-mcp--pdf-to-markdown-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_API_TOKEN}"
      }
    },
    "signalforge-ats-jobs": {
      "url": "https://signalforge-mcp--ats-jobs-scraper-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_API_TOKEN}"
      }
    },
    "signalforge-geo-auditor": {
      "url": "https://signalforge-mcp--ai-search-geo-auditor-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_API_TOKEN}"
      }
    },
    "signalforge-b2b-verifier": {
      "url": "https://signalforge-mcp--b2b-domain-verifier-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_API_TOKEN}"
      }
    },
    "signalforge-shopify-intel": {
      "url": "https://signalforge-mcp--shopify-store-intel.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_API_TOKEN}"
      }
    },
    "signalforge-trust-center": {
      "url": "https://signalforge-mcp--b2b-trust-center-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_API_TOKEN}"
      }
    }
  }
}
```

### Claude Code CLI
See [`configs/claude-code-cli.sh`](./configs/claude-code-cli.sh):

```bash
claude mcp add --transport http signalforge-pdf-markdown \
  https://signalforge-mcp--pdf-to-markdown-mcp.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_API_TOKEN"
```

### n8n Workflow Templates
- [`workflows/n8n-b2b-account-research-ai-agent.json`](./workflows/n8n-b2b-account-research-ai-agent.json) — Autonomous Multi-MCP B2B account research AI Agent (n8n 3.0 compatible: AI Agent v3.1 + 3 live Streamable HTTP MCP tools with Google Sheets ledger, Slack alerts & Gmail drafts)
- [`workflows/n8n-ai-labs-salary-monitor.json`](./workflows/n8n-ai-labs-salary-monitor.json) — Daily high-salary AI lab roles monitor across Greenhouse, Lever & Ashby boards
- [`workflows/n8n-b2b-contact-tech-enricher.json`](./workflows/n8n-b2b-contact-tech-enricher.json) — Batch B2B domain email, tech stack & DACH Impressum enrichment
- [`workflows/n8n-geo-competitor-monitor.json`](./workflows/n8n-geo-competitor-monitor.json) — Scheduled AI search readiness (GEO) competitor monitor
- [`workflows/n8n-pdf-to-rag-pipeline.json`](./workflows/n8n-pdf-to-rag-pipeline.json) — Pure-HTTP PDF to Markdown & RAG chunking pipeline
- [`workflows/n8n-shopify-competitor-store-monitor.json`](./workflows/n8n-shopify-competitor-store-monitor.json) — Scheduled Shopify competitor catalog, pricing & app monitor
- [`workflows/n8n-trust-center-vendor-monitor.json`](./workflows/n8n-trust-center-vendor-monitor.json) — Scheduled vendor Trust Center, SOC 2 / ISO 27001 & security.txt monitor

---

## Official MCP Registry Manifests

Schema-validated (`2025-12-11`) `server.json` files live under [`registry/`](./registry/):
- [`registry/pdf-to-markdown-mcp/server.json`](./registry/pdf-to-markdown-mcp/server.json)
- [`registry/ats-jobs-scraper-mcp/server.json`](./registry/ats-jobs-scraper-mcp/server.json)
- [`registry/ai-search-geo-auditor-mcp/server.json`](./registry/ai-search-geo-auditor-mcp/server.json)
- [`registry/b2b-domain-verifier-mcp/server.json`](./registry/b2b-domain-verifier-mcp/server.json)
- [`registry/shopify-store-intel/server.json`](./registry/shopify-store-intel/server.json)
- [`registry/b2b-trust-center-mcp/server.json`](./registry/b2b-trust-center-mcp/server.json)

## License

The benchmark datasets, MCP configuration snippets, and n8n templates in this repository are released under the [MIT License](./LICENSE). Hosted Actor implementations run on Apify.
