# Logitech Hardware Catalog Product Details API: pricing, parameters and code examples

`logitech/get-product` · data API · Logitech Hardware Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/logitech-hardware-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=logitech%2Fget-product#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Extracting price, stock availability, SKU/product ID, category, keywords, rating, and images for a Logitech product page or slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=logitech%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=logitech%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "logitech/get-product", "slug": "mx-mechanical"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('logitech/get-product', {'slug': 'mx-mechanical'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("logitech/get-product", {
  "slug": "mx-mechanical"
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
	result, err := c.Run(ctx, "logitech/get-product", sandbase.Params{
		"slug": "mx-mechanical",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/logitech/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full Logitech product URL on logitech.com.  |
| `slug` | string |  | Logitech product slug (e.g. mx-master-3s or mx-master-3s.910-006556).  |

## Details

This API retrieves structured product information, pricing ranges, inventory availability, customer ratings, and image links for Logitech hardware items. Requests require either a valid product slug or a full logitech.com product URL.

### Use cases

- Checking current stock status and retail price ranges for specific Logitech hardware models.
- Syncing official product names, categories, and image assets into an external hardware inventory.
- Tracking customer sentiment and aggregate review scores across various device lines.
- Resolving Logitech product slugs to direct store URLs and category classifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/logitech/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "mx-mechanical"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Logitech product slug (e.g. mx-master-3s or mx-master-3s.910-006556). |
| `url` | string | No | Full Logitech product URL on logitech.com. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": "InStock",
  "brand": "Logitech",
  "category": "keyboards",
  "high_price": 179.99,
  "images": [
    "https://resource.logitech.com/c_fill,q_auto,f_auto,dpr_1.0/d_transparent.gif/content/dam/logitech/en/products/keyboards/mx-mechanical/migration-assets-for-de..."
  ],
  "keywords": "wireless keyboard, mechanical keyboard",
  "low_price": 179.99,
  "name": "MX Mechanical",
  "price_currency": "USD",
  "product_id": "mx-mechanical",
  "rating_value": 4.2639,
  "review_count": 720,
  "url": "https://www.logitech.com/en-us/shop/p/mx-mechanical"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `availability` | Current stock availability status, such as InStock. |
| `brand` | Hardware manufacturer name. |
| `category` | Primary product catalog category, such as keyboards. |
| `low_price` | Lowest retail price recorded for the item in the specified currency. |
| `high_price` | Highest retail price recorded for the item across configurations in the specified currency. |
| `price_currency` | Three-letter ISO currency code used for pricing fields, such as USD. |
| `images[]` | List of URLs pointing to hosted product photographs. |
| `rating_value` | Average customer review score, typically on a scale from 1 to 5. |
| `review_count` | Total count of user reviews submitted for the product. |
| `product_id` | Logitech product identifier or slug string. |

### Notes

- You can supply either a product slug (such as mx-mechanical or mx-master-3s.910-006556) or a complete logitech.com product URL.
- If a product has multiple variants or SKUs under the same slug, low_price and high_price indicate the pricing bounds across those options.
- To find product slugs, search the catalog with [logitech/search-catalog](search-catalog.md) or list items in a department via [logitech/list-category-products](list-category-products.md).
- Data comes from Logitech Hardware Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/logitech/get-product.json`](../../../catalog/models/logitech/get-product.json) · Store page: https://www.sandbase.ai/model/logitech/get-product
