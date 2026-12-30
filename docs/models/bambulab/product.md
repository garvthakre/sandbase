# Bambu Lab Product API: pricing, parameters and code examples

`bambulab/product` · data API · Bambu Lab · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bambu-lab.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bambulab%2Fproduct#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Checking the official price, stock, colours or bundle contents of a printer, filament or part.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bambulab%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bambulab%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bambulab/product", "handle": "front-housing-assembly-x1-series", "store": "us"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bambulab/product', {'handle': 'front-housing-assembly-x1-series', 'store': 'us'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bambulab/product", {
  "handle": "front-housing-assembly-x1-series",
  "store": "us"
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
	result, err := c.Run(ctx, "bambulab/product", sandbase.Params{
		"handle": "front-housing-assembly-x1-series",
		"store": "us",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bambulab/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A product address on us.store.bambulab.com or eu.store.bambulab.com, e.g. https://us.store.bambulab.com/products/p2s. Give it alone.  |
| `store` | string |  | us or eu, together with handle.  |
| `handle` | string |  | Last part of the product address, e.g. pla-basic-filament. Find it with list_products.  |

## Details

Returns product details, shipping terms, and all item variants from the official Bambu Lab US or EU online store. The endpoint requires either a full product URL alone, or a product handle accompanied by the target store code.

### Use cases

- Monitoring stock availability and restock dates for specific 3D printer spare parts.
- Tracking current and regular retail prices across the US and EU store regions.
- Verifying available color options and compatibility attributes for filament or accessories.
- Extracting per-item purchase limits and regional shipping rules for specific hardware.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bambulab/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"handle": "front-housing-assembly-x1-series", "store": "us"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `handle` | string | No | Last part of the product address, e.g. pla-basic-filament. Find it with list_products. |
| `store` | string | No | us or eu, together with handle. |
| `url` | string | No | A product address on us.store.bambulab.com or eu.store.bambulab.com, e.g. https://us.store.bambulab.com/products/p2s. Give it alone. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "details": [],
  "handle": "front-housing-assembly-x1-series",
  "linked_variant_id": null,
  "name": "Front Housing Assembly - X1 Series",
  "observed_at_ms": 1798477309959,
  "page_rendered_at": "2026-12-28T17:01:49.662Z",
  "price_notes": [],
  "product_id": "6945416249480",
  "requested_handle": "front-housing-assembly-x1-series",
  "shipping": "- Free shipping on orders over $59 (excludes Printers, AMS, and Smoke Purifier).\n- Free shipping on orders over $199 to remote areas including Alaska, Hawaii...",
  "store": "us",
  "url": "https://us.store.bambulab.com/products/front-housing-assembly-x1-series",
  "variant_count": 1,
  "variants": [
    {
      "availability": "in_stock",
      "availability_label": null,
      "bulk_prices": [],
      "color_codes": [],
      "currency": "USD",
      "expected_at_ms": null,
      "image": "https://store.bblcdn.com/s7/default/47e5dc056bd945528f459122568be479/2.png",
      "max_quantity": 400,
      "name": "X1 Series",
      "note": null,
      "offer": null,
      "options": [
        {
          "name": "Compatibility",
          "value": "X1 Series"
        }
      ],
      "price": 19.99,
      "regular_price": 19.99,
      "regular_price_label": "Typical Price",
      "store": "us",
      "url": "https://us.store.bambulab.com/products/front-housing-assembly-x1-series?id=40922405372040",
      "variant_id": "40922405372040"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The numeric identifier assigned to the product by the store platform, represented as a string. |
| `name` | The full title of the product as displayed on the storefront. |
| `currency` | The standard three-letter currency code used for pricing in the selected store, such as USD or EUR. |
| `shipping` | Plain text outlining regional delivery policies, free shipping thresholds, and product exclusions. |
| `variants[].variant_id` | The unique identifier string for a specific product option or configuration. |
| `variants[].availability` | The inventory state of the variant, such as in_stock or out_of_stock. |
| `variants[].price` | The active purchase price for the variant as a decimal number. |
| `variants[].regular_price` | The standard list price of the variant before discounts or promotions as a decimal number. |
| `variants[].max_quantity` | The maximum number of units allowed per order for this variant, or null if unconstrained. |
| `variants[].options[].name` | The category name of the variant option, such as Compatibility or Color. |

### Notes

- Requests must provide either the full product url on its own or both the handle and store parameters together.
- Only the US (us) and EU (eu) regional stores are supported; other regional domains such as UK, Canada, and Australia are not valid inputs.
- Product handles can be discovered using [bambulab/list-products](list-products.md).
- Data comes from Bambu Lab and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bambulab/product.json`](../../../catalog/models/bambulab/product.json) · Store page: https://www.sandbase.ai/model/bambulab/product
