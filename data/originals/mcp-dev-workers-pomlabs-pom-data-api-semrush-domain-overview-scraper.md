# Semrush Scraper - Website Traffic, Authority & Competitors

Traffic, Authority Score, ranks, countries, AI traffic, backlinks and competitors of any domain; keyword research (volume, difficulty, CPC, intent, SERP); top website rankings, competitor landscape, change monitor, Moz DA, SEO audit and AI insights. No login.

**[Run it on Apify](https://apify.com/pomlabs/semrush-domain-overview-scraper?utm_source=github&utm_medium=readme&utm_campaign=semrush-domain-overview-scraper)**: no install, free credit on a new Apify account.

Paste a list of domains and get what Semrush publishes about each website, as clean data: traffic, Authority Score, backlinks, organic and paid search, top countries, traffic sources, AI referrals, top keywords and competitors. Research keywords too: volume, difficulty, CPC, intent, variations, questions and the search results page. Add Moz metrics, an on-page SEO audit and an AI competitive reading when you need them. No Semrush subscription, login, cookies or API key.

**From $1 per 1,000 domains.** No start fee. Domains with no data are never charged. You can cap the cost of every run.

## What you can do

| You want | You send |
|---|---|
| Traffic and authority of a list of sites | `domains`: `["apify.com", "ahrefs.com"]` (domains or any URL) |
| A list from a file or Google Sheet | `urlsFromFile` |
| Full numbers of each competitor | `"includeCompetitorDetails": true` |
| A report row for each competitor too | `"competitorLandscape": true` (up to 7 per domain) |
| One side-by-side table with leaders and shared keywords | `"compareDomains": true` |
| Domain Authority and Spam Score from Moz | `"includeMozMetrics": true` |
| On-page SEO audit of each home page | `"includeSeoAudit": true` |
| AI reading: strengths, weaknesses, opportunities, actions | `"includeAiInsights": true` |
| Only what changed since your last run | `"monitorName": "weekly", "onlyChanged": true` |
| Keyword research | `"mode": "keywordOverview", "keywords": ["coffee maker"], "database": "us"` |
| The biggest websites of a country or industry | `"mode": "topWebsites", "topCountry": "us", "topIndustry": "finance"` |

## Output

One row per domain:

- **Traffic:** monthly visits and change, history, pages per visit, visit duration, bounce rate, desktop and mobile split
- **Authority:** Authority Score, global, country and category rank, Google penalty risk
- **Search:** organic and paid search traffic with history, top organic keywords with position, search volume, CPC, intent and traffic share
- **Audience:** top countries, traffic sources and destinations, visits sent by AI assistants (ChatGPT, Claude, Gemini and others)
- **Links:** backlinks and referring domains, with change and history
- **Competitors:** the closest competing websites, with full metrics as an option
- **Signals (free):** plain facts worth attention, such as a sharp drop in organic traffic or dependence on paid search

Subdomains with no page of their own fall back to the root domain, marked `usedRootDomain: true` (turn it off with `useRootDomain`). Values are Semrush estimates for the month shown in `dataMonth`. A field Semrush does not publish for a site is empty, never invented.

### Output example

```json
{
  "type": "domain",
  "domain": "apify.com",
  "dataMonth": "2026-10",
  "categories": [
    "Computer Software and Development"
  ],
  "mainCountry": "US",
  "authorityScore": 54,
  "globalRank": {
    "rank": 10822
  },
  "countryRank": {
    "rank": 10470,
    "country": "US",
    "countryName": "United States"
  },
  "visits": 5227898,
  "visitsChangePercent": 3.29,
  "pagesPerVisit": 6.2851,
  "avgVisitDurationSeconds": 580,
  "bounceRatePercent": 45.12,
  "visitsHistory": [
    {
      "month": "2026-10",
      "visits": 5227898
    }
  ],
  "desktopSharePercent": 82.21,
  "mobileSharePercent": 17.79,
  "organicSearchTraffic": 560133,
  "organicSearchChangePercent": -23.9,
  "paidSearchTraffic": 48078,
  "paidSearchChangePercent": -33.16,
  "topCountries": [
    {
      "countryCode": "US",
      "country": "United States",
      "visits": 1525896,
      "sharePercent": 29.19,
      "desktopSharePercent": 83.46,
      "mobileSharePercent": 16.54
    }
  ],
  "trafficSources": [
    {
      "source": "Direct",
      "channel": null,
      "sharePercent": 43.25,
      "visits": 1858594,
      "previousVisits": 1807044
    }
  ],
  "trafficDestinations": [
    {
      "source": "google.com",
      "channel": null,
      "sharePercent": 37.91,
      "visits": 137419,
      "previousVisits": 119273
    }
  ],
  "aiTraffic": [
    {
      "platform": "Claude",
      "domain": "claude.ai",
      "visits": 31973,
      "sharePercent": 0.78,
      "history": [
        {
          "month": "2026-10",
          "visits": 31973
        }
      ]
    }
  ],
  "aiTrafficVisits": 60904,
  "topOrganicKeywords": [
    {
      "keyword": "true people search",
      "intents": [
        "navigational"
      ],
      "position": 3,
      "searchVolume": 1830000,
      "cpcUsd": 1.59,
      "trafficSharePercent": 20.91
    }
  ],
  "backlinks": 3188395,
  "referringDomains": 24428,
  "googlePenaltyRisk": "Low",
  "competitorDetails": [
    {
      "domain": "brightdata.com",
      "mainCountry": "US",
      "authorityScore": 46,
      "globalRank": 56454,
      "countryRank": 37663,
      "visits": 866673,
      "visitsChangePercent": -3.05,
      "pagesPerVisit": 6.0938
    }
  ],
  "moz": {
    "domainAuthority": 60,
    "spamScorePercent": 3,
    "linkingRootDomains": 16700,
    "rankingKeywords": 33100,
    "topPagesByLinks": [
      {
        "url": "apify.com/",
        "pageAuthority": 60
      }
    ],
    "topLinkingDomains": [
      {
        "domain": "youtube.com",
        "domainAuthority": 100
      }
    ],
    "mozUrl": "https://moz.com/domain-analysis?site=apify.com"
  },
  "signals": [
    {
      "code": "down_organicSearch",
      "level": "warning",
      "message": "Organic search traffic fell 23.9% in the month"
    }
  ],
  "semrushUrl": "https://www.semrush.com/website/apify.com/overview/",
  "scrapedAt": "2026-12-05T15:01:19Z",
  "status": "ok"
}
```

## Keyword research

Send `"mode": "keywordOverview"` with your `keywords` and a country `database` (2 letters, default `us`). One row per keyword:

- **Demand:** monthly volume, 12-month trend, global volume and volume by country (more than 100 countries)
- **Difficulty and ads:** Keyword Difficulty, CPC in USD, ad competition, search intent
- **Ideas:** up to 30 variations and 30 questions with volume and difficulty, their totals, and topic clusters
- **Search results page:** the ranking pages with position, domain and URL

Keyword reports are read live and have a limited daily capacity. When it is used up, the row comes back as `unavailable` and is not charged; keywords read in the last 7 days still come back.

```json
{
  "type": "keyword",
  "keyword": "coffee maker",
  "database": "us",
  "volume": 165000,
  "keywordDifficulty": 76,
  "cpcUsd": 0.45,
  "competition": 1,
  "intents": ["navigational"],
  "medianReferringDomains": 95,
  "trend": [24, 24, 36],
  "globalVolume": 452690,
  "volumeByCountry": [{"database": "us", "volume": 165000, "keywordDifficulty": 76, "cpcUsd": 0.45, "competition": 1}],
  "variations": [{"keyword": "how to make french press coffee", "volume": 135000, "keywordDifficulty": 50}],
  "variationsTotal": 221011,
  "variationsTotalVolume": 6706740,
  "questions": [{"keyword": "how to make french press coffee", "volume": 135000, "keywordDifficulty": 50}],
  "questionsTotal": 61596,
  "clusters": [{"name": "drip coffee makers with grinder", "intents": {"commercial": 0.8, "transactional": 0.2}}],
  "serp": [{"position": 1, "domain": "target.com", "url": "https://www.target.com/p/..."}],
  "semrushUrl": "https://www.semrush.com/analytics/keywordoverview/?q=coffee%20maker&db=us",
  "status": "ok"
}
```

## Input examples

```json
{"mode": "keywordOverview", "keywords": ["coffee maker", "cold brew"], "database": "us"}
```

```json
{"domains": ["apify.com", "ahrefs.com", "notion.so"], "compareDomains": true, "includeMozMetrics": true}
```

```json
{"domains": ["ahrefs.com"], "competitorLandscape": true, "includeAiInsights": true}
```

```json
{"domains": ["yourcompetitor.com"], "monitorName": "weekly", "onlyChanged": true}
```

```json
{"mode": "topWebsites", "topCountry": "global,us", "topIndustry": "all", "maxTopSites": 100}
```

## Pricing

Pay per result. No start fee.

| Event | Free | Bronze | Silver | Gold and above |
|---|---|---|---|---|
| Domain overview delivered | $0.002 | $0.0015 | $0.0012 | $0.001 |
| Keyword report (per keyword) | $0.0054 | $0.0018 | $0.0016 | $0.0015 |
| Site in a top-websites ranking | $0.0003 | $0.00025 | $0.0002 | $0.0002 |
| Competitor details (per domain) | $0.001 | $0.001 | $0.001 | $0.001 |
| Moz metrics (per domain) | $0.003 | $0.003 | $0.003 | $0.003 |
| SEO audit (per domain) | $0.002 | $0.002 | $0.002 | $0.002 |
| AI insights (per domain) | $0.008 | $0.008 | $0.008 | $0.008 |

Each competitor row of `competitorLandscape` is a domain overview. The comparison table and the signals are free. Invalid inputs, domains with no data, errors and (with `onlyChanged`) unchanged domains are never charged, and the same domain written twice is read once. An extra that could not be delivered is not charged and the row says why.

## FAQ

**Do I need a Semrush account or API key?** No. Just send domains.

**Which domains have data?** Most sites with real traffic. Semrush publishes no page for some domains; those come back as `not_found`, free of charge.

**Does it return keyword research?** Yes, with `"mode": "keywordOverview"` (see above).

**Does it return backlink lists?** No. It returns the backlink and referring domain totals that Semrush publishes for each website.

**How fast is it?** In our latest test, 1,000 domains in one run took about 5 minutes.

**Is it legal?** Web scraping is legal if you are extracting publicly available data. The Actor reads website statistics that are published for anyone to see. You are responsible for how you use the data.

## More Trawlyard Actors

Other Actors from Trawlyard for the same kind of job:

- [Google Ads Transparency Scraper](https://apify.com/pomlabs/google-ads-transparency-scraper)
- [TikTok Ad Library Scraper](https://apify.com/pomlabs/tiktok-ad-library-scraper)
- [LinkedIn Ad Library Scraper](https://apify.com/pomlabs/linkedin-ad-library-scraper)
- [Web Search API - Google, Bing, Yahoo, DuckDuckGo & Brave](https://apify.com/pomlabs/multi-engine-web-search)
<!-- /mais-robos -->

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~semrush-domain-overview-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"domains": ["apify.com"], "topCountry": "global", "topIndustry": "all"}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/semrush-domain-overview-scraper").call(run_input={"domains": ["apify.com"], "topCountry": "global", "topIndustry": "all"})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add semrush-domain-overview-scraper "https://mcp.apify.com?tools=pomlabs/semrush-domain-overview-scraper" -t http
```

## More Actors by Trawlyard

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=semrush-domain-overview-scraper)
