# StockX Product Search API: pricing, parameters and code examples

`stockx/search-products` · data API · StockX · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/stockx.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stockx%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find products and their url_key by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stockx%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stockx%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stockx/search-products", "query": "jordan 1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stockx/search-products', {'query': 'jordan 1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stockx/search-products", {
  "query": "jordan 1"
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../sdk/go) and save as `main.go`. Run with `go run .`.

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"os"
	"time"

	sandbase "github.com/sandbaseai/sandbase/sdk/go"
)

func main() {
	c, err := sandbase.NewClient("")
	if err != nil {
		log.Fatal(err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	result, err := c.Run(ctx, "stockx/search-products", sandbase.Params{
		"query": "jordan 1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stockx/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page index.  |
| `sort` | string |  | Sort id as the site names it (getBrowseSorts).  |
| `limit` | number |  | Results per page (the web app uses 10, 20 or 40).  |
| `query` | string | yes | Search text.  |
| `country` | string |  | StockX market: US (prices in USD) or GB (prices in GBP). Other markets exist upstream but were not verified.  |

## Details

The StockX Search Products endpoint returns catalog listings matching a text search query for a designated market. Results include product titles, image links, category counts, and ask totals grouped by fulfillment service level. Requests require a search query and accept optional parameters for country, sorting, and pagination.

### Use cases

- Find a product's url_key or ID from a user search query to use in downstream detail endpoints.
- Inspect total result counts distributed across categories like sneakers, apparel, and accessories.
- Track active ask counts across standard and expedited fulfillment tiers for popular search terms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stockx/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "jordan 1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | StockX market: US (prices in USD) or GB (prices in GBP). Other markets exist upstream but were not verified. |
| `limit` | number | No | Results per page (the web app uses 10, 20 or 40). |
| `page` | number | No | 1-based page index. |
| `query` | string | Yes | Search text. |
| `sort` | string | No | Sort id as the site names it (getBrowseSorts). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "count": 78860,
      "id": "sneakers",
      "name": null
    }
  ],
  "country": "US",
  "currency": "USD",
  "limit": 20,
  "next_page": 2,
  "observed_at_ms": 1797150618281,
  "page": 1,
  "page_count": 50,
  "products": [
    {
      "ask_levels": [
        {
          "count": 809,
          "expected_delivery": null,
          "inventory_type": "DFS",
          "latest_delivery": null,
          "level": "expressStandard",
          "lowest_ask": 217,
          "lowest_ask_with_fee": 234.36
        }
      ],
      "brand": "Jordan",
      "categories": null,
      "description": null,
      "gender": null,
      "highest_bid": null,
      "highest_bid_updated_at": null,
      "id": "019cfdb4-3545-7b24-8773-11f7411145fb",
      "image_url": "https://images.stockx.com/images/Air-Jordan-1-Retro-Low-OG-SP-Travis-Scott-Sail-Tropical-Pink-Product.jpg?fit=fill&bg=FFFFFF&w=140&h=100&fm=webp&auto=compres...",
      "listing_type": "STANDARD",
      "lowest_ask": null,
      "lowest_ask_updated_at": null,
      "model": null,
      "primary_title": "Jordan 1 Retro Low OG SP",
      "product_category": "sneakers",
      "release_date": null,
      "secondary_title": "Travis Scott Sail Tropical Pink",
      "title": "Jordan 1 Retro Low OG SP Travis Scott Sail Tropical Pink",
      "url": "https://stockx.com/air-jordan-1-retro-low-og-sp-travis-scott-sail-tropical-pink",
      "url_key": "air-jordan-1-retro-low-og-sp-travis-scott-sail-tropical-pink",
      "variant_count": null,
      "variant_id": null,
      "variant_size": null
    }
  ],
  "query": "jordan 1",
  "result_count": 20,
  "sort": "featured",
  "total": 1000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].url_key` | Unique product slug used to route to the product page or request detailed product market data. |
| `products[].id` | StockX unique UUID identifying the product catalog entry. |
| `products[].title` | Complete display name of the item, combining primary and secondary product titles. |
| `products[].ask_levels[].level` | Fulfillment delivery tier, such as expressStandard or expressExpedited. |
| `products[].ask_levels[].count` | Number of available asks listed under this specific fulfillment tier. |
| `categories[].count` | Total number of search matches falling within the specific category identifier. |
| `total` | Total number of matched products available for the query, capped at 1000 by the search engine. |

### Notes

- Queries are capped at a maximum of 1,000 total results; use [stockx/browse-products](browse-products.md) with category filters to reach deeper inventory.
- Pass the returned `url_key` to [stockx/get-product](get-product.md) for per-size market data or to [stockx/get-sales](get-sales.md) for recent completed transactions.
- Pagination uses a 1-based page index, with standard limit values being 10, 20, or 40 items per page.
- Market pricing and currency depend on the `country` parameter, with US (USD) and GB (GBP) supported.
- Data comes from StockX and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stockx/search-products.json`](../../../catalog/models/stockx/search-products.json) · Store page: https://www.sandbase.ai/model/stockx/search-products
