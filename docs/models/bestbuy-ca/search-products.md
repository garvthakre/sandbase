# Best Buy Canada Search Products API: pricing, parameters and code examples

`bestbuy-ca/search-products` · data API · Best Buy Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/best-buy-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bestbuy-ca%2Fsearch-products#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding or comparing products, prices and online stock at Best Buy in Canada.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bestbuy-ca%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bestbuy-ca%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bestbuy-ca/search-products", "query": "laptop"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bestbuy-ca/search-products', {'query': 'laptop'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bestbuy-ca/search-products", {
  "query": "laptop"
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
	result, err := c.Run(ctx, "bestbuy-ca/search-products", sandbase.Params{
		"query": "laptop",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bestbuy-ca/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | From 1; follow next_page.  |
| `sort` | string |  | Default best_match. rating is the order Best Buy gives, not strictly by average.  |
| `query` | string |  | Words or a SKU, e.g. ps5 pro. Put brands, prices and categories in their own fields.  |
| `brands` | array |  | e.g. HP. Results match any. Upper and lower case do not matter.  |
| `filters` | array |  | Copied from available_filters, in the same language. Two values of one filter match either; different filters must all match.  |
| `on_sale` | boolean |  | true keeps only products on sale.  |
| `sold_by` | string |  | best_buy leaves out marketplace sellers.  |
| `language` | string |  | Language of names, texts and filter values. Default en.  |
| `province` | string |  | Adds eco_fee for this province.  |
| `max_price` | number |  | CAD, inclusive.  |
| `min_price` | number |  | CAD, inclusive.  |
| `page_size` | number |  | Default 24.  |
| `category_id` | string |  | End of the category address: 20352 in bestbuy.ca/en-ca/category/laptops-macbooks/20352. Look ids up with list_categories.  |
| `include_filters` | boolean |  | true adds available_filters: the filters of this search with their values.  |

## Details

This API searches Best Buy Canada's online catalog and returns product listings with pricing, inventory levels, ratings, and seller details. It accepts search keywords, SKUs, category IDs, brand names, price ranges, and site filters in either English or French. Results include pagination metadata and links to product pages.

### Use cases

- Track competitor pricing and active sales across specific consumer electronics categories in Canada.
- Monitor online stock availability and quantity levels for high-demand hardware.
- Find product SKUs and URLs matching specific technical specifications like RAM or screen size.
- Filter search results to distinguish between direct Best Buy inventory and third-party marketplace listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bestbuy-ca/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "laptop"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brands` | array<string> | No | e.g. HP. Results match any. Upper and lower case do not matter. |
| `category_id` | string | No | End of the category address: 20352 in bestbuy.ca/en-ca/category/laptops-macbooks/20352. Look ids up with list_categories. |
| `filters` | array<object> | No | Copied from available_filters, in the same language. Two values of one filter match either; different filters must all match. |
| `include_filters` | boolean | No | true adds available_filters: the filters of this search with their values. |
| `language` | string | No | Language of names, texts and filter values. Default en. |
| `max_price` | number | No | CAD, inclusive. |
| `min_price` | number | No | CAD, inclusive. |
| `on_sale` | boolean | No | true keeps only products on sale. |
| `page` | number | No | From 1; follow next_page. |
| `page_size` | number | No | Default 24. |
| `province` | string | No | Adds eco_fee for this province. |
| `query` | string | No | Words or a SKU, e.g. ps5 pro. Put brands, prices and categories in their own fields. |
| `sold_by` | string | No | best_buy leaves out marketplace sellers. |
| `sort` | string | No | Default best_match. rating is the order Best Buy gives, not strictly by average. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_filters": [],
  "category": null,
  "category_id": null,
  "count": 24,
  "currency": "CAD",
  "language": "en",
  "next_page": 2,
  "observed_at_ms": 1798477309768,
  "page": 1,
  "page_size": 24,
  "province": null,
  "query": "laptop",
  "results": [
    {
      "carrier_plan": false,
      "category": "Windows Laptops",
      "category_id": "36711",
      "clearance": false,
      "discount": 350,
      "eco_fee": null,
      "image_url": "https://multimedia.bbycastatic.ca/multimedia/products/150x150/197/19784/19784198.jpg",
      "monthly_financing": null,
      "name": "Lenovo IdeaPad Slim 3 15.6\" Laptop, Business Student - AMD Athlon Silver 10 - 8GB LPDDR5 - 128GB SSD - Windows 11 Home - Abyss Blue",
      "online_quantity": 1463,
      "online_status": "in_stock",
      "pinned": false,
      "price": 349.99,
      "price_unit": null,
      "rating": 3,
      "rating_count": 10,
      "regular_price": 699.99,
      "sale_ends_at": "2027-01-01T07:00:00Z",
      "seller": {
        "marketplace": false,
        "name": "Best Buy",
        "seller_id": null
      },
      "sku": "19784198",
      "url": "https://www.bestbuy.ca/en-ca/product/lenovo-ideapad-slim-3-15-6-laptop-business-student-amd-athlon-silver-10-8gb-lpddr5-128gb-ssd-windows-11-home-abyss-blue/..."
    }
  ],
  "total_count": 17409
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].sku` | Unique numeric product identifier used by Best Buy Canada. |
| `results[].name` | Full product title including model, specs, and color. |
| `results[].price` | Current selling price in CAD. |
| `results[].regular_price` | Standard non-discounted price in CAD. |
| `results[].discount` | Total savings in CAD when the product is on sale. |
| `results[].online_quantity` | Number of units currently available for purchase online. |
| `results[].sale_ends_at` | ISO 8601 UTC timestamp indicating when the current promotion expires. |
| `results[].seller.marketplace` | Boolean indicating whether the item is sold by a third-party marketplace vendor rather than Best Buy directly. |
| `results[].rating` | Average customer review score out of 5. |
| `total_count` | Total number of products matching the query and filter criteria. |

### Notes

- Navigate through large result sets using the page parameter and the page number provided in next_page.
- Set include_filters to true to populate available_filters with facet values that can be passed into subsequent requests.
- To retrieve category identifiers for category_id, use the [bestbuy-ca/list-categories](list-categories.md) endpoint.
- This endpoint only reflects online catalog availability; use [bestbuy-ca/check-stock](check-stock.md) to check inventory levels at specific physical retail stores.
- Data comes from Best Buy Canada and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bestbuy-ca/search-products.json`](../../../catalog/models/bestbuy-ca/search-products.json) · Store page: https://www.sandbase.ai/model/bestbuy-ca/search-products
