# TikTok Shop Brazil Scraper - Prices, Sold, Cart Saver

TikTok Shop Brazil without login: keyword or photo search for the products sold in TikTok videos, live price, list price and discount, variants with price and stock, units sold, rating, reviews, shipping, and a cart saver that finds the same product for less.

**[Run it on Apify](https://apify.com/pomlabs/tiktok-shop-brazil-scraper?utm_source=github&utm_medium=readme&utm_campaign=tiktok-shop-brazil-scraper)**: no install, free credit on a new Apify account.

Get data from **TikTok Shop Brazil** (shop.tiktok.com/br) **without login or cookies**: search by **keyword or photo** for the products sold in TikTok videos, any **product page** with the live price, list price and discount, every **variant with its own price and stock**, **units sold**, rating and reviews, **shipping fee and delivery days**, the seller and the video where the product was found; and a **cart saver** that looks for the same product for less across several links.

## Why this one

- **The products behind the videos:** a keyword returns the TikTok Shop products that videos are selling right now, with the video author and plays, so you see what is moving on TikTok.
- **Live product page data:** price, list price, discount, price range of the variants, each variant with price and stock, units sold, rating, reviews, shipping fee, free shipping flag and delivery days.
- **Reviews and details:** rating breakdown (1 to 5 stars), up to 20 review texts with date, variant, photos and verified purchase flag, brand, category path, description and specifications.
- **Shop stats:** shop link, followers, units sold, reviews, products on sale and videos.
- **Category best sellers:** give a category link (shop.tiktok.com/br/c/<name>/<id>, as in a product's categories) and get its best sellers with price, rating and units sold.
- **Share links:** vt.tiktok.com links from the app work as product links.
- **Photo search:** send a product photo, we recognize the product and return the matching TikTok Shop listings.
- **Cart saver:** up to 15 product links (add ` x2` for a quantity); for each item we look for the same product from other sellers and return the cheapest one, the most reviewed and the best rated, with the current and the new total.
- **Promotions on the page:** the promotions shown on each product page come with the product.
- Clean fields in English, prices as numbers in R$. Failed lookups are free.

## Input

| Field | What it does |
|---|---|
| `queries` | Keywords, product links or product ids, one per line. Add ` x2` after a cart item for a quantity. |
| `mode` | `auto` (default: links go to product, text to search), `search`, `image`, `product`, `cart`. |
| `imageUrl` | Photo mode: a public image link or a `data:image/...;base64` string. |
| `maxResults` | Products per keyword (1-30, default 10). |
| `sort` | `relevance` (default) or `price` (cheapest first). |
| `onlyAvailable` | Search: only products in stock (default true). |

## Output

Product row (part):

```json
{"type": "product", "store": "tiktokshop", "id": "1731255009746191852", "title": "BETTDOW Fone de ouvido sem fio Bluetooth 5.3 intra-auricular TWS/adequado para Android + ios/à prova de suor/esportes e fitness", "price": 54.08, "listPrice": 57.0, "discountPercent": 5, "currency": "BRL", "url": "https://shop.tiktok.com/br/pdp/1731255009746191852", "sold": 44277, "rating": 4.7, "reviewsCount": 7739, "shippingPrice": 9.6, "deliveryDays": [2, 8], "seller": "bettdow.br", "available": true, "videoAuthor": "ed.facilidades", "videoPlays": 534100, "status": "ok"}
```

Product mode adds `variants[]` (each with `price`, `listPrice`, `stock` and `available`), `images[]`, `priceRange`, `freeShipping` and `promotions`.

Cart row (part): `items[]` with `product`, `choice` (the item you should buy, `isCheaper` when it is another listing), `cheapest`, `options`, `mostReviewed` and `bestRated`; `currentTotal`, `newTotal` and `saving`.

Photo row: `recognized` (the search we made from the photo), `brand`, `productName` and `model`, followed by the product rows.

## Pricing

Pay per event: each product, cart or photo row is one event. Failed lookups are not charged.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~tiktok-shop-brazil-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"queries": ["fone bluetooth"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/tiktok-shop-brazil-scraper").call(run_input={"queries": ["fone bluetooth"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add tiktok-shop-brazil-scraper "https://mcp.apify.com?tools=pomlabs/tiktok-shop-brazil-scraper" -t http
```

## More Actors by Trawlyard

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=tiktok-shop-brazil-scraper)
