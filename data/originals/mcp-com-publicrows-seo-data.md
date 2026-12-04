# PublicRows MCP: SEO data and web tools for AI agents

Give Claude, Cursor or any MCP client real SEO and web data: Google search volume, keyword ideas, SERP positions, backlinks, competitor keywords, website traffic, AI Overview citations, live web search, contact details, WHOIS/DNS and PDF-to-data. No subscriptions: every tool is pay-per-row, billed through your own [Apify](https://apify.com) account, and the data comes from licensed sources (no scraping, no CAPTCHAs).

Two ready-made servers, both hosted (nothing to install):

| Server | URL |
| --- | --- |
| **SEO data** | `https://mcp.apify.com/?tools=publicrows/keyword-search-volume,publicrows/keyword-expansion,publicrows/serp-rank-checker,publicrows/ai-overview-checker,publicrows/backlinks-summary,publicrows/domain-ranked-keywords,publicrows/website-traffic-estimates,publicrows/amazon-keyword-research` |
| **Web tools for agents** | `https://mcp.apify.com/?tools=publicrows/web-search-api,publicrows/document-to-data,publicrows/website-contact-details,publicrows/domain-dns-whois,publicrows/google-maps-business-leads` |

They run on Apify's hosted MCP server, limited to these tools so your agent's context stays small.

## Connect

You need an Apify account (the free plan includes $5 of monthly credit) and its API token from [Console → Settings → API & Integrations](https://console.apify.com/settings/integrations). Clients that support MCP OAuth (Claude.ai connectors, for example) can sign in to Apify instead of using a token.

**Claude Code (plugin, one command)**

```bash
export APIFY_TOKEN=your_apify_token
claude plugin marketplace add publicrows/mcp
claude plugin install publicrows-seo@publicrows   # and/or publicrows-web@publicrows
```

**Claude Code (manual)**

```bash
claude mcp add --transport http publicrows-seo "https://mcp.apify.com/?tools=publicrows/keyword-search-volume,publicrows/keyword-expansion,publicrows/serp-rank-checker,publicrows/ai-overview-checker,publicrows/backlinks-summary,publicrows/domain-ranked-keywords,publicrows/website-traffic-estimates,publicrows/amazon-keyword-research" --header "Authorization: Bearer $APIFY_TOKEN"
```

**Cursor / Claude Desktop / any JSON config**

```json
{
  "mcpServers": {
    "publicrows-seo": {
      "url": "https://mcp.apify.com/?tools=publicrows/keyword-search-volume,publicrows/keyword-expansion,publicrows/serp-rank-checker,publicrows/ai-overview-checker,publicrows/backlinks-summary,publicrows/domain-ranked-keywords,publicrows/website-traffic-estimates,publicrows/amazon-keyword-research",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "publicrows-web": {
      "url": "https://mcp.apify.com/?tools=publicrows/web-search-api,publicrows/document-to-data,publicrows/website-contact-details,publicrows/domain-dns-whois,publicrows/google-maps-business-leads",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

Pick only the tools you want by editing the `tools=` list.

## Tools and prices

Prices are per row returned. The first 3 rows of every run are free, and a run that returns nothing costs nothing. Current prices are always on each tool's page.

| Tool | What it returns | Price |
| --- | --- | --- |
| [keyword-search-volume](https://apify.com/publicrows/keyword-search-volume) | Google Ads search volume, CPC, competition and 12-month trend for up to 1,000 keywords per request; `mode: keyword_ideas` turns seeds into new keywords with difficulty and intent | $3 per 1,000 keywords + $0.15 per 1,000-keyword lookup ($6 per 1,000 from 29 Dec 2026) |
| [keyword-expansion](https://apify.com/publicrows/keyword-expansion) | Google Autocomplete and People Also Ask questions from seed keywords | $1.50 per 1,000 + $0.005 per lookup |
| [serp-rank-checker](https://apify.com/publicrows/serp-rank-checker) | Google position, URL and SERP features for your domain per keyword | $8 per 1,000 keyword checks |
| [ai-overview-checker](https://apify.com/publicrows/ai-overview-checker) | Whether a Google AI Overview appears and which sites it cites | $8 per 1,000 keywords |
| [backlinks-summary](https://apify.com/publicrows/backlinks-summary) | Domain rank, backlinks, referring domains and spam score per domain | $8 per 1,000 domains + $0.25 per lookup |
| [domain-ranked-keywords](https://apify.com/publicrows/domain-ranked-keywords) | The keywords a competitor ranks for, with position, volume and URL | $3 per 1,000 + $0.10 per lookup |
| [website-traffic-estimates](https://apify.com/publicrows/website-traffic-estimates) | Estimated organic traffic and keyword counts for up to 1,000 domains a run | $5 per 1,000 + $0.15 per batch |
| [amazon-keyword-research](https://apify.com/publicrows/amazon-keyword-research) | Amazon search volume in bulk and related Amazon searches, 10 marketplaces | $4 per 1,000 + $0.05 per lookup |
| [web-search-api](https://apify.com/publicrows/web-search-api) | Ranked web results (title, URL, snippet) as JSON, checked against your query | $0.004 per 10-result search |
| [document-to-data](https://apify.com/publicrows/document-to-data) | Text, Markdown tables and the fields you name from PDFs, scans and photos | $4 per 1,000 pages |
| [website-contact-details](https://apify.com/publicrows/website-contact-details) | Company e-mails (role mailboxes), phones and social profiles from websites | $2 per 1,000 sites |
| [domain-dns-whois](https://apify.com/publicrows/domain-dns-whois) | Registrar, creation and expiry dates, MX, SPF and DMARC per domain | $2 per 1,000 domains |
| [google-maps-business-leads](https://apify.com/publicrows/google-maps-business-leads) | Businesses from Google Maps with phone, website, rating and address | $2 per 1,000 businesses |

## Example prompts

- "Get US search volume and CPC for these 200 keywords and sort by volume."
- "Give me 300 keyword ideas around 'standing desk' with difficulty under 30."
- "Where does example.com rank on Google for these 50 keywords, and which of them show an AI Overview?"
- "Compare backlinks and estimated traffic for these five competitors."
- "Search the web for 'pgvector vs qdrant benchmark' and summarise the top results with links."
- "Pull the invoice number, date and total from these PDF URLs."

## About

Built and maintained by [PublicRows](https://publicrows.com). Guides with sample output: [publicrows.com/guides](https://publicrows.com/#guides). Issues and requests: open an issue here.
