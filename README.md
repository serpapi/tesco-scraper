# Tesco Scraper

Scrape Tesco search results with SerpApi's Tesco Search API. Search Tesco's online shops in the United Kingdom, Ireland, the Czech Republic, Hungary, and Slovakia by keyword, sorted by relevance or price, with Tesco's filters for new products, special offers, Tesco or Marketplace products, categories, brands, dietary needs, and item types. Get each product's Tesco product ID, GTIN, title, link, brand, thumbnail, rating, reviews, price, unit price, price before a discount, deposit return charge, offers with Clubcard prices and their first and last days, badges, and categories, whether it's sponsored or unavailable, and the delivery date and charge of Marketplace products, plus the filters of the search with their product counts.

## How to scrape Tesco search results

Search Tesco with a simple GET request:

```text
https://serpapi.com/search?engine=tesco&q=coffee&api_key=SERPAPI_API_KEY
```

- `q` is the search query: anything you'd use in a regular Tesco search, e.g., `coffee`, `milk`, or `chléb` on the Czech shop.
- `api_key` is your SerpApi API key. Replace `SERPAPI_API_KEY` with it.
- `tesco_domain` sets the Tesco online shop, and with it the country, language, and currency of the results: `tesco.com` for the United Kingdom (default), `tesco.ie` for Ireland, `nakup.itesco.cz` for the Czech Republic, `bevasarlas.tesco.hu` for Hungary, or `potravinydomov.itesco.sk` for Slovakia.
- `sort_by` sorts the products: `relevance` (default), `price_low_to_high`, or `price_high_to_low`.
- `facet` applies Tesco's filters by the IDs in `filters[].options[].id`, separated by `||`, e.g., `offer:true||category:Baby & Toddler` for Special Offers in Baby & Toddler, or `department:Water` on the Irish shop.
- `page` gets the next pages of results, with 24 products per page, or 48 with `num=48`.

Sponsored products are in `organic_results` too, with `sponsored` set to `true`, as on Tesco, so a page can have more products than `num`: the first page of `coffee` had 30 products, 6 of them sponsored, at positions 1 to 3, 6, 10, and 14.

`price` is the regular price, and Clubcard prices are in `offers`, e.g., Nescafe Original Instant Coffee 190g at £6.25, with the offer "£4.50 Clubcard Price" at £23.68/kg from 2026-11-24 to 2026-12-28. Sorting by price uses the Clubcard price where there is one: with `sort_by=price_low_to_high`, two 220ml Starbucks drinks at £2.20 with a £1.25 Clubcard Price came between products at £1.15 and £1.30.

