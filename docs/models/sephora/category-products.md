# Sephora Category Products API: pricing, parameters and code examples

`sephora/category-products` · data API · Sephora · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sephora.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sephora%2Fcategory-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse a Sephora category by id from `search_products` categories or a previous listing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sephora%2Fcategory-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sephora%2Fcategory-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sephora/category-products", "category_id": "cat60049"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sephora/category-products', {'category_id': 'cat60049'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sephora/category-products", {
  "category_id": "cat60049"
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
	result, err := c.Run(ctx, "sephora/category-products", sandbase.Params{
		"category_id": "cat60049",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sephora/category-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `sort` | string |  | Sort.  |
| `page_size` | number |  | Page size.  |
| `category_id` | string | yes | Sephora category id, e.g. `cat60049` (Lipstick). Pattern: ^[cC][aA][tT][0-9]{1,13}$.  |

## Details

This API retrieves a paginated list of products from a specific Sephora category alongside the category breadcrumb hierarchy. It requires a Sephora category identifier, such as `cat60049`, and accepts optional pagination and sorting parameters. Each item includes pricing ranges, customer ratings, product flags, and associated SKU IDs.

### Use cases

- Display category-specific product catalogs with active price ranges and ratings.
- Construct category navigation breadcrumbs using the returned hierarchical tree.
- Monitor best-selling or newly released products within a given beauty segment.
- Retrieve product IDs and SKU IDs to feed into detailed product lookups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sephora/category-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_id": "cat60049"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | string | Yes | Sephora category id, e.g. `cat60049` (Lipstick). Pattern: ^[cC][aA][tT][0-9]{1,13}$. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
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
      "product_count": null,
      "url": "https://www.sephora.com/shop/makeup-cosmetics"
    }
  ],
  "category_id": "cat60049",
  "category_name": "Lipstick",
  "next_page": 2,
  "observed_at_ms": 1798474375203,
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
  "related_searches": [],
  "total": 158
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_id` | The unique Sephora category identifier requested, matching the pattern `cat` followed by digits. |
| `categories[].level` | Zero-indexed integer representing the category's depth in the taxonomy hierarchy. |
| `total` | The total number of products available within the requested category. |
| `next_page` | The page index to query next, or null if there are no subsequent pages. |
| `products[].product_id` | The Sephora product identifier, prefixed with `P`. |
| `products[].list_price.display` | The formatted list price string in USD, displaying either an exact price or a price range. |
| `products[].rating` | The average customer review rating on a scale from 1 to 5. |
| `products[].is_bestseller` | Boolean flag indicating whether the item is designated as a bestseller by Sephora. |
| `products[].more_colors` | The count of additional color or shade variants available for the product. |

### Notes

- Category identifiers must follow the pattern `^[cC][aA][tT][0-9]{1,13}$` (for example, `cat60049`), which can be obtained via [sephora/search-products](search-products.md).
- Pagination is controlled using `page` and `page_size`, with the `next_page` field indicating the following page index.
- Detailed SKU and ingredient information for any returned `products[].product_id` can be retrieved using [sephora/get-product](get-product.md).
- Data comes from Sephora and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sephora/category-products.json`](../../../catalog/models/sephora/category-products.json) · Store page: https://www.sandbase.ai/model/sephora/category-products
