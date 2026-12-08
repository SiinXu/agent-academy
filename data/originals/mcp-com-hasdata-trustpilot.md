# Trustpilot MCP Server

<!-- mcp-name: com.hasdata/trustpilot -->

A hosted [Trustpilot MCP server](https://hasdata.com/apis/trustpilot-api?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp&utm_content=readme-intro) that gives Claude, Cursor, Windsurf and any other MCP client three read-only Trustpilot tools. Search companies by name, domain or category, read a company's TrustScore, rating distribution and reply statistics, and pull its reviews filtered by stars, date, language and keyword, all as structured JSON, with no Trustpilot business account and nothing to host.

It reads public Trustpilot pages that a signed-out visitor can see, for any company with a profile and not only your own.

**1,000 free credits every month, no card required**, which is 100 Trustpilot calls at the 10-credit rate.

```
https://mcp.hasdata.com/mcp?apis=trustpilot
```

[![Glama score](https://glama.ai/mcp/servers/HasData/trustpilot-mcp/badges/score.svg)](https://glama.ai/mcp/servers/HasData/trustpilot-mcp)
[![tool contract](https://github.com/HasData/trustpilot-mcp/actions/workflows/contract.yml/badge.svg)](https://github.com/HasData/trustpilot-mcp/actions/workflows/contract.yml)
[![MCP](https://img.shields.io/badge/MCP-remote%20%7C%20streamable%20HTTP-6366f1?style=flat-square)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/tools-3-10b981?style=flat-square)](#tools)
[![npm](https://img.shields.io/npm/v/@hasdata/trustpilot-mcp?style=flat-square&logo=npm&label=npm&color=cb3837)](https://www.npmjs.com/package/@hasdata/trustpilot-mcp)
[![PyPI](https://img.shields.io/pypi/v/hasdata-trustpilot-mcp?style=flat-square&logo=pypi&logoColor=white&label=PyPI&color=3775a9)](https://pypi.org/project/hasdata-trustpilot-mcp/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

## Contents

- [What you need](#what-you-need)
- [Quick start](#quick-start)
- [Example prompts](#example-prompts)
- [Tools](#tools)
- [Resources](#resources)
- [Errors and failure paths](#errors-and-failure-paths)
- [Pricing, free tier and limits](#pricing-free-tier-and-limits)
- [Tool selection](#tool-selection)
- [How it compares](#how-it-compares)
- [FAQ](#faq)
- [HasData links](#hasdata-links)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## What you need

An MCP client and a HasData API key from the [dashboard](https://app.hasdata.com/sign-up?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp), free to create with no card. This is a remote server, so setup is a URL and an `x-api-key` header, with no container to run. A client that only speaks stdio reaches it through a thin launcher, published as `@hasdata/trustpilot-mcp` on npm and `hasdata-trustpilot-mcp` on PyPI, shown below.

## Quick start

The server URL is the same for every client. Each block follows that client's documented format for a remote server.

| Field | Value |
| :--- | :--- |
| URL | `https://mcp.hasdata.com/mcp?apis=trustpilot` |
| Transport | HTTP, streamable |
| Auth header | `x-api-key: YOUR_HASDATA_API_KEY` |

Clients with OAuth support can add the same URL as a connector and sign in without putting a key in a config file.

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http trustpilot "https://mcp.hasdata.com/mcp?apis=trustpilot" \
  --header "x-api-key: YOUR_HASDATA_API_KEY"
```

</details>

<details>
<summary><b>Claude Desktop</b></summary>

Customize, then Connectors, then Add, then Add custom connector. Paste `https://mcp.hasdata.com/mcp?apis=trustpilot`, continue and sign in.

For the config-file route, Claude Desktop loads only local (stdio) servers, so it reaches a remote server through a stdio launcher. The `@hasdata/trustpilot-mcp` package is that launcher, and it reads the key from the environment. Add this to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "trustpilot": {
      "command": "npx",
      "args": ["-y", "@hasdata/trustpilot-mcp"],
      "env": { "HASDATA_API_KEY": "YOUR_HASDATA_API_KEY" }
    }
  }
}
```

For Python instead of Node, swap the launcher for the PyPI package, which `uvx` runs without a manual install:

```json
{
  "mcpServers": {
    "trustpilot": {
      "command": "uvx",
      "args": ["hasdata-trustpilot-mcp"],
      "env": { "HASDATA_API_KEY": "YOUR_HASDATA_API_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>Cursor</b></summary>

`~/.cursor/mcp.json` for every project, or `.cursor/mcp.json` for one:

```json
{
  "mcpServers": {
    "trustpilot": {
      "url": "https://mcp.hasdata.com/mcp?apis=trustpilot",
      "headers": { "x-api-key": "YOUR_HASDATA_API_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>Windsurf</b></summary>

`~/.config/devin/mcp_config.json` for every project, or `.devin/mcp_config.json` in one project. The remote server goes under `serverUrl`:

```json
{
  "mcpServers": {
    "trustpilot": {
      "serverUrl": "https://mcp.hasdata.com/mcp?apis=trustpilot",
      "headers": { "x-api-key": "YOUR_HASDATA_API_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>VS Code</b></summary>

`.mcp.json` at the workspace root, or `~/.copilot/mcp-config.json` for every workspace:

```json
{
  "mcpServers": {
    "trustpilot": {
      "type": "http",
      "url": "https://mcp.hasdata.com/mcp?apis=trustpilot",
      "headers": { "x-api-key": "YOUR_HASDATA_API_KEY" }
    }
  }
}
```

</details>

## Example prompts

Each of these lands on one tool, or on two in sequence when the second needs the domain the first returns. Every call costs 10 credits.

| Prompt | Calls | Credits |
| :--- | :--- | ---: |
| Find Wise on Trustpilot and report its TrustScore, review count and star distribution. | 2, search then company | 20 |
| What do the newest reviews of `wise.com` say? Group the complaints by theme. | 1, reviews | 10 |
| What share of its negative reviews does `wise.com` answer, and how fast? | 1, company | 10 |
| How do the German and French reviews of `wise.com` compare with the English ones? | 3, reviews with `country` set to `de`, to `fr` and left at the default | 30 |
| Which money transfer companies have 4.5 stars or more on Trustpilot and at least 500 reviews? | 1 per 10 companies, search | 10 a page |
| Show the reviews of `wise.com` that mention fees and that the company replied to. | 1 per 20 reviews, reviews | 10 a page |
| Pull the one-star and two-star reviews of `wise.com` from the last 30 days. | 1 per 20 reviews, 10 at most | 10 to 100 |

A prompt that names a company instead of a domain adds one search call to resolve it. The search tool returns `domain` for every company, and that value is the `company` argument of the other two tools.

## Tools

| Tool | What it returns |
| --- | --- |
| `hasdata_trustpilot_search_getTrustpilotSearch` | Companies matching a name, domain or category, 10 per page, each with the `domain` the other two tools take, TrustScore, stars, review count, location and categories. 10 credits a call |
| `hasdata_trustpilot_company_getTrustpilotCompany` | One company's profile with TrustScore, stars, review counts, the 1 to 5 star distribution, claimed and verified flags, contact details and reply statistics. 10 credits a call |
| `hasdata_trustpilot_reviews_getTrustpilotReviews` | A company's reviews, 20 per page, with title, text, rating, dates, language, the author and the company's reply. 10 credits a call |

Three tools, 10 credits per successful call. Every tool accepts `country`, one of 22 Trustpilot country sites: `www` (the default), `uk`, `ca`, `ie`, `au`, `nz`, `de`, `at`, `ch`, `nl`, `fr`, `be`, `dk`, `es`, `it`, `no`, `se`, `fi`, `pl`, `pt`, `br` and `jp`. Reviews are shared across the sites, so `country` never changes which companies you get. On the reviews tool it sets the review language. On the other two it changes only the host in each returned `link`.

Every successful response also carries `requestMetadata` with an `id`, a `status` and the `url` of the Trustpilot page that was read, which shows the filters as Trustpilot received them.

The samples are the payload only. A `tools/call` result carries it twice, as one text block and as `structuredContent`. Both hold `url`, `status`, `text` and `json`. `url` is the REST request and `status` its HTTP code, and everything described below, `requestMetadata` included, sits under `json`. From a raw JSON-RPC response read `result.structuredContent.json`, or parse `result.content[0].text` and take `.json`. A chat client unwraps that for you. The Wise figures in this README were read on 7 December 2026.

### Search Trustpilot companies

[`hasdata_trustpilot_search_getTrustpilotSearch`](https://docs.hasdata.com/apis/trustpilot/search?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp)

A page of companies for a name, a domain or a category term.

| Parameter | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `query` | string | yes | Company name, domain or category, such as `wise` or `money transfer` |
| `trustscore` | string | | Minimum star rating, one of `3`, `4` or `4.5`. Trustpilot applies it to `stars`, the rounded score |
| `claimed` | boolean | | Only companies that have claimed their Trustpilot profile |
| `numberOfReviews` | string | | Minimum number of reviews, one of `25`, `50`, `100`, `250` or `500` |
| `page` | number | | Page number from 1 to 100, 10 companies per page, so 1,000 companies per query at most |
| `country` | string | | Trustpilot country site, defaults to `www` |

Returns `searchInformation` with `totalResults`, a `companies` array, and `pagination` with `currentPage`, `perPage` and, while more pages exist, `nextPage` and `hasdataLink`, the REST address of that next page.

Each company carries `position`, `id`, `name`, `domain`, `link`, `website`, `stars`, `trustScore` and `reviewsCount`. `location` and `categories` appear when Trustpilot shows them, and `location` holds whichever of `address`, `city`, `zipCode` and `country` the company filled in.

The filters combine. `money transfer` with `trustscore` `4.5`, `claimed` and `numberOfReviews` `500` returned 178 companies. `trustscore` is Trustpilot's own star filter, so `4.5` means 4.5 stars and returns companies whose `trustScore` is 4.3 or 4.4. For a strict TrustScore cut, compare `trustScore` in the results.

```json
{
  "position": 1,
  "id": "6033580a6bc1da00018bfdd0",
  "name": "Wise ",
  "domain": "wise.com",
  "link": "https://www.trustpilot.com/review/wise.com",
  "website": "https://wise.com",
  "stars": 4.5,
  "trustScore": 4.3,
  "reviewsCount": 307792,
  "location": {
    "address": "1st Floor Worship Square 65 Clifton Street London ",
    "city": "London",
    "zipCode": "EC2A 4JE",
    "country": "United Kingdom"
  },
  "categories": [
    { "id": "financial_institution", "name": "Financial Institution" },
    { "id": "money_transfer_service", "name": "Money Transfer Service" }
  ]
}
```

### Get a Trustpilot company

[`hasdata_trustpilot_company_getTrustpilotCompany`](https://docs.hasdata.com/apis/trustpilot/company?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp)

One company profile in full.

| Parameter | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `company` | string | yes | Company domain as in `trustpilot.com/review/{company}`, such as `wise.com`. A full Trustpilot URL also works |
| `country` | string | | Trustpilot country site, defaults to `www` |

Returns a `company` object with `id`, `name`, `website`, `link`, `logo`, `about`, `categories`, `trustScore`, `stars`, `reviewsCount`, `reviewsLast12MonthsCount`, `ratingDistribution`, `isClaimed`, `isVerified`, `verification`, `contactInfo`, `replyStats` and `countryCode`.

`ratingDistribution` has one entry per star with a `count` and a `percentage`, and the five counts add up to `reviewsCount`. One entry of `categories` is marked `isPrimary`.

`replyStats` describes how the company handles negative reviews. `replyPercentage` is `negativeReviewsWithReplies` divided by `totalNegativeReviews`, and `averageDaysToReply` is the average delay in days. `totalNegativeReviews` is not a lifetime figure. In the profile below it reads 5,045 while the distribution holds 32,708 one-star and two-star reviews. `logo` and `about` are left out of the sample below.

```json
{
  "id": "6033580a6bc1da00018bfdd0",
  "name": "Wise ",
  "website": "https://wise.com",
  "link": "https://www.trustpilot.com/review/wise.com",
  "categories": [
    { "id": "financial_institution", "name": "Financial Institution", "isPrimary": true },
    { "id": "money_transfer_service", "name": "Money Transfer Service", "isPrimary": false }
  ],
  "trustScore": 4.3,
  "stars": 4.5,
  "reviewsCount": 307792,
  "reviewsLast12MonthsCount": 31762,
  "ratingDistribution": [
    { "stars": 1, "count": 27659, "percentage": 9 },
    { "stars": 2, "count": 5049, "percentage": 1.6 },
    { "stars": 3, "count": 6993, "percentage": 2.3 },
    { "stars": 4, "count": 21477, "percentage": 7 },
    { "stars": 5, "count": 246614, "percentage": 80.1 }
  ],
  "isClaimed": true,
  "isVerified": true,
  "verification": {
    "verifiedUserIdentity": false,
    "verifiedByGoogle": false,
    "verifiedPaymentMethod": true,
    "verifiedByPersona": false
  },
  "contactInfo": {
    "address": "1st Floor Worship Square 65 Clifton Street London ",
    "city": "London",
    "zipCode": "EC2A 4JE",
    "country": "GB"
  },
  "replyStats": {
    "replyPercentage": 77.30426164519326,
    "averageDaysToReply": 0.96,
    "negativeReviewsWithReplies": 3900,
    "totalNegativeReviews": 5045,
    "lastReplyToNegativeReview": "2026-12-04 20:51:23 UTC"
  },
  "countryCode": "GB"
}
```

### Get Trustpilot reviews

[`hasdata_trustpilot_reviews_getTrustpilotReviews`](https://docs.hasdata.com/apis/trustpilot/reviews?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp)

The reviews of one company, with sorting, filtering and pagination.

| Parameter | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `company` | string | yes | Company domain as in `trustpilot.com/review/{company}`, such as `wise.com`. A full Trustpilot URL also works |
| `sortBy` | string | | `mostRecent` (default) or `mostRelevant` |
| `search` | string | | Only reviews whose text matches this keyword, such as `delivery` |
| `stars__` | array of numbers | | Star ratings to keep, any of `1`, `2`, `3`, `4` and `5`, combined with OR, such as `[1, 2]` |
| `date` | string | | Only reviews from this period, one of `last30days`, `last3months`, `last6months` or `last12months` |
| `verified` | boolean | | Only verified reviews |
| `withReplies` | boolean | | Only reviews the company replied to |
| `page` | number | | Page number from 1 to 10, 20 reviews per page |
| `country` | string | | Trustpilot country site. It sets the review language, and the default `www` means English |
| `language` | string | | Review language as an ISO code such as `en`, `de`, `ru` or `ar`, or `all` for every language. Overrides the language `country` implies |

Returns `searchInformation` with `totalResults`, a `reviews` array, and `pagination` with `currentPage`, `perPage` and, while more pages exist, `nextPage` and `hasdataLink`.

Each review carries `position`, `id`, `title`, `text`, `rating`, `publishedDate`, `experienceDate`, `language`, `verified`, `usefulCount`, `link` and an `author` object with `id`, `name`, `country`, `reviewsCount` and `link`. `author.avatar`, `updatedDate` and `companyReply` appear only when they exist. `companyReply` holds the reply `text` and its `date`. `position` keeps counting across pages, so page 2 starts at 21.

Language decides which reviews you see. With no `country` and no `language` the feed is English only. `country` `de` returned German reviews, `language` `ru` reached Russian ones, which have no country site, and `language` `all` mixes every language in one feed. `totalResults` counts the reviews that match the language and the filters, and it stays below the profile's `reviewsCount` even with `all`. For Wise it read 233,499 in English and 275,004 with `all`, against 307,792 on the profile.

Trustpilot shows a signed-out visitor 10 pages, so the feed stops at page 10, which is 200 reviews for one combination of filters. For Wise, page 10 of the default feed was dated five days before page 1, so say what period a summary spans. Each combination has its own 200, so slicing by `stars__`, `date`, `language`, `verified`, `withReplies` or `search` reaches further back. Reading each star rating on its own reaches up to 1,000 reviews instead of 200, for 50 calls.

The sample below follows a real review, with the text paraphrased and the identifiers and the author's name replaced by placeholders.

```json
{
  "position": 13,
  "id": "REVIEW_ID",
  "title": "Quick and simple ",
  "text": "Transfers go through fast, the app is easy to use and the exchange rates are good.",
  "rating": 4,
  "publishedDate": "2026-12-02",
  "experienceDate": "2026-12-02",
  "language": "en",
  "verified": true,
  "usefulCount": 0,
  "link": "https://www.trustpilot.com/reviews/REVIEW_ID",
  "author": {
    "id": "AUTHOR_ID",
    "name": "AUTHOR_NAME",
    "country": "GB",
    "reviewsCount": 7,
    "link": "https://www.trustpilot.com/users/AUTHOR_ID"
  },
  "companyReply": {
    "text": "Thanks for the kind words, we are glad the transfers and rates work well for you...",
    "date": "2026-12-07"
  }
}
```

## Resources

The server exposes 6 resources and no prompts. Each resource holds the accepted values of one parameter that takes a fixed list. Reading one costs no credits and saves the round trip of a rejected call. Each URI is `hasdata://trustpilot/<parameter>`.

| Parameter | Values | Tools | What it selects |
| --- | ---: | --- | --- |
| `country` | 22 | all three | Trustpilot country site. Default is `www`. |
| `sortBy` | 2 | reviews | Review order. |
| `stars__` | 5 | reviews | Star ratings to keep. |
| `date` | 4 | reviews | Period the reviews come from. |
| `trustscore` | 3 | search | Minimum star rating of a company. |
| `numberOfReviews` | 5 | search | Minimum number of reviews of a company. |

A resource is a JSON document with the `parameter`, its `description`, the `tools` that take it and the `values`. All six are served without an API key, so a client can read them before a user has signed up.

## Errors and failure paths

**A wrong key passes the tool list and fails on the first call.** Listing tools and resources needs no credentials, so a mistyped key still shows three tools. The first call then returns `isError: true` with `HasData API error: 401 Unauthorized`.

**Arguments are validated before anything is fetched.** An unknown `country`, a star outside 1 to 5, a missing `company` or a parameter the tool does not declare returns `isError: true` with `MCP error -32602: Input validation error` and the name of the field. Two type rules matter here. `stars__` is an array of numbers, so one rating is `[5]`, not `5`. `trustscore` and `numberOfReviews` are strings, so the values are `"4.5"` and `"500"`.

**A domain with no Trustpilot profile is an error, not an empty result.** The company and reviews tools return `isError: true` with `HasData API error: 400 Bad Request` and a `requestMetadata.status` of `error`. When the domain is a guess, run a search first and pass on the `domain` it returns.

**A search with no matches is a success with an empty array.** `requestMetadata.status` is `ok`, `totalResults` is 0 and `companies` is `[]`. The reviews tool behaves the same way when `search` matches nothing, with an empty `reviews` array. Test the array length before iterating.

**Stop paging when `nextPage` is missing.** The last page that holds data has no `nextPage`, so follow it and never request a page number you computed. On search, a later page inside the 1 to 100 range returns an empty `companies` array. On reviews, Trustpilot answers a page past the last one in one of two ways. It returns 404, which arrives as the same 400 as a missing profile, or it redirects to page 1, which arrives as a billed success that repeats page 1 with `pagination.currentPage` of 1. Treat a `currentPage` that differs from the page you asked for as the end. A page outside the allowed range, above 10 for reviews or above 100 for search, returns `isError: true` with `HasData API error: 422 Unprocessable Entity`.

**Optional fields are absent, not null.** `location` and `categories` are missing from some search results. `contactInfo` is missing from a profile that publishes no contact details, and `replyStats.lastReplyToNegativeReview` from a company that never replied. `updatedDate`, `companyReply` and `author.avatar` are missing from most reviews. Read them defensively.

**The `verified` filter and the `verified` field follow two Trustpilot labels.** The filter is Trustpilot's own and keeps reviews at its `verified` level, which for Wise were 36,912 of 233,499 English reviews with the newest a year old. The field is Trustpilot's flag on each review, and Trustpilot also sets it on recent reviews that came through a company's invitation link. To study verified reviews in the recent feed, read the field on each review.

**Text arrives as Trustpilot stores it.** A company `name` or a review `title` can end with a space, as `"Wise "` does, so trim before you match or display. Search spells the country out in `location.country` (`United Kingdom`), while the profile gives a code in `contactInfo.country` (`GB`).

Every response that reached Trustpilot carries a `requestMetadata.id`, the 400 included. Quote it in a support request.

## Pricing, free tier and limits

Each Trustpilot tool costs **10 credits per successful call**. Response size does not change the price, so a page of 20 reviews and a page of six cost the same.

The free tier is **1,000 credits every month with no card**, which is 100 Trustpilot calls. It renews every month, so a low-volume agent runs on the free tier indefinitely.

Paid plans start at **$49 a month billed annually** for 200,000 credits, which is 20,000 calls. Billed annually, the unit price falls from **$2.46 per 1,000 calls** on Startup to **$0.99** on Basic and **$0.69** on every Growth tier. Monthly billing costs more. Current figures live on the [pricing page](https://hasdata.com/prices?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp).

Your plan also sets how many requests run at once, 5 on Free and Startup, 15 on Basic and 50 to 500 on Growth. A call over the limit is refused with `429 Too Many Requests`, so cap parallel calls at your plan's limit in anything unattended.

A call that returns an error is not billed. A successful call that finds nothing is still a call.

## Tool selection

Start from what the prompt gives you. A company name goes to the search tool, which returns the `domain`, and a domain or a Trustpilot URL goes straight to the company tool or the reviews tool. The company tool answers questions about the company as a whole, such as its TrustScore, star distribution, 12-month review volume and reply statistics, in one call. The reviews tool is the only one that returns review text and authors.

## How it compares

Trustpilot publishes two API programs of its own, and they are different instruments.

| | Trustpilot for Business API | Trustpilot Data Solutions API | This server |
| :--- | :--- | :--- | :--- |
| Scope | Business data, reviews and invitations for holders of a Business account | Trustpilot's database of business profiles and consumer reviews | Any public company profile and its reviews |
| Access | A Trustpilot for Business account with the API module add-on | A waitlist, then an account set up by the Trustpilot team | A HasData API key, free to create |
| Review text | Up to 100 reviews per call | The Insights API product only. The Display API returns up to five latest reviews | 20 reviews per call, 200 per filter combination |
| Call allowance | 200,000 or 1,000,000 calls a year by tier, unlimited on the top tier | No yearly allowance published. Rate guidance of 10,000 calls an hour | 100 calls a month free, 20,000 on the entry plan |
| Writes | Review invitations and replies to feedback | None listed | None, read-only |

Every Trustpilot cell comes from its developer site as read on 8 December 2026, namely [Get started with Trustpilot for Business](https://developers.trustpilot.com/introduction/), the [API module overview](https://developers.trustpilot.com/api-module-overview/), the [Business Units API](https://developers.trustpilot.com/business-units-api/), [rate limiting](https://developers.trustpilot.com/rate-limiting/), [Get started with Data Solutions](https://developers.trustpilot.com/data-solutions-get-started/) and the [developer home page](https://developers.trustpilot.com/).

The row that decides it is access. Both Trustpilot programs start with a commercial relationship, a Trustpilot for Business account with the API module add-on or the Data Solutions waitlist. This server needs a HasData key and reads any public profile today, within the limit a signed-out visitor has.

## FAQ

### Is there an official Trustpilot MCP server?

Trustpilot's [developer documentation](https://developers.trustpilot.com/) lists REST APIs and no MCP server. This one is maintained by HasData and reads public Trustpilot pages.

### Do I need a Trustpilot account or API key?

No. The only credential is your HasData key.

### Can I read the reviews of a company I do not own?

Yes. Any company with a public Trustpilot profile works, whether or not the company has claimed it. `isClaimed` on the company tool tells you which case you are reading.

### Can I get every review of a company?

Not in one sweep. Split the request by star rating, `date` window, language or `search` keyword, because each combination has its own 200 reviews, and deduplicate on the review `id`.

### What is the difference between `rating`, `stars` and `trustScore`?

`rating` is the 1 to 5 stars on one review. `trustScore` is the company's overall decimal score. `stars` is the star rating Trustpilot draws on the profile, which is the TrustScore rounded to the nearest half, so a `trustScore` of 4.3 shows as `stars` 4.5. A profile with no reviews came back in search results with `stars` 0 and a `trustScore` of 3.5, so check `reviewsCount` before quoting a score.

### Can I use this together with other HasData APIs?

Yes. One key covers everything, and one endpoint serves them all through the `apis` parameter. Point a client at `?apis=trustpilot,yelp` to get both tool sets in one connection, or at [`mcp.hasdata.com/mcp`](https://docs.hasdata.com/mcp-server?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp) for the full catalogue.

### Is HasData affiliated with Trustpilot?

No. HasData is an independent service and is not affiliated with, endorsed by, or sponsored by Trustpilot. Trustpilot is a trademark of its respective owner. The tools work with publicly available data only, and you are responsible for using the results in line with Trustpilot's terms and the law that applies to you.

### Compliance and personal data

The reviews tool returns personal data. A review carries the author's display name, country, user ID and a link to their profile, sometimes an avatar, and the review text can name people too. Reviewers are private individuals. That can bring the response under the GDPR or the CCPA, depending on where you and the reviewers are. Decide what you need before you store it, keep it no longer than the purpose requires, and check your own obligations. Aggregate analysis rarely needs the author fields at all.

## HasData links

| | |
| :--- | :--- |
| Product page and request builder | [Trustpilot Scraper API](https://hasdata.com/apis/trustpilot-api?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp) |
| Endpoint references | [Search](https://docs.hasdata.com/apis/trustpilot/search?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp), [Company](https://docs.hasdata.com/apis/trustpilot/company?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp), [Reviews](https://docs.hasdata.com/apis/trustpilot/reviews?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp) |
| Server documentation | [MCP server docs](https://docs.hasdata.com/mcp-server?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp) |
| Every HasData tool in one server | [HasData/hasdata-mcp](https://github.com/HasData/hasdata-mcp) |
| Everything else we scrape | [All HasData scraping APIs](https://hasdata.com/apis/?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp) |
| Plans and credit costs | [Plans and credit costs](https://hasdata.com/prices?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp) |
| Keys and usage | [HasData dashboard](https://app.hasdata.com/sign-up?utm_source=github&utm_medium=syndication&utm_campaign=trustpilot-mcp) |
| Node launcher on npm | [@hasdata/trustpilot-mcp](https://www.npmjs.com/package/@hasdata/trustpilot-mcp) |
| Python launcher on PyPI | [hasdata-trustpilot-mcp](https://pypi.org/project/hasdata-trustpilot-mcp/) |

Other HasData MCP servers: [Yelp](https://github.com/HasData/yelp-mcp), [Google Maps](https://github.com/HasData/google-maps-mcp), [Glassdoor](https://github.com/HasData/glassdoor-mcp), [Yellow Pages](https://github.com/HasData/yellowpages-mcp), [Amazon](https://github.com/HasData/amazon-mcp), [Walmart](https://github.com/HasData/walmart-mcp), [Booking.com](https://github.com/HasData/booking-mcp), [Airbnb](https://github.com/HasData/airbnb-mcp), [Google Search](https://github.com/HasData/google-search-mcp), [Google Trends](https://github.com/HasData/google-trends-mcp), [DuckDuckGo](https://github.com/HasData/duckduckgo-mcp), [YouTube](https://github.com/HasData/youtube-mcp), [TikTok](https://github.com/HasData/tiktok-mcp), [Instagram](https://github.com/HasData/instagram-mcp), [Zillow](https://github.com/HasData/zillow-mcp), [Indeed](https://github.com/HasData/indeed-mcp).

## Development

The launcher is a thin stdio bridge to the remote server, so there is nothing to build.

```bash
npm install
HASDATA_API_KEY=YOUR_HASDATA_API_KEY npm test
```

The tests in `test/` assert the tool contract, the part defined on the server that can change without a commit here. They check that `?apis=trustpilot` returns the expected tool count, that no name changed, that every tool still declares its required parameters and carries a description, that the filter values and country sites documented above are still accepted, and that the resources section of this README matches the live server. Those nine checks need no key, so they also run on a fork. The tenth calls a tool for real to confirm that HasData accepts the key in use, and costs 10 credits.

The same suite runs in CI on every push to `main`, on every pull request and once a week on a schedule, because the upstream tool list can change without anyone touching this repository. A failure means the tool list moved or the key stopped working, and the assertion message says which.

## Contributing

A tool table, a response sample or a documented behaviour that does not match reality is worth an issue. There is an issue template for it. Pull requests are welcome for the same, and for anything in the launcher.

## License

MIT, see [LICENSE](LICENSE).
