![Shopify Scraper: $0.30 per 1,000 products, 100 products in 1.2 seconds, reads 7 well-known stores that block basic scrapers](https://raw.githubusercontent.com/jonkermoo/shopify-scraper/main/assets/readme/hero.png)

# Shopify Scraper: products, prices, variants and stock

Paste a link to any public Shopify store. Get every product with its price, sale price, sizes and colors, SKUs, images and stock, as **Excel, CSV or JSON**, or through the API.

No start fee. You pay only for the rows you receive.

## Why choose this Shopify scraper?

- **Low, flat price.** $0.30 per 1,000 products. Others we tested cost up to $1.00.
- **Quick.** 100 products in 1.2 seconds. Others we tested took up to 12.
- **Reads stores that block scrapers.** In our test it read 7 well-known brands that refuse standard access.
- **Stock counts at no extra charge.** Also on many stores that hide their stock.
- **No silent failures.** Every link that fails comes with a reason, and you don't pay for it.

## How much does it cost to scrape Shopify?

![Bar chart: 1,000 products cost $0.30 with this scraper, and up to $1.00 with others we tested](https://raw.githubusercontent.com/jonkermoo/shopify-scraper/main/assets/readme/cost.png)

| You scrape | You pay |
|---|---|
| 100 products | $0.03 |
| 1,000 products | $0.30 |
| 10,000 products | $3.00 |

That is the whole price list. The run stops exactly at the **Maximum rows** you set, so a job can't cost more than you planned.

## How fast is it?

![Bar chart: 100 products take 1.2 seconds with this scraper, and up to 12 seconds with others we tested](https://raw.githubusercontent.com/jonkermoo/shopify-scraper/main/assets/readme/speed.png)

Bigger jobs in our tests: 1,000 products from three stores took 5.7 seconds. 27,000 products from one very large store took 9.4 minutes.

## Does it work on stores that block scrapers?

![Grid of 51 tested stores: 40 open to basic scrapers, 7 blocked but read by this scraper, 4 not read](https://raw.githubusercontent.com/jonkermoo/shopify-scraper/main/assets/readme/coverage.png)

Often, yes. Some big brands refuse standard access, so a basic scraper comes back empty. This one read 7 such stores in our test. When a store can't be read, the run says why and you pay nothing for it.

## How does it compare with other Shopify scrapers?

| | **This scraper** | Others we tested |
|---|---|---|
| Cost of 1,000 products | **$0.30** | Up to $1.00 |
| Fee to start a run | **None** | Yes |
| Typical time, 100 products | **1.2 s** | Up to 12 s |
| Stores that block basic scrapers | **Often readable** | Varies |
| Stock counts | **Included** | Often an extra charge |
| Stock on stores that hide it | **Yes, with the proxy on** | Not offered or not listed |
| Filter by keyword | **Yes** | Most |

<details>
<summary>How we measured</summary>

- **When and where:** 18 December 2026, on the Apify platform, except the store test.
- **Scrapers:** four established Shopify product scrapers from Apify Store, each on its default settings.
- **Speed:** three runs each, 100 products from www.allbirds.com, timed from start to finish as Apify records it. The typical time is the median, the middle of the three. Ours ranged from 1.1 to 3.2 seconds. The others' medians ranged from 3.0 to 11.8. One scraper isn't included in the times because our spending cap stopped it early.
- **Blocked store:** one run each, 25 products from a well-known clothing brand that refuses standard access. This scraper and two of the four others delivered them. Other settings may give other results.
- **Store test:** up to 250 products per store from a fixed list of 60 brands, from one ordinary internet connection without a proxy. Nine were left out: 3 couldn't be reached and 6 couldn't be confirmed as Shopify stores. Of the other 51, this scraper read 47 and standard access read 40. The 47 stores returned 9,770 products with no duplicates and no missing prices.
- **Cost:** list prices on Apify's free plan for 1,000 products from one store, with start and request fees. The others ranged from $0.78 to $1.00, counting one price cut that starts 22 December 2026.
- **Features:** from each scraper's public documentation. Prices and features can change.

</details>

## What data do you get?

![Table of real output rows with title, price, compare-at price, sale flag, variant count and total stock](https://raw.githubusercontent.com/jonkermoo/shopify-scraper/main/assets/readme/output.png)

| Group | Fields |
|---|---|
| **Product** | Title, brand, type, tags, description, link, created and updated dates |
| **Price** | Price, compare-at price (the crossed-out "was" price), currency, on-sale flag |
| **Variants** | Every size and color with its SKU, price, availability and direct link |
| **Stock** | Units per variant and per product, or a minimum when the store limits what it shows |
| **Images** | Main image and full gallery |
| **Extra details** | Barcodes, videos and subscription plans, where the store shares them |

<details>
<summary>Example row (JSON, shortened)</summary>

```json
{
  "storeDomain": "www.allbirds.com",
  "url": "https://www.allbirds.com/products/mens-cruiser-slip-on-natural-black",
  "title": "Men's Cruiser Slip On - Natural Black (Blizzard Sole)",
  "vendor": "Allbirds",
  "type": "Shoes",
  "currency": "USD",
  "price": "80.00",
  "compareAtPrice": "100.00",
  "onSale": true,
  "available": true,
  "totalStock": 1,
  "variantCount": 13,
  "variants": [{ "id": 41271280402512, "title": "11", "sku": "A12642M110", "price": "80.00", "available": true, "stockCount": 1 }]
}
```

</details>

## How to scrape a Shopify store

1. Open Shopify Scraper on Apify and click **Try for free**.
2. Paste links into **Store URLs**: a whole store, one collection or one product.
3. Click **Start**.
4. Download the results, or send them to Google Sheets, Make, Zapier, n8n or your own app.

## Examples to copy

**Export a competitor's catalog**

```json
{ "storeUrls": ["www.allbirds.com"], "maxResults": 1000 }
```

**Track sale items and how many are left** (schedule it daily)

```json
{ "storeUrls": ["https://www.allbirds.com/collections/sale-mens"], "stockCounts": true, "outputFormat": "variant", "maxResults": 500 }
```

**Find one product type across several stores** (you pay only for matches)

```json
{ "storeUrls": ["www.allbirds.com", "www.stussy.com", "www.culturekings.com.au"], "keywords": ["hoodie"], "maxResults": 300 }
```

## Settings

| Setting | What it does |
|---|---|
| **Store URLs** | Stores, collections or products. Custom domains work. |
| **Keywords** | Keeps only products where every word appears in the title, brand, type or tags. |
| **Maximum rows** | The most rows the run saves, across all links. |
| **Row layout** | One row per product, or one row per size or color. |
| **Stock counts** | Adds units in stock per variant and per product. |
| **Include variants** | Keeps size and color details inside product rows. |
| **Extra product details** | Adds barcodes, videos and subscription plans. Slower. |
| **Proxy** | Off by default. Turn it on for stock counts on stores that hide stock. |

## Limits worth knowing

- **Stock isn't always an exact number.** Stores that hide stock often show at most a set number of units per item, for example 10. Such an item is reported as `stockAtLeast: 10`, never as a made-up exact count. In our test of 200 products on one such store, all 1,089 in-stock variants were checked in 2.1 minutes: 106 exact, 981 "at least 10", 2 sold out during the run.
- **Hidden stock needs the proxy.** Without it, most of those counts come back empty. Even with it, a busy store can leave some uncounted. You keep every product either way.
- **Some stores can't be read.** That includes password-protected stores and sites not built on Shopify. The run tells you which link failed and why.
- **Very large stores.** Above 25,000 products, items that aren't in any collection may be missed. The log says when that applies.

## FAQ

**Can I run it on a schedule or from my own code?**
Yes. Use Apify **Schedules**, or the Apify API with its JavaScript and Python clients.

**What happens if one of my links is wrong?**
The other links still finish. The failed one is listed with its reason, and it costs nothing.

**Is it legal?**
It reads product information that stores show to every visitor and collects no personal data. Laws and store terms differ, so check what applies to you, especially before republishing data.

**Need help or a feature?**
Open an issue on the **Issues** tab of the Apify page.

<sub>Independent tool, not affiliated with or endorsed by Shopify or the stores named here.</sub>
