# Fanatics US Search Products API: pricing, parameters and code examples

`fanatics/search-products` · data API · Fanatics US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fanatics-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fanatics%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when the user names a product, player or team in free text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fanatics%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fanatics%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fanatics/search-products", "query": "atlanta hawks jersey"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fanatics/search-products', {'query': 'atlanta hawks jersey'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fanatics/search-products", {
  "query": "atlanta hawks jersey"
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
	result, err := c.Run(ctx, "fanatics/search-products", sandbase.Params{
		"query": "atlanta hawks jersey",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fanatics/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (the site's pageNumber).  |
| `sort` | string |  | Sort order (the site's sortOption values).  |
| `query` | string | yes | Search words, as typed into the site's search box.  |
| `page_size` | number |  | Products per page (the site's pageSize). The storefront UI offers 24, 48, 72 and 96.  |
| `include_facets` | boolean |  | Include the site's facet groups (leagues, departments, players, brands, price bands) with their option URLs. Set false for a smaller result when only the products matter.  |

## Details

This endpoint performs a keyword search across the Fanatics US product catalog. It accepts a search query along with optional pagination, sorting, and facet inclusion parameters, returning a list of matching products with current USD prices, image URLs, and relevant category facets. It provides the initial entry point for user searches by player, team, or item name.

### Use cases

- Find products and current prices matching a user's free-text search for a specific team or athlete.
- Retrieve search facet groups such as leagues, departments, and gender categories to build search filters.
- Look up product IDs from search results to inspect sizes, inventory, and detailed attributes in subsequent requests.
- Display paginated search results with sort options like top sellers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fanatics/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "atlanta hawks jersey"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_facets` | boolean | No | Include the site's facet groups (leagues, departments, players, brands, price bands) with their option URLs. Set false for a smaller result when only the products matter. |
| `page` | number | No | 1-based page number (the site's pageNumber). |
| `page_size` | number | No | Products per page (the site's pageSize). The storefront UI offers 24, 48, 72 and 96. |
| `query` | string | Yes | Search words, as typed into the site's search box. |
| `sort` | string | No | Sort order (the site's sortOption values). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumb": [],
  "canonical_url": "https://www.fanatics.com/?query=atlanta%20hawks%20jersey",
  "count": 20,
  "country": "US",
  "currency": "USD",
  "facets": [
    {
      "options": [
        {
          "id": 23,
          "key": "o",
          "product_count": 20,
          "text": "NBA",
          "url": "https://www.fanatics.com/nba/o-1370+z-938737729-293541727?query=atlanta+hawks+jersey"
        }
      ],
      "title": "Leagues",
      "type": "leagues"
    }
  ],
  "next_page": null,
  "observed_at_ms": 1798474446779,
  "page": 1,
  "page_size": 24,
  "page_type": "SRP",
  "products": [
    {
      "brand": "Jordan Brand",
      "categories": [
        "Jerseys"
      ],
      "colors": [],
      "few_left": true,
      "image_url": "https://fanatics.frgimages.com/atlanta-hawks/unisex-jordan-brand-jalen-johnson-black-atlanta-hawks-swingman-jersey-statement-edition_ss5_p-203777906+u-klg9nn...",
      "is_customized": false,
      "price": {
        "clearance": 124.99,
        "discount": 124.99,
        "label": "NONE",
        "markdown_percent": 0,
        "regular": 124.99,
        "sale": 124.99
      },
      "product_id": "203777906",
      "product_tags": [],
      "ready_to_ship": true,
      "title": "Jalen Johnson Atlanta Hawks Jordan Brand Unisex Swingman Jersey - Statement Edition - Black",
      "url": "https://www.fanatics.com/nba/atlanta-hawks/jalen-johnson-atlanta-hawks-jordan-brand-unisex-swingman-jersey-statement-edition-black/o-3547+t-25812728+p-248847...",
      "web_go_live_date": "2026-09-04"
    }
  ],
  "query": "atlanta hawks jersey",
  "selections": [
    {
      "id": "0",
      "key": "qt",
      "name": "atlanta hawks jersey"
    }
  ],
  "sort": "TopSellers",
  "total_count": 20,
  "total_count_capped": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of products matching the search query, capped at 9000 by the storefront. |
| `products[].product_id` | Unique numeric identifier for the product as a string. |
| `products[].title` | Full display name of the product. |
| `products[].brand` | Brand or manufacturer name of the product. |
| `products[].price.regular` | Original standard retail price in USD. |
| `products[].price.discount` | Effective price in USD after applying active coupons or promotions. |
| `products[].few_left` | Boolean indicating whether the product has low remaining stock. |
| `facets[].options[].url` | Filter URL for a specific facet option that can be navigated or parsed. |
| `next_page` | URL or indicator for the next page of results, or null if on the final page. |

### Notes

- Pagination uses 1-based indexing via the page parameter, with supported page_size options matching storefront values such as 24, 48, 72, and 96.
- Set include_facets to false to reduce payload size when filter options like leagues, departments, and age groups are not needed.
- Pass product_id values into [fanatics/get-product](get-product.md) to check sizes and inventory levels, or use facet category paths with [fanatics/list-products](list-products.md).
- Data comes from Fanatics US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fanatics/search-products.json`](../../../catalog/models/fanatics/search-products.json) · Store page: https://www.sandbase.ai/model/fanatics/search-products
