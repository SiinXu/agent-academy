# CalmSEO MCP Server: keyword volume, live Google rankings, and Search Console

CalmSEO is a hosted SEO MCP server for Claude Code, Claude, ChatGPT, Codex, Cursor, and other MCP clients. Your AI assistant can check keyword search volume, look up live Google rankings, research competitors and backlinks, audit pages, and read your Google Search Console data.

- No API keys and no Google Cloud project. You sign in with OAuth.
- Google Search Console and Bing Webmaster tools are free.
- Research tools use credits. New accounts get 30 free credits, and a one-time pack of 400 credits costs $10, with no subscription.

Server URL: `https://mcp.calmseo.com/mcp` (remote, Streamable HTTP, OAuth)

Website: [calmseo.com](https://calmseo.com)

## Add CalmSEO to Claude Code

```sh
claude mcp add --transport http calmseo https://mcp.calmseo.com/mcp
```

Then run `/mcp` in Claude Code, choose `calmseo`, and sign in. Add `--scope user` to use it in every project.

## Add CalmSEO to other clients

**Codex**

```sh
codex mcp add calmseo --url https://mcp.calmseo.com/mcp
```

**Cursor and other clients that read `mcpServers`**

```json
{
  "mcpServers": {
    "calmseo": {
      "url": "https://mcp.calmseo.com/mcp"
    }
  }
}
```

**Claude and ChatGPT**

Add a custom connector with the server URL above. The [setup guides](https://calmseo.com/docs) cover each client.

## Tools and prices

### Keyword research and live Google rankings

| Tool | What it returns | Credits |
| --- | --- | --- |
| `get_keyword_search_volume` | Google Ads search volume, CPC, and competition for up to 1,000 keywords per call | 15 |
| `search_serp` | Live Google or Bing results for up to 10 keywords per call, by country or city, on desktop or mobile | 1 for up to 4 top 10 checks, 3 for 10 |
| `find_keyword_ideas` | Related keywords for your seed terms | 5 for up to 50 ideas |
| `get_ranked_keywords` | Keywords a domain or page ranks for in Google | 4 for up to 100 keywords |

### Audits, backlinks, and AI answers

| Tool | What it returns | Credits |
| --- | --- | --- |
| `audit_page` | On-page checks for up to 20 URLs per call | 1 for a basic audit of up to 20 URLs |
| `get_backlink_summary` | Referring domains, nofollow counts, spam score, and top linking countries | 4 |
| `get_backlinks` | Links to a domain or page, with anchor text and dofollow status | 4 for up to 100 rows |
| `find_backlink_gaps` | Sites that link to your competitors but not to you | 4 for up to 100 rows |
| `search_ai_answers` | The answer and sources ChatGPT or Gemini gives for one prompt | 1 |
| `search_ai_mentions` | Indexed ChatGPT answers and Google AI Overviews that mention a brand or domain | 20 for up to 50 answers |

Larger row limits and browser rendering cost more. Failed lookups are not charged, and repeating the same lookup is free for a while (12 hours for live Google results, 7 days for keyword volume).

### Google Search Console and Bing (free)

| Tool | What it returns |
| --- | --- |
| `list_gsc_sites` | Search Console properties you can use |
| `query_gsc_search_analytics` | Clicks, impressions, CTR, and position by query, page, country, device, or date |
| `get_gsc_top_queries`, `get_gsc_top_pages`, `get_gsc_page_queries` | Top queries, top pages, and the queries behind one page |
| `compare_gsc_sites` | Search Console totals across your properties |
| `inspect_gsc_urls` | Whether Google has indexed up to 25 URLs per call |
| `list_gsc_sitemaps` | Submitted sitemaps |
| `get_bing_top_queries`, `get_bing_top_pages`, `inspect_bing_urls`, and more | Bing Webmaster Tools traffic, queries, pages, and crawl data |

Connect your Google account at [calmseo.com](https://calmseo.com). You do not need your own Google Cloud project. See [Google Search Console MCP](https://calmseo.com/google-search-console-mcp).

## Pricing

| Option | Price | Credits |
| --- | --- | --- |
| Free | $0 | 30 once, plus free Search Console and Bing tools |
| One-time pack | $10, $20, or $35 | 400, 900, or 1,700, and they never expire |
| Lite | $10/month | 500 a month |
| Pro | $39/month | 2,500 a month |
| Agency | $79/month | 6,000 a month |

Prices checked in December 2026. See [current pricing](https://calmseo.com/#pricing).

## Example prompts

```text
Get US search volume for these 200 keywords and sort them by volume.
```

```text
Where does example.com rank on Google for these 10 keywords? Check the top 10 live results.
```

```text
Which of my pages have high impressions and a low click-through rate? Suggest better titles.
```

```text
Find sites that link to competitor-one.com and competitor-two.com but not to example.com.
```

More in [example prompts](docs/example-prompts.md).

## What CalmSEO does not do

- It does not track rankings on a schedule. `search_serp` checks live results when you ask.
- It does not have its own backlink or keyword index. Research data comes from providers such as DataForSEO.
- You cannot self-host it. The production server runs at `mcp.calmseo.com`, and this repository has public tool docs and a mock server.

## Guides

- [Keyword research with MCP](https://calmseo.com/keyword-research-mcp)
- [Backlink MCP](https://calmseo.com/backlink-mcp)
- [Connect Google Search Console to Claude Code](https://calmseo.com/connect-google-search-console-to-claude-code)
- [DataForSEO alternatives compared](https://calmseo.com/dataforseo-mcp-alternative)
- [SEO skills for Claude Code, Cursor, and Codex](https://github.com/calm-seo/seo-skills)

## This repository

A small mock server for testing MCP clients against CalmSEO tool schemas. It returns sample data and never calls external providers. See [Contributing](CONTRIBUTING.md) to run it, the [tool reference](docs/tool-reference.md) for inputs, and [Privacy and security](docs/privacy-security.md).
