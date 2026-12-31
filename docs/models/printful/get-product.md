# Printful Print-on-Demand Catalog Product Details API: pricing, parameters and code examples

`printful/get-product` · data API · Printful Print-on-Demand Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printful-print-on-demand-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printful%2Fget-product#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving SKU variants, base fulfillment pricing, stock availability, and print techniques for a Printful product ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printful%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printful%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printful/get-product", "product_id": 71}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printful/get-product', {'product_id': 71})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printful/get-product", {
  "product_id": 71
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
	result, err := c.Run(ctx, "printful/get-product", sandbase.Params{
		"product_id": 71,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printful/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `size` | string |  | Optional case-insensitive size filter on variants.  |
| `color` | string |  | Optional case-insensitive color filter on variants.  |
| `product_id` | number | yes | Printful catalog product ID (e.g. 71 for Bella + Canvas 3001).  |
| `in_stock_only` | boolean |  | When true, return only in-stock variants.  |
| `variant_limit` | number |  | Maximum variants to return (default 50).  |

## Details

Returns catalog product details, supported printing techniques, and individual variant data for a specified Printful product ID. You must provide a product_id, with optional parameters to filter variants by color, size, and stock availability.

### Use cases

- Look up base fulfillment prices and size options for a specific garment.
- Check variant stock availability across regional fulfillment centers.
- Verify supported print techniques such as DTG or embroidery before submitting print files.
- Filter a product's variant list by color or size to sync specific SKUs to an online store.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printful/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 71}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `color` | string | No | Optional case-insensitive color filter on variants. |
| `in_stock_only` | boolean | No | When true, return only in-stock variants. |
| `product_id` | number | Yes | Printful catalog product ID (e.g. 71 for Bella + Canvas 3001). |
| `size` | string | No | Optional case-insensitive size filter on variants. |
| `variant_limit` | number | No | Maximum variants to return (default 50). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "Bella + Canvas",
  "currency": "USD",
  "description": "This t-shirt is everything you've dreamed of and more. It feels soft and lightweight, with the right amount of stretch. It's comfortable and flattering for a...",
  "id": 71,
  "image": "https://files.cdn.printful.com/o/upload/product-catalog-img/20/2079a3ee4cc472ad952fe16654f274cd_l",
  "is_discontinued": false,
  "main_category_id": 24,
  "max_price": 19.92,
  "min_price": 11.92,
  "model": "3001",
  "origin_country": "Nicaragua",
  "techniques": [
    "DTG"
  ],
  "title": "Unisex Staple T-Shirt | Bella + Canvas 3001",
  "type": "T-SHIRT",
  "type_name": "Bella + Canvas 3001 | Unisex Jersey Short Sleeve Tee",
  "url": "https://api.printful.com/products/71",
  "variant_count": 628,
  "variants": [
    {
      "availability_regions": [
        "CA"
      ],
      "color": "Aqua",
      "color_code": "#008db5",
      "id": 4025,
      "image": "https://files.cdn.printful.com/products/71/4021_1752236278.jpg",
      "in_stock": true,
      "name": "Bella + Canvas 3001 Unisex Short Sleeve Jersey T-Shirt with Tear Away Label (Aqua / 2XL)",
      "price": 13.92,
      "size": "2XL"
    }
  ],
  "variants_matched": 628,
  "variants_returned": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numerical identifier for the catalog product. |
| `techniques[]` | Printing and decoration methods supported by the product, such as DTG or EMBROIDERY. |
| `min_price` | The lowest base fulfillment price among all product variants in the designated currency. |
| `variants[].id` | The unique numerical identifier for an individual product variant. |
| `variants[].price` | The base fulfillment price for the specific variant in the specified currency. |
| `variants[].color_code` | Hexadecimal color code representing the variant color. |
| `variants[].in_stock` | Boolean indicating whether the variant is currently available for fulfillment. |
| `variants[].availability_regions[]` | Country or regional fulfillment center codes where the variant can be fulfilled. |
| `variants_returned` | The number of variants included in the current response array. |

### Notes

- By default, the endpoint returns up to 50 variants unless constrained by the variant_limit parameter.
- Set in_stock_only to true to exclude variants that cannot currently be fulfilled.
- Product IDs can be discovered using [printful/search-products](search-products.md).
- Data comes from Printful Print-on-Demand Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printful/get-product.json`](../../../catalog/models/printful/get-product.json) · Store page: https://www.sandbase.ai/model/printful/get-product
