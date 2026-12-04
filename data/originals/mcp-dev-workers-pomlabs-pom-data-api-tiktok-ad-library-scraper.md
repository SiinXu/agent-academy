# TikTok Ad Library Scraper: Ads & Targeting · $0.30/1K

TikTok Ad Library: search by keyword, phrase, advertiser, ad ID, country, date or URL. Video, image, landing page, CTA, run dates, viewers by country, targeting, payer, advertiser list, keyword ideas, new-ads monitor, transcript, AI analysis. No login or cookies needed.

**[Run it on Apify](https://apify.com/pomlabs/tiktok-ad-library-scraper?utm_source=github&utm_medium=readme&utm_campaign=tiktok-ad-library-scraper)**: no install, free credit on a new Apify account.

Every public ad in the TikTok Ad Library (Commercial Content Library), as clean data: search by keyword, exact phrase, advertiser, ad ID, country, date or pasted address. No login or cookies needed from you.

**$0.30 per 1,000 ads.** Ad details (landing page, call to action, advertiser, payer, targeting, viewers by country) add $0.14 per 1,000. You can cap the cost of every run.

## What you get for each ad

- Advertiser name, ID, registry location, who paid for the ad, and the advertiser's TikTok profile when published
- Video, video cover and image addresses; optional download of the files
- First and last day shown, days running, `isActive` (shown in the last days)
- Unique viewers as published (for example `10K-100K`) and as numbers (`adImpressionsMin`, `adImpressionsMax`)
- Landing page, call to action and advertising objective
- Viewers by country, with age and gender breakdown when published
- Targeting by age, gender and country, target audience size and other targeting settings
- Audit status; `contentRemoved: true` when TikTok took the creative down, with the published reason in the ad details

Rows never invent a value: a field that the library does not publish is left out.

## Coverage

The library holds ads shown in the **European Economic Area, CH, GB, TR and BR** (two-letter country codes), back to October 2022 at most. It has no ads for the United States; asking for it returns a free row that says so.

## Ways to search

| You send | You get |
|---|---|
| `keywords` or `query` | Ads that match the words |
| `exactPhrases` or `exactMatch` | Ads with the exact phrase |
| `advertiserName` | Ads of every registered advertiser name that contains it |
| `advertisers`: `{"id", "name"}` | Exactly those advertisers |
| `startUrls`: pasted Ad Library addresses | The same search, with its filters |
| `adIds` or `adUrls` | Those ads |
| `countries` and filters only | Every ad that passes them |
| `urlsFromFile` | Addresses from a .txt, .csv or Google Sheet |

Filters: `countries`, `startDate`, `endDate`, `timezone`, `adType`, `adStatus`, `ages`, `gender`, `adReach`, `includeKeywords`, `excludeKeywords`, `minDaysRunning`. Order with `sortBy`: last shown, newest, oldest, most viewers or longest running. When the library cannot order a search itself (longest running, or an order combined with search words), the order is applied among the matches gathered, and each row says how many in `sortScope`.

## More than a list

- **Advertiser finder:** `"resultType": "advertisers"` returns registered advertiser names and IDs for a text.
- **Keyword ideas:** `"resultType": "keyword_ideas"` returns the searches the library suggests.
- **New-ads monitor:** `"mode": "new-only"` returns only ads you have not received yet. Add `webhookUrl` to be told.
- **AI extras (optional):** marketing analysis of each ad, text written on the picture, video transcript.
- **No lost inputs:** a search with nothing gets a free row that says why.

## Input examples

```json
{"keywords": ["skincare"], "countries": ["DE", "FR"], "adStatus": "active", "maxAdsPerSearch": 100}
```

```json
{"advertiserName": "nike", "startDate": "30 days", "sortBy": "longest_running", "maxItems": 200}
```

```json
{"query": "protein", "resultType": "advertisers"}
```

```json
{"keywords": ["travel insurance"], "mode": "new-only", "monitorName": "insurance", "includeDetails": false, "maxAdsPerSearch": 0}
```

## Output example

```json
{
  "adId": "1879135039474050",
  "adUrl": "https://library.tiktok.com/ads/detail/?ad_id=1879135039474050",
  "advertiserName": "Lori Shoes",
  "adType": "VIDEO",
  "adTitle": "Descoperă noile modele Lori Shoes",
  "adVideoUrl": "https://library.tiktok.com/api/v1/cdn/1796387145/video/aHR0cHM6Ly92MTZ...",
  "adVideoCover": "https://p16-common-sign.tiktokcdn.com/tos-alisg-p-0051c001-sg/oAQAY2gl...",
  "adVideos": [
    {
      "url": "https://library.tiktok.com/api/v1/cdn/1796387145/video/aHR0cHM6Ly92MTZ...",
      "cover": "https://p16-common-sign.tiktokcdn.com/tos-alisg-p-0051c001-sg/oAQAY2gl..."
    }
  ],
  "adImageUrls": [
    "https://p16-common-sign.tiktokcdn.com/tos-alisg-p-0051c001-sg/oAQAY2gl..."
  ],
  "adStartDate": "2026-10-15",
  "adEndDate": "2026-10-15",
  "adEstimatedAudience": "0-1K",
  "adImpressions": "0-1K",
  "industry": "Apparel & Accessories",
  "auditStatus": "1",
  "sorAuditStatus": "1",
  "adImpressionsMin": 0,
  "adImpressionsMax": 1000,
  "daysRunning": 1,
  "isActive": false,
  "adStatus": "INACTIVE",
  "adText": "Descoperă noile modele Lori Shoes",
  "adCallToAction": "Visit store",
  "adLandingUrl": "https://lorishoes.ro?utm_source=tiktok&utm_id=__CAMPAIGN_ID__&utm_camp...",
  "advertisingObjective": "Sales",
  "advertiserId": "7480863523380166673",
  "advertiserLocation": "Romania",
  "advertiserPaidForBy": "Lori Shoes",
  "advertiserTtUserId": {
    "username": "lorishoes",
    "display_name": "Lori Shoes",
    "avatar_url": "https://p16-common-sign.tiktokcdn-eu.com/tos-no1a-avt-0068c001-no/b48c...",
    "follower_count": "570",
    "profile_web_link": "https://www.tiktok.com/share/user/7470864222059414550?source=ad_review",
    "account_type": "VERIFIED_BA"
  },
  "adTotalRegions": 1,
  "targetingByLocation": [
    {
      "region": "RO",
      "impressions": "0-1K",
      "breakdowns": [
        {
          "age": "13-17",
          "gender": "MALE",
          "impressions": "0-1K"
        }
      ]
    }
  ],
  "targetAudienceSize": "8.4M-10.3M",
  "targetingByAge": [
    {
      "region": "RO",
      "13-17": true,
      "18-24": true,
      "25-34": true,
      "35-44": true,
      "45-54": true,
      "55+": true
    }
  ],
  "targetingByGender": [
    {
      "region": "RO",
      "female": true,
      "male": true,
      "unknown": true
    }
  ],
  "targeting": {
    "audience": "No",
    "countries": [
      "RO"
    ],
    "operating_systems": [
      "ALL"
    ],
    "high_spending_power": "No",
    "audience_exclude": "No"
  },
  "countriesShown": [
    "RO"
  ],
  "input": "shoes",
  "searchType": "keyword",
  "startUrl": "https://library.tiktok.com/ads?region=all&start_time=1764806400000&end...",
  "searchTotal": 5000,
  "scrapedAt": "2026-12-04T12:25:48Z",
  "status": "ok"
}
```

## Price

| Event | Price |
|---|---|
| Ad delivered | $0.0003 |
| Ad details | $0.00014 |
| AI marketing analysis | $0.005 |
| Text read from the picture | $0.003 |
| Video transcript | $0.01 |

Free rows (nothing found, source busy, errors) are never charged.

## Notes

- Without `maxItems` or `maxAdsPerSearch`, each search stops at 20 ads. Set `maxAdsPerSearch` to 0 for every ad.
- Ad details are read one ad at a time. For large lists, use `"includeDetails": false` and then ask details for the ads you choose with `adIds`.
- `isActive` and `adStatus` in a row come from the last day the ad was shown. The `adStatus` input is the library's own filter and is broader: it can return ads last shown weeks ago.
- Video links are served by TikTok and expire; use `downloadMedia` to keep the files.
- With keywords, orders other than last shown are applied to the first 600 matches.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~tiktok-ad-library-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"keywords": ["shoes"], "maxAdsPerSearch": 20}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/tiktok-ad-library-scraper").call(run_input={"keywords": ["shoes"], "maxAdsPerSearch": 20})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add tiktok-ad-library-scraper "https://mcp.apify.com?tools=pomlabs/tiktok-ad-library-scraper" -t http
```

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=tiktok-ad-library-scraper)
