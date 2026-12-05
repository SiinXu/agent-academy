# Similarweb Scraper - Website Traffic, Ranks & Similar Sites

Monthly visits, engagement, global, country and category ranks, top countries, traffic sources, AI referrals and top keywords of any domain, plus similar sites, deep dive, comparisons, domain age, contacts, tech stack, SEO audit, top website rankings and change monitor. No login.

**[Run it on Apify](https://apify.com/pomlabs/similarweb-website-traffic-scraper?utm_source=github&utm_medium=readme&utm_campaign=similarweb-website-traffic-scraper)**: no install, free credit on a new Apify account.

Paste a list of domains and get the traffic picture of each website as clean data: monthly visits, engagement, global, country and category ranks, top countries, traffic sources, visits from AI assistants and top keywords. Add similar sites, a deep dive, domain age, contacts, technologies and an SEO audit when you need them. No Similarweb subscription. No login or cookies needed from you.

**From $1.20 per 1,000 domains.** No start fee. Domains with no data, filtered domains and failed reads are never charged. You can cap the cost of every run.

## What you can do

| You want | You send |
|---|---|
| Traffic of a list of sites | `domains`: `["apify.com", "ahrefs.com"]` (domains or any URL) |
| A list from a file or Google Sheet | `urlsFromFile` |
| Up to 20 similar sites with similarity score, topic tags and related apps | `"mode": "similar_sites"` |
| Company profile, rank history, referrals, outgoing links, ads, demographics, interests, technologies | `"includeDeepDive": true` |
| One side-by-side comparison against your first domain | `"mode": "compare"` |
| Your domains plus their competitors, compared | `"mode": "market_map"` |
| Domain age, WHOIS and on-page SEO audit | `"mode": "aitdk"` |
| E-mails, phones, social profiles and tech stack | `"includeContacts": true`, `"includeSiteTechnologies": true` |
| Everything above in one go | `"mode": "all"` (add `"includeDeepDive": true` for the deep dive) |
| The biggest websites of a country or industry | `"mode": "topWebsites"`, `"rankingCountries": ["united-states"]` (a country combined with an industry lists 5 sites) |
| Only what changed since your last run | `"monitorName": "weekly", "onlyChanged": true` |
| Only domains that match your criteria | traffic, rank, engagement, source, country, category, domain ending, technology, domain age and contact filters |

## Output

One row per domain:

- **Traffic:** monthly visits, three month history, change, period growth and trend, bounce rate, pages per visit, visit duration
- **Ranks:** global, country and category rank
- **Audience:** top countries, traffic sources (direct, search, referrals, social, mail, display, AI, affiliate), the largest source, concentration and diversity scores, visit estimates by country and channel
- **Search and AI:** top keywords with volume, CPC and traffic value, visits from AI assistants by platform with history
- **Similar sites (add-on):** similarity score, category, rank, visits, topic tags, related mobile apps
- **Deep dive (add-on):** company, headquarters, employees and revenue ranges, rank history and neighbours, countries with change, search split, social networks, referring and outgoing sites, display ads and creatives, age, gender, interests, technology profile
- **Site checks (add-on):** registration dates and registrar, e-mails, phones, social profiles, technologies, SEO audit with keyword density
- **Quality:** data completeness score, missing sections and warnings on every row

Values are estimates for the month in `dataMonth`. A value the source does not publish for a site is empty, never invented.

### Output example

```json
{
  "type": "domain",
  "domain": "semrush.com",
  "dataMonth": "2026-10",
  "visits": 11366146,
  "visitsChangePercent": -7.54,
  "bounceRatePercent": 47.0,
  "pagesPerVisit": 4.54,
  "avgVisitDurationSeconds": 170.3,
  "globalRank": 4221,
  "countryRank": {
    "rank": 4173,
    "countryCode": "US",
    "country": "United States"
  },
  "categoryRank": {
    "rank": 7,
    "category": "business_and_consumer_services/online_marketing"
  },
  "topCountries": [
    {
      "countryCode": "US",
      "country": "United States",
      "sharePercent": 21.83
    },
    {
      "countryCode": "IN",
      "country": "India",
      "sharePercent": 11.65
    }
  ],
  "trafficSources": {
    "direct": 44.24,
    "organicSearch": 38.052,
    "paidSearch": 3.77,
    "referrals": 7.196,
    "organicSocial": 2.304,
    "paidSocial": 0.294,
    "mail": 1.282,
    "displayAds": 1.207,
    "genAi": 1.218,
    "affiliate": 0.438
  },
  "topKeywords": [
    {
      "keyword": "semrush",
      "searchVolume": 1492890,
      "cpcUsd": 1.0,
      "estimatedTrafficValueUsd": 1410540
    },
    {
      "keyword": "simpcity",
      "searchVolume": 4745730,
      "cpcUsd": 1.17,
      "estimatedTrafficValueUsd": 204750
    }
  ],
  "similarSites": [
    {
      "domain": "moz.com",
      "similarityRank": 1,
      "similarityPercent": 75.41,
      "visits": 860977
    },
    {
      "domain": "similarweb.com",
      "similarityRank": 2,
      "similarityPercent": 71.7,
      "visits": 7876320
    }
  ]
}
```

## Pricing

| Event | Price |
|---|---|
| Domain delivered | $0.0012 |
| Deep dive added | $0.002 |
| Similar sites added | $0.001 |
| Site checks added (domain age, contacts, technologies and/or SEO audit: one charge per domain) | $0.001 |
| Site of a top websites ranking | $0.0005 |

The comparison row is free.

## FAQ

**Do I need a Similarweb account?** No.

**Which domains have data?** Most sites with measurable traffic. Very small sites come marked `isSmallSite`, and domains with no data are reported as `not_found` and not charged.

**Can I call it from an AI agent?** Yes, it works through the Apify API and MCP server.

**Is this an official product?** No. It is an independent tool and is not affiliated with Similarweb.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~similarweb-website-traffic-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"domains": ["apify.com"], "rankingCountries": ["worldwide"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/similarweb-website-traffic-scraper").call(run_input={"domains": ["apify.com"], "rankingCountries": ["worldwide"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add similarweb-website-traffic-scraper "https://mcp.apify.com?tools=pomlabs/similarweb-website-traffic-scraper" -t http
```

## More Actors by Trawlyard

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=similarweb-website-traffic-scraper)
