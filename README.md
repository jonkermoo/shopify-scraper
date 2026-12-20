![Shopify Scraper: $0.50 per 1,000 products, 100 products in 1.2 seconds, reads 7 well-known stores that block basic scrapers](https://raw.githubusercontent.com/jonkermoo/shopify-scraper/main/assets/readme/hero.png?v=3)

**[Try it free on Apify](https://apify.com/datacrush/shopify-store-scraper)**

## What does Shopify Scraper do?

It turns public Shopify stores into a spreadsheet. Paste a store link and get its products with **prices, sale prices, sizes and colors, SKUs, images and availability**, as Excel, CSV or JSON, or through the API.

- **Pay only for results.** Failed links, empty pages and duplicates are free, and the run tells you why a link failed.
- **Scrape what you need:** a whole store, one collection, one product, or only products that match a keyword.
- **Several stores in one run,** all in the same table.
- **One row per product, or one row per size and color,** ready for a price list.
- **Stock counts at no extra charge,** where the store allows it.

No code and no Shopify account needed. Sign in to Apify to run it.

## Use it from code

Node (`npm install apify-client`):

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const run = await client.actor('datacrush/shopify-store-scraper').call({
  storeUrls: ['www.allbirds.com'],
  keywords: ['slip on'],
  maxResults: 3,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

Or one HTTP request:

```bash
curl -X POST "https://api.apify.com/v2/acts/datacrush~shopify-store-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"storeUrls": ["www.allbirds.com"], "keywords": ["slip on"], "maxResults": 3}'
```

## What data can you get from a Shopify store?

![Table of real output rows with title, price, compare-at price, sale flag, variant count and total stock](https://raw.githubusercontent.com/jonkermoo/shopify-scraper/main/assets/readme/output.png?v=3)

| Group | Fields |
|---|---|
| **Product** | Title, brand, type, tags, description, link, created and updated dates |
| **Price** | Price, compare-at price (the crossed-out "was" price), currency, on-sale flag |
| **Variants** | Every size and color with its SKU, price, availability and direct link |
| **Stock** (optional) | Units per variant and per product, where the store allows it |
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

## What can you use it for?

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

## How to scrape a Shopify store

1. Open [Shopify Scraper on Apify](https://apify.com/datacrush/shopify-store-scraper) and click **Try for free**.
2. Paste links into **Store URLs**: a whole store, one collection or one product.
3. Click **Start**.
4. Download the results, or send them to Google Sheets, Make, Zapier, n8n or your own app.

## Pricing

You pay per saved row, with no start fee, and failed links are free. See [current rates on Apify](https://apify.com/datacrush/shopify-store-scraper/pricing).

## Settings

| Setting | Field | Default | What it does |
|---|---|---|---|
| **Store URLs** | `storeUrls` | required | Stores, collections or products. Custom domains work. |
| **Keywords** | `keywords` | `[]` | Keeps only products that match at least one keyword. All words of that keyword must appear in the title, brand, type or tags. |
| **Maximum rows** | `maxResults` | `100` | The most rows the run saves, across all links. |
| **Row layout** | `outputFormat` | `"product"` | `"product"` for one row per product, `"variant"` for one row per size or color. |
| **Stock counts** | `stockCounts` | `false` | Adds units in stock per variant and per product. |
| **Include variants** | `includeVariants` | `true` | Keeps size and color details inside product rows. |
| **Extra product details** | `enrich` | `false` | Adds barcodes, videos and subscription plans. Slower. |
| **Proxy** | `proxyConfiguration` | off | Off by default. Turn it on for stock counts on stores that hide stock. |

## Does it work on stores that block scrapers?

Often, yes. Some big brands refuse standard access, so a basic scraper comes back empty. This one read 7 such stores in our test. When a store can't be read, the run says why and you pay nothing for it.

![Grid of 51 tested stores: 40 open to basic scrapers, 7 blocked but read by this scraper, 4 not read](https://raw.githubusercontent.com/jonkermoo/shopify-scraper/main/assets/readme/coverage.png?v=3)

## How does it compare with other Shopify scrapers?

| | **This scraper** | Others we tested |
|---|---|---|
| Cost of 1,000 products | **$0.50** | Up to $1.00 |
| Fee to start a run | **None** | Yes |
| Typical time, 100 products | **1.2 s** | Up to 12 s |
| Stock counts | **Included** | Often an extra charge |

Bigger jobs take longer: 1,000 products from three stores took 5.7 seconds, and 27,000 from one very large store took 9.4 minutes.

<details>
<summary>How we measured</summary>

- **When and where:** 18 December 2026, on the Apify platform, except the store test.
- **Scrapers:** four established Shopify product scrapers from Apify Store, each on its default settings.
- **Speed:** three runs each, 100 products from www.allbirds.com, timed from start to finish as Apify records it. The typical time is the median, the middle of the three. Ours ranged from 1.1 to 3.2 seconds. Eight later runs on three stores took 1.0 to 2.2 seconds. The others' medians ranged from 3.0 to 11.8. One scraper isn't included in the times because our spending cap stopped it early.
- **Blocked store:** one run each, 25 products from a well-known clothing brand that refuses standard access. This scraper and two of the four others delivered them. Other settings may give other results.
- **Store test:** up to 250 products per store from a fixed list of 60 brands, from one ordinary internet connection without a proxy. Nine were left out: 3 couldn't be reached and 6 couldn't be confirmed as Shopify stores. Of the other 51, this scraper read 47 and standard access read 40. The 47 stores returned 9,770 products with no duplicates and no missing prices. We then ran the stores that refuse standard access on Apify, and the same 7 were read.
- **Cost:** list prices on Apify's free plan for 1,000 products from one store, with start and request fees. The others ranged from $0.78 to $1.00, counting one price cut that starts 22 December 2026.
- **Features:** from each scraper's public documentation. Prices and features can change.

</details>

## Limits worth knowing

- **Stock isn't always an exact number.** Stores that hide stock often show at most a set number of units per item, for example 10. Such an item is reported as `stockAtLeast: 10`, never as a made-up exact count. In our test of 200 products on one such store, all 1,089 in-stock variants were checked in 2.1 minutes: 106 exact, 981 "at least 10", 2 sold out during the run.
- **Hidden stock needs the proxy.** Without it, most of those counts come back empty. Even with it, some stores refuse, and running the same store again right away can leave counts empty. You keep every product either way.
- **Some stores can't be read.** That includes password-protected stores and sites not built on Shopify. The run tells you which link failed and why.
- **Very large stores.** Above 25,000 products, items that aren't in any collection may be missed. The log says when that applies.

## FAQ

**Can I use it with ChatGPT, Claude or another AI agent?**
Yes, with AI tools that can connect to Apify's MCP server, which lets them run Apify scrapers for you.

**Can I run it on a schedule or from my own code?**
Yes. Use Apify **Schedules**, or the Apify API with its JavaScript and Python clients.

**What happens if one of my links is wrong?**
The other links still finish. The failed one is listed with its reason, and it costs nothing.

**Is it legal?**
It reads product information that stores show to every visitor and collects no personal data. Laws and store terms differ, so check what applies to you, especially before republishing data.

**Need help or a feature?**
Open an issue on the **Issues** tab of the Apify page.

<sub>Independent tool, not affiliated with or endorsed by Shopify or the stores named here.</sub>
