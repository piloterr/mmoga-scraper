<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mmoga-scraper"><img src="images/banner.png" alt="MMOGA Scraper API by Piloterr – scrape MMOGA data as JSON" width="100%"></a>
</p>

# MMOGA Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=mmoga-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr MMOGA Scraper API** lets you extract public data from MMOGA as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **MMOGA Product API** — Read one MMOGA offer from its URL: current and previous price in euros, platform, region, stock and delivery time.
- **MMOGA Search API** — Search MMOGA by keyword and get priced game listings with current price, former price, image and product link.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [MMOGA Product API](#mmoga-product-api) | `/v2/mmoga/product` | 100 | Read one MMOGA offer from its URL |
| [MMOGA Search API](#mmoga-search-api) | `/v2/mmoga/search` | 100 | Search MMOGA by keyword and get priced game listings with current price, former price, image and product link. |

## Table of contents

- [How it works](#how-it-works)
- [MMOGA Product API](#mmoga-product-api)
- [MMOGA Search API](#mmoga-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=mmoga-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## MMOGA Product API

Read one MMOGA offer from its URL: current and previous price in euros, platform, region, stock and delivery time.

`GET | POST https://api.piloterr.com/v2/mmoga/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of an offer on mmoga.com, or its path. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/mmoga/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.mmoga.com/Steam-Games/SCUM.html",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MmogaProduct = {
  id?: string;
  url?: string;
  name?: string;
  image?: string;
  price?: number;
  stock?: string;
  region?: string;
  currency?: string;
  delivery?: string;
  platform?: string;
  description?: string;
  price_display?: string;
  previous_price?: number;
  previous_price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.mmoga.com/Steam-Games/SCUM.html",
});

const response = await fetch(`https://api.piloterr.com/v2/mmoga/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MmogaProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/mmoga/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.mmoga.com/Steam-Games/SCUM.html"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "1138717",
  "url": "https://www.mmoga.com/Steam-Games/SCUM.html",
  "name": "SCUM",
  "image": "https://www.mmoga.com/images/games/_ext/1138717/scum_large.png",
  "price": 5.99,
  "stock": "available",
  "region": "Worldwide",
  "currency": "EUR",
  "delivery": "5-10 minutes",
  "platform": "Steam",
  "description": "Buy SCUM Key - SCUM aims to evolve the multiplayer open world survival game with unprecedented levels of character customization, control…",
  "price_display": "€ 5,99",
  "previous_price": 38.99,
  "previous_price_display": "RRP € 38,99"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Number from the product image address, or the URL path. |
| `url` | string | URL that was read. |
| `name` | string | Name of the offer. |
| `image` | string | Product picture URL, or null. |
| `price` | number | Current price. |
| `stock` | string | Stock text, such as available, or null. |
| `region` | string | Region of the key, such as Worldwide or EU, or null. |
| `currency` | string | Currency code, usually EUR. |
| `delivery` | string | Delivery time text, or null. |
| `platform` | string | Platform, such as Steam, or null. |
| `description` | string | Description text of the offer, or null. |
| `price_display` | string | Current price as written on the page. |
| `previous_price` | number | Crossed-out price, or null. |
| `previous_price_display` | string | Crossed-out price as written, such as RRP € 38,99, or null. |

## MMOGA Search API

Search MMOGA by keyword and get priced game listings with current price, former price, image and product link.

`GET | POST https://api.piloterr.com/v2/mmoga/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or an MMOGA search URL carrying keywords. |
| `page` | number | — | Page number, starting at 1. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/mmoga/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "scum",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MmogaSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    image?: string;
    price?: number;
    currency?: string;
    price_display?: string;
    previous_price?: number;
    previous_price_display?: string;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "scum",
});

const response = await fetch(`https://api.piloterr.com/v2/mmoga/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MmogaSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/mmoga/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "scum"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "1138717",
      "url": "https://www.mmoga.com/Steam-Games/SCUM.html",
      "name": "SCUM",
      "image": "https://www.mmoga.com/images/games/_ext/1138717/scum_medium.png",
      "price": 5.99,
      "currency": "EUR",
      "price_display": "€ 5,99",
      "previous_price": 38.99,
      "previous_price_display": "€ 38,99"
    },
    {
      "id": "1640305",
      "url": "https://www.mmoga.com/Steam-Games/SCUM-Raymond-Cruz-DLC.html",
      "name": "SCUM - Raymond Cruz (DLC)",
      "image": "https://www.mmoga.com/images/games/_ext/1640305/scum-raymond-cruz-dlc_medium.png",
      "price": 7.99,
      "currency": "EUR",
      "price_display": "€ 7,99",
      "previous_price": 14.79,
      "previous_price_display": "€ 14,79"
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 5,
    "total_pages": 1,
    "total_results": 13
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Priced listings: id, name, url, price, price_display, previous_price, previous_price_display, currency and image. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].currency` | string |  |
| `results[].price_display` | string |  |
| `results[].previous_price` | number |  |
| `results[].previous_price_display` | string |  |
| `pagination` | object | page, per_page (results returned), total_results (count announced by the site), total_pages and next (URL of the following page or null). |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — MMOGA plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=mmoga-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape MMOGA?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/mmoga/product` **100**, `/v2/mmoga/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=mmoga-scraper) for plans.

### What data does the MMOGA API return?

Each endpoint returns structured JSON: **MMOGA Product** — `id`, `url`, `name`, `image`, `price`, `stock`; **MMOGA Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].image`, `results[].price`.

### How do I paginate MMOGA results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=mmoga-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=mmoga-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mmoga-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mmoga-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>MMOGA is a trademark of its respective owner. This repository is not affiliated with or endorsed by MMOGA. Examples are released under the MIT license.</sub>
