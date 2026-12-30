# Sephora Search Products API: pricing, parameters and code examples

`sephora/search-products` · data API · Sephora · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sephora.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sephora%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Sephora products for a keyword, brand or product type; take `product_id` to `get_product` for variants and stock.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sephora%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sephora%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sephora/search-products", "query": "lipstick"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sephora/search-products', {'query': 'lipstick'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sephora/search-products", {
  "query": "lipstick"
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
	result, err := c.Run(ctx, "sephora/search-products", sandbase.Params{
		"query": "lipstick",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sephora/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `sort` | string |  | Sort.  |
| `query` | string | yes | Keyword, e.g. `lipstick` or `vitamin c serum`.  |
| `page_size` | number |  | Page size.  |

## Details

This endpoint returns product search results from Sephora US matching a text query, brand, or category term. It provides a list of matching products with ratings, reviews, badges, and list or sale prices, as well as category facet counts and related search queries. Requests require a `query` string and accept optional pagination and sorting parameters.

### Use cases

- Locate Sephora products matching a keyword, ingredient, or brand name.
- Collect `product_id` values to query [sephora/get-product](get-product.md) for stock and variant details.
- Retrieve category facets and product counts to build faceted search navigation.
- Extract related search terms to generate query suggestions or autocomplete options.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sephora/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "lipstick"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `query` | string | Yes | Keyword, e.g. `lipstick` or `vitamin c serum`. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "category_id": "cat140006",
      "level": 0,
      "name": "Makeup",
      "product_count": 169,
      "url": null
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798474375259,
  "page": 1,
  "page_size": 24,
  "products": [
    {
      "brand": "MAC Cosmetics",
      "image_url": "https://www.sephora.com/productimages/sku/s2764421-main-zoom.jpg?imwidth=270",
      "is_bestseller": true,
      "is_limited_edition": false,
      "is_new": false,
      "is_online_only": false,
      "is_sephora_exclusive": false,
      "list_price": {
        "currency": "USD",
        "display": "$16.00 - $25.00",
        "max": 25,
        "min": 16
      },
      "more_colors": 27,
      "name": "M·A·Cximal Silky Matte 12HR Wear Lipstick",
      "product_id": "P510799",
      "rating": 4.5842,
      "review_count": 796,
      "sale_price": null,
      "sku_id": "2764421",
      "sponsored": false,
      "url": "https://www.sephora.com/product/mac-cosmetics-m-a-cximal-silky-matte-lipstick-P510799?skuId=2764421",
      "value_price": null
    }
  ],
  "query": "lipstick",
  "redirect": null,
  "related_searches": [
    "concealer"
  ],
  "total": 169
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].product_id` | The unique identifier for the Sephora product. |
| `products[].sku_id` | The unique identifier for the specific variant or shade shown in the search result. |
| `products[].list_price.display` | The formatted standard retail price or price range string in USD. |
| `products[].sale_price.min` | The minimum discounted price in USD, or null if the item is not on sale. |
| `products[].rating` | The average customer rating score out of 5. |
| `products[].review_count` | The total number of customer reviews for the product. |
| `categories[].product_count` | The number of matching products categorized under this facet. |
| `next_page` | The integer for the next page of results, or null when on the final page. |
| `related_searches[]` | A recommended related keyword string. |

### Notes

- Paginate through result sets by passing the integer from `next_page` into the `page` request parameter.
- Brand and category queries may automatically follow Sephora category redirects, reflected in the `redirect` field.
- Pass `product_id` into [sephora/get-product](get-product.md) to view all shade variants, full ingredient lists, and store availability.
- Data comes from Sephora and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sephora/search-products.json`](../../../catalog/models/sephora/search-products.json) · Store page: https://www.sandbase.ai/model/sephora/search-products
