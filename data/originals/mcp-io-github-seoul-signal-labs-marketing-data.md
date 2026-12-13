# Seoul Signal Labs marketing data — remote MCP server

Six marketing-research tools for AI agents, served through the **official Apify MCP server**. Nothing to install, nothing to host: connect your MCP client to one URL and your agent can call the tools below. Strong on Korea (Naver, Korean keywords, Korean app stores) and works globally.

```
https://mcp.apify.com?tools=riversea/naver-blog-influencer-finder,riversea/google-ads-competitor-monitor,riversea/app-review-insights,riversea/keyword-suggestions-miner,riversea/youtube-comment-insights,riversea/google-maps-rating-benchmark
```

## Tools

| Tool (MCP name) | Returns | Typical cost |
|---|---|---|
| `riversea--naver-blog-influencer-finder` | Korean Naver bloggers for a keyword, ranked: subscribers, daily visitors, activity, sponsored-post ratio, outreach score | $0.01 per blogger |
| `riversea--google-ads-competitor-monitor` | Competitors' Google ads from the Ads Transparency Center: format, days running, new since last run, longest-running ads | $0.0015 per ad, $0.01 per competitor report |
| `riversea--app-review-insights` | App Store and Google Play reviews with sentiment and complaint topics, version regressions, reply rate, competitor comparison | $0.0003 per review, $0.03 per app report |
| `riversea--keyword-suggestions-miner` | Keyword ideas from Google, YouTube, Amazon, Bing, DuckDuckGo and Naver autocomplete with cross-platform score and intent | $0.0004 per keyword, $0.01 per seed report |
| `riversea--youtube-comment-insights` | YouTube comments with sentiment, questions, content requests, buying intent, timestamps and a per-video report | $0.0004 per comment, $0.02 per video report |
| `riversea--google-maps-rating-benchmark` | Local Google Maps market: exact rating, 1-5 star counts, complaint share, adjusted rank, reviews needed to reach the top 3 | $0.003 per place, $0.02 per market report |

Prices are Apify pay-per-event prices; you pay only for saved results. Every tool has a "report only" switch for the cheapest summary run. Loading any tool also adds Apify's `get-actor-run` and `get-dataset-items` helpers for long runs.

## Connect

**OAuth (easiest).** Add the URL; your client opens an Apify sign-in on first use.

```json
{
  "mcpServers": {
    "seoul-signal-labs": {
      "url": "https://mcp.apify.com?tools=riversea/naver-blog-influencer-finder,riversea/google-ads-competitor-monitor,riversea/app-review-insights,riversea/keyword-suggestions-miner,riversea/youtube-comment-insights,riversea/google-maps-rating-benchmark"
    }
  }
}
```

**API token.** Same URL plus a header:

```json
"headers": { "Authorization": "Bearer <APIFY_TOKEN>" }
```

**No Apify account (agent pays itself).** Buy a prepaid, spend-capped token from Apify AGI with x402 (USDC) or Skyfire and send it as the Bearer token. See Apify's [agentic payments docs](https://docs.apify.com/agents/payments). All six tools use limited permissions and pay-per-event pricing, so they work with prepaid tokens.

**Only some tools?** Remove names from the `tools=` list.

## Example prompts

- "Find 10 Naver bloggers who write about 성수 카페 with at least 1,000 subscribers and less than 50% sponsored posts."
- "Which Google ads has glossier.com been running in the US for more than 60 days?"
- "Compare the last 200 Google Play reviews of Duolingo and Babbel and list the top complaint topics."
- "Give me 50 cross-platform keyword ideas for 'korean sunscreen' that appear on at least 2 sources."
- "What questions do viewers ask under this YouTube video? <url>"
- "Benchmark the top 20 dentists in Austin TX and tell me how many reviews my clinic needs to reach the top 3."

## Data and privacy

The tools read public pages only (no login, no cookies) and do not collect emails or phone numbers. Runs, billing and storage are handled by Apify.

## Links

- Publisher on Apify Store: https://apify.com/riversea
- Apify MCP server docs: https://docs.apify.com/platform/integrations/mcp

License: MIT (this repository contains configuration and documentation only).
