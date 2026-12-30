# Quince Product API: pricing, parameters and code examples

`quince/product` · data API · Quince · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quince.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quince%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check a Quince item's price, size or colour availability, materials or return policy, for a handle from `search` or a quince.com / onequince.com product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quince%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quince%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quince/product", "handle": "women/cashmere/cashmere-crewneck-sweater"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quince/product', {'handle': 'women/cashmere/cashmere-crewneck-sweater'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quince/product", {
  "handle": "women/cashmere/cashmere-crewneck-sweater"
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
	result, err := c.Run(ctx, "quince/product", sandbase.Params{
		"handle": "women/cashmere/cashmere-crewneck-sweater",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quince/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.quince.com (or onequince.com) product URL; colour/size query parameters are ignored.  |
| `handle` | string |  | Product path, e.g. `women/cashmere/cashmere-crewneck-sweater`. Give either this or `url`.  |

## Details

This API returns product details for a single item on Quince, including descriptions, materials, care instructions, rating metrics, and shipping and return terms. It also lists every size and color variant along with its price, stock status, and available inventory. Provide either a Quince product handle or a full product page URL.

### Use cases

- Check stock availability and quantities for specific size and color variants.
- Extract material composition, care instructions, and fit details for catalog ingestion.
- Compare Quince prices against listed traditional retail benchmark prices.
- Verify return window terms and estimated shipping transit days for an item.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quince/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"handle": "women/cashmere/cashmere-crewneck-sweater"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `handle` | string | No | Product path, e.g. `women/cashmere/cashmere-crewneck-sweater`. Give either this or `url`. |
| `url` | string | No | A www.quince.com (or onequince.com) product URL; colour/size query parameters are ignored. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "Quince",
  "breadcrumbs": [
    "Women"
  ],
  "care": "Hand wash cold. Lay flat to dry. Iron at low temperature if needed. Do not bleach.",
  "collection": "Mongolian Cashmere",
  "description": "An icon for every season, now made for layering into fall. Our signature crew is spun from upgraded, pill-resistant cashmere that’s smooth, durable, and sust...",
  "details": [
    "Crafted from 100% Grade-A Mongolian cashmere"
  ],
  "gender": "female",
  "handle": "women/cashmere/cashmere-crewneck-sweater",
  "image": "https://images.quince.com/4lk7XG59Qoz6P0xDCnI3pr/719316c0dcfb3456e304c17c10f0239b/W-HKT-3-VARRED-01_EDITED.jpg",
  "in_stock": true,
  "materials": [
    "Cashmere"
  ],
  "observed_at_ms": 1798477416532,
  "options": [
    {
      "key": "color",
      "name": "Color",
      "values": [
        "Varsity Red"
      ]
    }
  ],
  "price": {
    "currency": "USD",
    "max": 55,
    "min": 50
  },
  "product_id": "76",
  "rating": 4.84,
  "returns": {
    "country": "US",
    "days": 365,
    "free": true,
    "method": "ReturnByMail",
    "restocking_fee": false,
    "returnable": true
  },
  "review_count": 52425,
  "shipping": {
    "country": "US",
    "currency": "USD",
    "free": true,
    "handling_days": {
      "max": 2,
      "min": 1
    },
    "rate": 0,
    "transit_days": {
      "max": 7,
      "min": 1
    }
  },
  "size_and_fit": [
    "Model is 5'7\" and wearing a size small in oatmeal, and black"
  ],
  "title": "Mongolian Cashmere Crewneck Sweater",
  "traditional_retail_price": {
    "max": 148,
    "min": 148
  },
  "url": "https://www.quince.com/women/cashmere/cashmere-crewneck-sweater",
  "variants": [
    {
      "availability": "in_stock",
      "available_quantity": 50,
      "color": "Ivory",
      "image": "https://images.quince.com/1shg4ZEEUZ0KBz0DEzmvFV/e0b8af0b3a14eda0e480f6b8c3fd3d5e/W-SWT-135-IVRY_1298_EDITED_COPY.jpg",
      "in_stock": true,
      "inventory_type": "NORMAL",
      "options": [
        {
          "name": "Color",
          "value": "Ivory"
        }
      ],
      "preorder_ships_on": null,
      "price": 50,
      "size": "XS",
      "sku": "LB19745",
      "traditional_retail_price": 148,
      "url": "https://www.quince.com/women/cashmere/cashmere-crewneck-sweater?color=ivory&size=xs",
      "variant_id": "31950817099887"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `handle` | Product path slug on Quince. |
| `price.min` | Lowest current selling price among available variants, in USD. |
| `traditional_retail_price.max` | Highest estimated traditional retail benchmark price, in USD. |
| `returns.days` | Allowed return window duration in days. |
| `shipping.transit_days.max` | Upper bound of standard shipping transit time in days. |
| `variants[].sku` | Unique stock-keeping unit identifier for the variant. |
| `variants[].available_quantity` | Number of units currently in stock for the specific variant. |
| `variants[].preorder_ships_on` | Expected ship date for pre-order items, or null if the item is in standard stock. |
| `observed_at_ms` | Unix timestamp in milliseconds when the product page data was retrieved. |

### Notes

- Provide either `handle` (e.g., `women/cashmere/cashmere-crewneck-sweater`) or `url`; any size or color parameters inside `url` are ignored.
- Handles and product URLs can be retrieved using [quince/search](search.md).
- Each variant entry includes specific size, color, inventory type, and whether it requires pre-order.
- Data comes from Quince and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quince/product.json`](../../../catalog/models/quince/product.json) · Store page: https://www.sandbase.ai/model/quince/product
