# SignalForge — Open Benchmarks, MCP Configs & Workflow Templates

Deterministic, pure-HTTP data pipelines and Streamable HTTP **Model Context Protocol (MCP)** servers hosted on Apify (`<2 KB` token-efficient JSON, `<15s` latency, `$0` charge on timeouts/WAF blocks).

---

## Featured Open Dataset: Top 50 B2B SaaS AI Search Readiness (GEO) Benchmark (Dec 2026)

We ran a deterministic HTTP audit across 50 major B2B SaaS, DevTools, and AI homepages on **2026-12-03** (`~11 seconds` wall time, 47 publicly reachable, 3 WAF-challenged at `$0` charge).

- **Full CSV dataset**: [`benchmarks/top50-saas-geo-2026-12.csv`](./benchmarks/top50-saas-geo-2026-12.csv)
- **Complete 50-domain report**: [`benchmarks/top50-saas-geo-2026-12.md`](./benchmarks/top50-saas-geo-2026-12.md)

### Key Findings (47 Reachable Sites)
- **Top 3 (96/100, Grade A)**: `cal.com`, `cloudflare.com`, `zapier.com`.
- **Bottom 3 (55–57/100, Grade C)**: `openai.com` (55), `anthropic.com` (55), `huggingface.co` (57) — none of the three publishes `/llms.txt` or homepage JSON-LD.
- **`llms.txt` adoption**: **80.9% (38/47)** publish `/llms.txt` and **23.4% (11/47)** publish `/llms-full.txt`; however `salesforce.com` (1,982 links) and `twilio.com` (2,087 links) fail `llmstxt.org` Markdown heading validation.
- **AI crawler blocks**: **0/47** block AI search bots (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`); only **1/47 (`figma.com`)** blocks AI training bots (`GPTBot`, `ClaudeBot`, `Google-Extended`, `CCBot`) while keeping search open.
- **Structured data & MCP discovery**: **23.4% (11/47)** ship zero homepage JSON-LD (`github.com`, `shopify.com`, `linear.app`, `slack.com`, `deel.com`, etc.), and only **12.8% (6/47)** expose `/.well-known/mcp.json`.

| Rank | Domain | Score | Grade | `llms.txt` | Valid MD | `llms-full` | `mcp.json` | JSON-LD Types |
|---:|---|---:|:---:|:---:|:---:|:---:|:---:|---:|
| 1 | `cal.com` | **96** | A | Yes (53 links) | Yes | Yes | No | 3 |
| 2 | `cloudflare.com` | **96** | A | Yes (90 links) | Yes | Yes | Yes | 3 |
| 3 | `zapier.com` | **96** | A | Yes (96 links) | Yes | Yes | No | 5 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 44 | `anthropic.com` | **55** | C | No | No | No | No | 0 |
| 45 | `figma.com` | **55** | C | No | No | No | No | 1 |
| 46 | `miro.com` | **55** | C | No | No | No | No | 0 |
| 47 | `openai.com` | **55** | C | No | No | No | No | 0 |

---

## Hosted Remote MCP Servers (Streamable HTTP)

All three servers run on Apify Standby (`Streamable HTTP`) and Batch mode. Pass your free or paid Apify API token via `Authorization: Bearer <APIFY_API_TOKEN>`.

| Server | MCP Tool Name | Streamable HTTP Endpoint | Transparent Pricing | Store Page |
|---|---|---|---|---|
| **AI Search GEO Auditor MCP** | `audit_ai_search_readiness` | `https://signalforge-mcp--ai-search-geo-auditor-mcp.apify.actor/mcp` | `$8 / 1,000` (`$0` on retryable errors) | [Apify Store](https://apify.com/signalforge_mcp/ai-search-geo-auditor-mcp) |
| **B2B Domain Verifier MCP** | `verify_b2b_domain` | `https://signalforge-mcp--b2b-domain-verifier-mcp.apify.actor/mcp` | `$3 / 1,000` (`$0` on retryable errors) | [Apify Store](https://apify.com/signalforge_mcp/b2b-domain-verifier-mcp) |
| **Shopify Store Intel MCP** | `analyze_shopify_store` | `https://signalforge-mcp--shopify-store-intel.apify.actor/mcp` | `$4 / 1,000` (`$0` on non-Shopify/locked) | [Apify Store](https://apify.com/signalforge_mcp/shopify-store-intel) |

---

## Quick Start

### Cursor (`.cursor/mcp.json`)
See [`configs/cursor-mcp.json`](./configs/cursor-mcp.json):

```json
{
  "mcpServers": {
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
    }
  }
}
```

### Claude Code CLI
See [`configs/claude-code-cli.sh`](./configs/claude-code-cli.sh):

```bash
claude mcp add --transport http signalforge-geo-auditor \
  https://signalforge-mcp--ai-search-geo-auditor-mcp.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_API_TOKEN"
```

### n8n Workflow Template
Import [`workflows/n8n-geo-audit-outbound.json`](./workflows/n8n-geo-audit-outbound.json) to batch-audit prospect domains via Apify's synchronous dataset endpoint and branch on actionable GEO gaps (`llms_txt_missing`, `missing_json_ld`, `ai_bot_blocked`, or `score < 75`).

---

## Official MCP Registry Manifests

Schema-validated (`2025-12-11`) `server.json` files live under [`registry/`](./registry/):
- [`registry/ai-search-geo-auditor-mcp/server.json`](./registry/ai-search-geo-auditor-mcp/server.json)
- [`registry/b2b-domain-verifier-mcp/server.json`](./registry/b2b-domain-verifier-mcp/server.json)
- [`registry/shopify-store-intel/server.json`](./registry/shopify-store-intel/server.json)

## License

The benchmark datasets, MCP configuration snippets, and n8n templates in this repository are released under the [MIT License](./LICENSE). Hosted Actor implementations run on Apify.
