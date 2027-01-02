# TikTok Shop Scraper examples

[中文说明](README.zh-CN.md)

Python examples that export TikTok Shop data to CSV: products sorted by units sold in 6 markets, and price and stock per variant in the US.

The scripts are open source. The scraping itself runs on [TikTok Shop Scraper](https://apify.com/battery/tiktok-shop-scraper), a **paid** Actor on Apify that we make and sell. Apify's free plan includes $5 of usage a month, which is enough to try everything here.

## Setup

You need Python 3.11 or newer and a free [Apify account](https://console.apify.com/sign-up). Copy your API token from [Settings > API & Integrations](https://console.apify.com/settings/integrations).

```bash
pip install -r requirements.txt
export APIFY_TOKEN="your token"
```

## Examples

All output below is from real runs on January 2, 2027, and long output is shortened. Prices and stock change, so your numbers will differ.

### Products for a keyword, most units sold first

```bash
python best_sellers.py "water bottle" --region US --limit 30
```

```text
30 products saved to tiktok_shop.csv
   116108    32.49 USD  Bottle Buddy - Dual Function lid Water Bottle - St  (Frost Buddy)
    95415    58.49 USD  Thicc Buddy - Leak Proof - Double Wall Vacuum Seal  (Frost Buddy)
    92852    34.99 USD  HydroJug Sport | Portable Leak-Proof Water Bottle   (HydroJug)
```

30 products cost $0.027. Sample: [sample/tiktok_shop.csv](sample/tiktok_shop.csv) (first 10 rows).

### Every variant of US products

```bash
python product_details.py 1732290064410841759 1732763402679390457
```

```text
105 variants saved to tiktok_shop_variants.csv
```

Two products cost $0.0034, however many variants they have. Sample: [sample/tiktok_shop_variants.csv](sample/tiktok_shop_variants.csv) (first 10 rows).

Each run has a maximum cost (`max_total_charge_usd`), so a typo cannot become a large bill.

## Price

| Row | Price per 1,000 |
| --- | --- |
| Product from a list | $0.90 |
| Product with details (US) | $1.70 |
| Review (US) | $0.50 |

Prices are for the Apify free plan on January 2, 2027. Paid plans get 10% to 30% off. Error rows are free.

## What it cannot do

- **About 30 to 40 products for a US keyword.** Since January 1, 2027 TikTok refuses most requests for further US pages. Use several specific keywords.
- Product details and reviews work for the US only. Product lists also work for the Philippines, Vietnam, Thailand, Malaysia and Singapore.
- At most 5 reviews per product.
- The order is by total units sold among the products TikTok returned. It is not a ranking of the whole market.

## Use it from Claude, Cursor and other AI tools

Add this remote MCP server and sign in with your Apify account:

```text
https://mcp.apify.com/?tools=battery/tiktok-shop-scraper
```

In Claude Code:

```bash
claude mcp add --transport http tiktok-shop-scraper "https://mcp.apify.com/?tools=battery/tiktok-shop-scraper"
```

Then ask, for example: "List TikTok Shop US products for 'water bottle' by units sold and tell me which stores appear more than once."

## Problems and questions

Open an issue here for the scripts, or on the [Actor's Issues tab](https://apify.com/battery/tiktok-shop-scraper/issues) for the data.

These examples read public pages only. Check the site's terms and your local law before you use the data. Not affiliated with TikTok Shop.

Code: [MIT](LICENSE)