[Register at SerpApi](https://serpapi.com?utm_source=github_tesco_scraper) to get your API key, and keep it private.

### Playground

Try the request live in the [SerpApi Playground](https://serpapi.com/playground?engine=tesco&q=coffee&utm_source=github_tesco_scraper).

[![Tesco Search API results in the SerpApi Playground](images/playground.png)](https://serpapi.com/playground?engine=tesco&q=coffee&utm_source=github_tesco_scraper)

## Code examples

The code examples read your API key from the `SERPAPI_API_KEY` environment variable:

```bash
export SERPAPI_API_KEY="SERPAPI_API_KEY"
```

Each example searches Tesco for coffee and prints the title, price, and unit price of each product on the first page.

### curl integration

Send the request with curl, which prints the full JSON response:

```bash
curl --get https://serpapi.com/search \
 --data-urlencode engine="tesco" \
 --data-urlencode q="coffee" \
 --data-urlencode api_key="$SERPAPI_API_KEY"
```

### JavaScript integration

Install the [SerpApi JavaScript library](https://github.com/serpapi/serpapi-javascript) and set your project to use ES modules:

```bash
npm install serpapi
npm pkg set type=module
```

Create an `index.js` file:

```javascript
import { getJson } from "serpapi";

const results = await getJson({
  engine: "tesco",
  api_key: process.env.SERPAPI_API_KEY,
  q: "coffee",
});

for (const product of results.organic_results ?? []) {
  console.log(product.title, product.price ?? "", product.price_unit ?? "");
}
```

Run it with `node index.js`.

### Python integration

Install the [SerpApi Python library](https://github.com/serpapi/serpapi-python):

```bash
pip install serpapi
```

Create a `main.py` file:

```python
import os
import serpapi

client = serpapi.Client(api_key=os.getenv("SERPAPI_API_KEY"))
results = client.search({
    "engine": "tesco",
    "q": "coffee",
})

for product in results.get("organic_results", []):
    print(product["title"], product.get("price"), product.get("price_unit"))
```

Run it with `python main.py`.

### Ruby integration

Install the [SerpApi Ruby library](https://github.com/serpapi/serpapi-ruby):

```bash
gem install serpapi
```

Create a `main.rb` file:

```ruby
require "serpapi"

client = SerpApi::Client.new(engine: "tesco", api_key: ENV.fetch("SERPAPI_API_KEY"))
results = client.search(q: "coffee")

results.fetch(:organic_results, []).each do |product|
  puts "#{product[:title]} #{product[:price]} #{product[:price_unit]}"
end

client.close
```

Run it with `ruby main.rb`.

### PHP integration

Install the [SerpApi PHP library](https://github.com/serpapi/serpapi-php):

```bash
composer require serpapi/serpapi-php
```

Create an `index.php` file:

```php
<?php
require 'vendor/autoload.php';

use SerpApi\Client;

$client = new Client(getenv('SERPAPI_API_KEY'), 'tesco');
$results = $client->search([
  'q' => 'coffee',
]);

foreach ($results->organic_results ?? [] as $product) {
  echo $product->title . ' ' . ($product->price ?? '') . ' ' . ($product->price_unit ?? '') . PHP_EOL;
}
```

Run it with `php index.php`.

### Go integration

Create a Go module and install the [SerpApi Go library](https://github.com/serpapi/serpapi-golang):

```bash
go mod init example.com/tesco
go get github.com/serpapi/serpapi-golang
```

Create a `main.go` file:

```go
package main

import (
	"fmt"
	"os"

	"github.com/serpapi/serpapi-golang"
)

func main() {
	setting := serpapi.NewSerpApiClientSetting(os.Getenv("SERPAPI_API_KEY"))
	setting.Engine = "tesco"
	client := serpapi.NewClient(setting)

	results, err := client.Search(map[string]string{
		"q": "coffee",
	})
	if err != nil {
		panic(err)
	}

	products, _ := results["organic_results"].([]interface{})
	for _, item := range products {
		product := item.(map[string]interface{})
		price, _ := product["price"].(string)
		priceUnit, _ := product["price_unit"].(string)
		fmt.Println(product["title"], price, priceUnit)
	}
}
```

Run it with `go run .`.

### Rust integration

Create a Cargo project and add the [SerpApi Rust library](https://github.com/serpapi/serpapi-rust) and Tokio:

```bash
cargo new tesco && cd tesco
cargo add serpapi tokio --features tokio/full
```

Replace `src/main.rs` with:

```rust
use serpapi::serpapi::Client;
use std::collections::HashMap;
use std::env;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut default = HashMap::new();
    default.insert("api_key".to_string(), env::var("SERPAPI_API_KEY")?);
    default.insert("engine".to_string(), "tesco".to_string());
    let client = Client::new(default)?;

    let mut parameter = HashMap::new();
    parameter.insert("q".to_string(), "coffee".to_string());

    let results = client.search(parameter).await?;
    if let Some(products) = results["organic_results"].as_array() {
        for product in products {
            println!(
                "{} {} {}",
                product["title"].as_str().unwrap_or_default(),
                product["price"].as_str().unwrap_or_default(),
                product["price_unit"].as_str().unwrap_or_default()
            );
        }
    }
    Ok(())
}
```

Run it with `cargo run`.

### Other programming languages

Official libraries are also available for [Java](https://github.com/serpapi/serpapi-java), [.NET](https://github.com/serpapi/serpapi-dotnet), [Swift](https://github.com/serpapi/serpapi-swift), and [C++](https://github.com/serpapi/serpapi-cpp). See [SerpApi integrations](https://serpapi.com/integrations?utm_source=github_tesco_scraper) for setup guides, or use a simple GET request from any programming language.

### Errors

Failed requests return an HTTP error status and a JSON body with an `error` message. The most common are `401` for an invalid API key, `400` for a missing or invalid parameter, such as a missing `q`, and `429` when you exceed your hourly throughput limit or run out of searches. Invalid values also return `400`, e.g., "Unsupported `tesco.de` tesco_domain parameter.", "Unsupported `newest` sort_by parameter.", "`num` parameter must be `24` or `48`.", "`page` parameter must be an integer between 1 and 2147483647.", or "`facet` parameter must be a list of filter IDs separated by `||` (e.g., `brands:Cadbury||offer:true`)." See [API status and error codes](https://serpapi.com/api-status-and-error-codes?utm_source=github_tesco_scraper) for the full list.

A search without results still returns `200`, with `search_metadata.status` set to `Success`, `search_information.organic_results_state` set to `Fully empty`, and the error "Tesco hasn't returned any results for this query.", so check for `error` before reading `organic_results`. This happens for a query Tesco has no products for, e.g., `qwxzvbnmplk`, for filters that no product matches, e.g., `new:new` for `chléb` on the Czech shop, whose New option had a count of 0, and for a page after the last, e.g., page 19 of `milk`, whose 413 results end on page 18. A filter ID that isn't in `filters`, e.g., `nonsense:xyz`, returns `400` and "Unsupported `nonsense:xyz` filter ID in `facet` parameter." on Tesco's other shops, but is ignored on tesco.com, so take the IDs from `filters`.

## Output formats: JSON and Markdown

Choose structured JSON for applications or Markdown for LLMs and AI agents:

- JSON is the default output and is useful when you need individual result fields.
- Add `output=md` to receive Markdown instead, which is more token-efficient.

Markdown is plain text, not JSON: YAML front matter with the search metadata and parameters, followed by the search information, a table of the products with a column for each field, with the title linked to Tesco, the thumbnail as an image, the categories joined with commas, each offer with its unit price and last day, e.g., "£4.50 Clubcard Price (£23.68/kg) until 2026-12-28", and the delivery of Marketplace products, e.g., "£3.00 delivery by 2026-12-10", a table of the other results when there are some, a table of the options of each filter with their IDs and counts, and links to the other pages in Markdown. The prices as numbers, in the `extracted_` fields, the first days of the offers, their `clubcard` flags, and the `serpapi_link` of the filter options are only in the JSON response. Read the response body as text instead of parsing it.

| Client | Markdown request |
|--------|------------------|
| curl | `--data-urlencode output="md"` |
| Python | `client.search({..., "output": "md"})` |
| PHP | `$client->md([...])` |
| Go | `client.Md(map[string]string{...})` |
| Rust | `client.md(parameter).await?` |

If your SDK doesn't have a Markdown helper yet, send a plain HTTP request with `output=md` and read the body as text. Learn more about [Markdown output](https://serpapi.com/markdown-output?utm_source=github_tesco_scraper).

## Tesco Search API parameters

See the [Tesco Search API documentation](https://serpapi.com/tesco-search-api?utm_source=github_tesco_scraper) for more details, with examples of [filtering](https://serpapi.com/tesco-filtering?utm_source=github_tesco_scraper) and [pagination](https://serpapi.com/tesco-pagination?utm_source=github_tesco_scraper).

| Name | Description | Requirement |
|------|-------------|-------------|
| **Search query** | | |
| `q` | The search query: anything you'd use in a regular Tesco search (e.g., `milk`, `coffee beans`, or `chléb`). When Tesco fixes the spelling (e.g., `mlik`), you get the results of the fixed query, in `search_information.spelling_fix` (e.g., milk). | Required |
| **Localization** | | |
| `tesco_domain` | The Tesco online shop to search, which sets the country, language, and currency of the results: `tesco.com` for the United Kingdom (default), `tesco.ie` for Ireland, `nakup.itesco.cz` for the Czech Republic, `bevasarlas.tesco.hu` for Hungary, or `potravinydomov.itesco.sk` for Slovakia. Other values (e.g., `tesco.de`) return a `400` error. | Optional |
| **Advanced filters** | | |
| `sort_by` | The sort order: `relevance` for Relevance (default), `price_low_to_high` for Price: low to high, or `price_high_to_low` for Price: high to low. Tesco sorts products with a Clubcard price by their Clubcard price. Other values (e.g., `newest`) return a `400` error. | Optional |
| `facet` | Filters as a list of filter IDs separated by `\|\|` (e.g., `offer:true\|\|category:Baby & Toddler` for Special Offers in Baby & Toddler, or `brands:Cadbury\|\|brands:TESCO` for both brands). The IDs are in `filters[].options[].id`, e.g., `new:true`, `offer:true`, `productSource:marketplace`, or `brands:Cadbury` on tesco.com, and `department:Water`, `brands:Rajec`, `offers:offers`, or `new:new` on the other shops. On tesco.com, as on Tesco, one category applies at a time, with its parent categories, joined with `__` (e.g., `category:Groceries & Essentials__Fresh Food`). A filter ID that isn't in `filters` (e.g., `nonsense:xyz`) is ignored on tesco.com and returns a `400` error on the other shops. | Optional |
| **Pagination** | | |
| `page` | The page number (e.g., `1` (default) for the first page, `2` for the second). Tesco counts up to 10,000 products of a search, which with 24 products per page ends on page 417. A page after the last returns an error without results. | Optional |
| `num` | The number of products per page: `24` (default) or `48`. Sponsored products come on top of them. Other values (e.g., `30`) return a `400` error. | Optional |
| **SerpApi parameters** | | |
| `engine` | Set to `tesco`. | Required |
| `api_key` | Your private SerpApi API key. | Required |
| `no_cache` | Set to `true` to request fresh results instead of using the one-hour cache. Can't be combined with `async`. | Optional |
| `async` | Set to `true` for later retrieval through the [Searches Archive API](https://serpapi.com/search-archive-api?utm_source=github_tesco_scraper). Can't be combined with `no_cache` or used with Ludicrous Speed enabled. | Optional |
| `zero_trace` | Enterprise only. Set to `true` to skip storing search parameters, files, and metadata on SerpApi servers. | Optional |
| `output` | Set to `json` (default), `html` for an HTML page that SerpApi renders from the results, instead of Tesco's page, or `md` for Markdown. | Optional |
| `json_restrictor` | Limit the JSON response to the fields you need. See the [JSON Restrictor](https://serpapi.com/json-restrictor?utm_source=github_tesco_scraper) documentation. | Optional |

## Available data on Tesco search results (JSON response)

Each item in `organic_results` is a product of the Tesco shop, sponsored products included, with its prices in the shop's currency. `other_results` has the other products Tesco shows when few products match the search, `search_information` describes the search, and `filters` lists the filters of the search, with the ID of each option for `facet`. The field guides below describe the possible fields and their types; they aren't literal API responses.

### What you get depends on the shop and the product

Some fields appear only in some searches or for some products:

| Search or product | Fields |
|-------------------|--------|
| A product with reviews | `rating` and `reviews`, e.g., 4.7 and 3894 for Nescafe Original Instant Coffee 190g. 412 of the 707 products in the responses had them |
| A product with offers | `offers`, with the description, unit price, and first and last days of each offer, and `clubcard` set to `true` for Clubcard offers, e.g., £4.50 Clubcard Price at £23.68/kg from 2026-11-24 to 2026-12-28 for Nescafe Original Instant Coffee 190g. 154 of the 161 offers in the responses were Clubcard offers |
| A product with a discount other than a Clubcard price | `old_price`, the price before the discount, e.g., £389.99 for the SHARP 50 Inch 4K UHD QLED Smart TV with Freely – 50HM5245K at £319.00, with the offer Save £70.99 |
| A product with a deposit return charge, e.g., bottled water or beer, on the Irish, Czech, Hungarian, and Slovak shops | `deposit`, e.g., €0.25 for Deep River Rock Still Water 1.5L at €1.65, 3,00 Kč, 50 Ft, or 0,15 € |
| A Marketplace product, sold and delivered by another seller | `delivery`, with the delivery date and charge, e.g., free delivery by 2026-12-10, and the Marketplace badge, but no `brand` |
| A sponsored product | `sponsored` set to `true` |
| A product Tesco shows but can't sell | `unavailable` set to `true` and `unavailable_reason`, e.g., This product's currently out of stock for Tesco Filtered Semi Skimmed Milk 2 Litre |
| A query Tesco fixes the spelling of, e.g., `mlik` | `search_information.spelling_fix`, e.g., milk |
| A search that few products match, e.g., `crème fraîche` | `other_results`, with other products Tesco shows, e.g., 23 next to the only product in `organic_results` |

`product_id` is Tesco's ID of the product, e.g., 322261843, and `link` links to the product on the shop, e.g., `https://www.tesco.com/shop/en-GB/products/322261843`. Prices are strings as displayed, in the shop's currency and format, e.g., £6.25, 21,90 Kč, 155 Ft, or 0,64 €, and floats in the `extracted_` fields, e.g., 6.25. The unit of `price_unit` depends on the product and the shop, e.g., kg, litre, each, or kg DR.WT on tesco.com, and kg or l on the Czech, Hungarian, and Slovak shops, so compare `extracted_price_unit` only between products with the same unit. `search_metadata.tesco_url` links to the same search on Tesco.

Each page has up to 24 products, or 48 with `num=48`, plus sponsored products in some searches. To get the next page, increase `page` or follow `serpapi_pagination.next`. `serpapi_pagination.other_pages` links to up to 10 nearby pages, e.g., pages 2 to 11 from page 1. Tesco counts up to 10,000 products of a search: `tesco` had 10000 results, and page 417, the last one, had 24 products and no `next`.

### Organic results

Each product in `organic_results` can include these fields, and each product in `other_results` the same ones:

```json
{
  "organic_results": [
    {
      "product_id": "String - Tesco product ID, e.g., 322261843",
      "gtin": "String - Barcode (GTIN) of the product, e.g., 08445291963764",
      "title": "String - Title of the product, e.g., Nescafe Original Instant Coffee 190g",
      "link": "String - Link to the product on the Tesco shop",
      "brand": "String - Brand of the product, as named on Tesco, e.g., NESCAFE",
      "thumbnail": "String - Link to the image of the product",
      "rating": "Float - Average rating out of 5, e.g., 4.7",
      "reviews": "Integer - Number of reviews, e.g., 3894",
      "price": "String - Regular price, as displayed, e.g., £6.25, 21,90 Kč, or 155 Ft",
      "extracted_price": "Float - Price as a number, e.g., 6.25",
      "old_price": "String - Price before a discount other than a Clubcard price, as displayed, e.g., £389.99",
      "extracted_old_price": "Float - Price before the discount as a number, e.g., 389.99",
      "price_unit": "String - Price per unit, as displayed, e.g., £32.90/kg, £0.77/litre, or 21,90 Kč/l",
      "extracted_price_unit": "Float - Price per unit as a number, e.g., 32.9",
      "deposit": "String - Deposit return charge, as displayed, e.g., €0.25, 50 Ft, or 0,15 €",
      "extracted_deposit": "Float - Deposit return charge as a number, e.g., 0.25",
      "offers": [
        {
          "description": "String - Offer, as written on Tesco, e.g., £4.50 Clubcard Price, Any 2 for £4 Clubcard Price - Selected Dairy Products 2 Litre, or Save £70.99",
          "clubcard": "Boolean - true for a Clubcard offer",
          "price_unit": "String - Price per unit with the offer, as displayed, e.g., £23.68/kg",
          "start_date": "String - First day of the offer, in YYYY-MM-DD format, e.g., 2026-11-24",
          "end_date": "String - Last day of the offer, in YYYY-MM-DD format, e.g., 2026-12-28"
        }
      ],
      "badges": "Array[String] - Badges of the product: Clubcard Price, Aldi Price Match, Everyday Low Price, New, or Marketplace",
      "categories": "Array[String] - Categories of the product, from the broadest, e.g., Groceries & Essentials, Drinks, Coffee, Instant Coffee",
      "sponsored": "Boolean - true for a sponsored product",
      "unavailable": "Boolean - true for a product Tesco shows but can't sell",
      "unavailable_reason": "String - Tesco's reason why the product is unavailable, in the shop's language, e.g., This product's currently out of stock",
      "delivery": {
        "date": "String - Delivery date of a Marketplace product, in YYYY-MM-DD format, e.g., 2026-12-10",
        "price": "String - Delivery charge, as displayed, only when delivery isn't free, e.g., £3.00",
        "extracted_price": "Float - Delivery charge as a number, 0.0 for free delivery"
      }
    }
  ]
}
```

Every product has `product_id`, `gtin`, `title`, `link`, `thumbnail`, and `categories`, and all but one unavailable Marketplace product of the 707 in the responses had `price` and `price_unit`. Offers are written in the shop's language, e.g., 39,90 Kč s Clubcard on the Czech shop, and the `price_unit` of an offer with several prices has one per price, e.g., £8.00/each, £7.50/each for 2 for £16 or 4 for £30 Clubcard Price. 104 of the products were Marketplace products, all with `delivery` and without `brand`.

### Filters

`filters` lists the filters of the search, with the ID of each option for `facet`:

```json
{
  "filters": [
    {
      "name": "String - Name of the filter, e.g., Special Offers, Categories, Brand, Department, or Promotion",
      "options": [
        {
          "name": "String - Name of the option, e.g., Cadbury",
          "id": "String - ID of the option for the facet parameter, e.g., brands:Cadbury, offer:true, category:Groceries & Essentials__Fresh Food, or department:Water",
          "count": "Integer - Number of products Tesco shows for the option, e.g., 107",
          "selected": "Boolean - true if the option is applied",
          "serpapi_link": "String - SerpApi link to the search with the option applied, or without it if it's selected"
        }
      ]
    }
  ]
}
```

The filters depend on the search. On tesco.com, most searches had New, Special Offers, Tesco and Marketplace, Categories, Brand, Lifestyle & Dietary, and Item Type, and some had filters for the query, e.g., Size, Colour, Audio Technology, and Display Resolution for `tv`. Tesco's other shops have Superdepartment, Department, Brand, Promotion, and New, Aisle once a department is applied, and, in the Irish searches, Dietary. The counts are Tesco's, so they can differ from the results you get with the option applied. Some match, e.g., 107 Special Offers for `milk` and 107 results with `offer:true`, others don't, e.g., 89 for Water on the Irish shop and 110 results with `department:Water`. The count of a category adds up those of its sub-categories, so it can be more than the results: for `milk`, which had 413 results, Groceries & Essentials had a count of 969, and applying it returned 389. Applied categories have no `count`, and options selected as the parent of an applied option, e.g., Drinks for `department:Water` on the Irish shop, have no `serpapi_link`.

### Search information and pagination

`search_information` describes the search, and `serpapi_pagination` links to the other pages:

```json
{
  "search_information": {
    "total_results": "Integer - Number of products Tesco counts for the search, up to 10000, e.g., 403",
    "query_displayed": "String - Query of the search, e.g., coffee",
    "spelling_fix": "String - Query Tesco searched instead when it fixed the spelling, e.g., milk for mlik",
    "organic_results_state": "String - Results for exact spelling, Showing results for fixed spelling, Not many results contain query, or Fully empty"
  },
  "serpapi_pagination": {
    "current": "Integer - Current page",
    "previous": "String - SerpApi link to the previous page",
    "next": "String - SerpApi link to the next page",
    "other_pages": {
      "2": "String - SerpApi link to page 2"
    }
  }
}
```

When few products match the search, `total_results` counts only those, e.g., 1 for `crème fraîche`, with 23 more products in `other_results`. Its page 2 had 22 of Tesco's closest matching products, with `organic_results_state` set to Not many results contain query and `total_results` set to 106. A search without results has `search_information` with `organic_results_state` set to Fully empty, but no `organic_results`, `filters`, or `serpapi_pagination`.

## AI agents and no-code

### MCP

Give AI agents and assistants a Tesco search tool with the hosted [SerpApi MCP server](https://github.com/serpapi/serpapi-mcp) at `https://mcp.serpapi.com/mcp`.

Claude Code:

```bash
claude mcp add --transport http serpapi https://mcp.serpapi.com/mcp --header "Authorization: Bearer $SERPAPI_API_KEY"
```

Codex, which reads the key from `SERPAPI_API_KEY`:

```bash
codex mcp add serpapi --url https://mcp.serpapi.com/mcp --bearer-token-env-var SERPAPI_API_KEY
```

Other MCP clients:

```json
{
  "mcpServers": {
    "serpapi": {
      "type": "http",
      "url": "https://mcp.serpapi.com/SERPAPI_API_KEY/mcp"
    }
  }
}
```

The server's engine catalog doesn't include the `tesco` engine yet, but its `search` tool passes any engine through to SerpApi. Ask your agent to search Tesco with the `tesco` engine, e.g., for coffee on tesco.com. The resulting tool call looks like this:

```json
{
  "name": "search",
  "arguments": {
    "params": {
      "engine": "tesco",
      "q": "coffee"
    }
  }
}
```

See the [MCP integration guide](https://serpapi.com/integrations/mcp?utm_source=github_tesco_scraper) for more clients and self-hosting.

### CLI

Search Tesco from your terminal or from AI agent workflows with the [SerpApi CLI](https://github.com/serpapi/serpapi-cli):

```bash
brew tap serpapi/homebrew-tap
brew install serpapi-cli
```

The CLI picks up `SERPAPI_API_KEY` from your environment. You can also run `serpapi login` to save a key.

```bash
serpapi search engine=tesco q=coffee
serpapi search engine=tesco q=coffee sort_by=price_low_to_high --fields "organic_results[].{title, price, price_unit, offers}"
serpapi search engine=tesco q=coffee output=md
```

### No-code tools

Use SerpApi APIs without writing code:

- [NoCodeSerpApi](https://nocodeserpapi.com/)
- [SerpApi with n8n](https://serpapi.com/blog/tag/n8n/)
- [SerpApi with Make](https://serpapi.com/blog/tag/make/)
- [More integrations](https://github.com/serpapi/serpapi-integrations/)

## Use cases

- Compare unit prices across brands and pack sizes with `extracted_price_unit`, keeping to products with the same unit, e.g., instant coffee on the first page of `coffee`, from £11.50/kg for Stockwell & Co Instant Coffee 100G to £80.56/kg for Nescafe Azera Americano Instant Coffee 90g.
- Track Clubcard prices with their first and last days, e.g., 12 of the 30 products on the first page of `coffee` had a Clubcard Price, such as Nescafe Original Instant Coffee 190g at £4.50 instead of £6.25 until 2026-12-28.
- Monitor where your brand's products rank in Tesco searches, and which placements are sponsored, e.g., 6 sponsored products from L'OR, Costa, Nescafe, and Starbucks among the first 14 results for `coffee`.
- Compare prices in Tesco's shops in 5 countries with `tesco_domain`, e.g., Tesco's own semi-skimmed milk at £0.77/litre in the United Kingdom and 21,90 Kč/l in the Czech Republic.
- Include deposit return charges in price comparisons on the Irish, Czech, Hungarian, and Slovak shops, e.g., €0.25 on top of €1.65 for Deep River Rock Still Water 1.5L.
- Monitor stock with `unavailable` and Tesco's reason, e.g., Tesco Filtered Semi Skimmed Milk 2 Litre, out of stock on the first page of `milk`.
- Compare the delivery charges and dates of Marketplace products, e.g., 23 of the 24 TVs on the first page of `tv` had free delivery, by 2026-12-09 to 2026-12-15, and one cost £3.00.
- Give AI agents and shopping assistants a grocery search tool with prices, unit prices, and Clubcard offers in 5 countries.

## Related scrapers

- [Amazon Fresh Scraper](https://github.com/serpapi/amazon-fresh-scraper): grocery search results for a delivery ZIP code
- [Google Shopping Scraper](https://github.com/serpapi/google-shopping-scraper): products and prices from Google Shopping
- [Amazon Scraper](https://github.com/serpapi/amazon-scraper): Amazon search results
- [DoorDash Scraper](https://github.com/serpapi/doordash-scraper): restaurants and stores on DoorDash, with their delivery times and fees

## Contact

Feel free to reach out at [contact@serpapi.com](mailto:contact@serpapi.com).
