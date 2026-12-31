# Adafruit Open Hardware Catalog Product Details API: pricing, parameters and code examples

`adafruit/get-product` · data API · Adafruit Open Hardware Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/adafruit-open-hardware-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adafruit%2Fget-product#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Inspecting full technical specs, stock availability, manufacturer part number, or volume discount pricing for a known Adafruit product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adafruit%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adafruit%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adafruit/get-product", "product_id": "5300"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adafruit/get-product', {'product_id': '5300'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adafruit/get-product", {
  "product_id": "5300"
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
	result, err := c.Run(ctx, "adafruit/get-product", sandbase.Params{
		"product_id": "5300",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adafruit/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full Adafruit product URL (e.g. https://www.adafruit.com/product/5300).  |
| `product_id` | string |  | Numeric Adafruit product ID (e.g. 5300).  |

## Details

This API returns comprehensive metadata for a specific Adafruit product, including inventory levels, volume pricing tiers, trade compliance codes, and physical specifications. It requires either a numeric product ID or a full Adafruit product URL as input.

### Use cases

- Verify live inventory availability and stock counts before placing purchase orders.
- Retrieve Harmonized Tariff Schedule codes and country of origin for international customs compliance.
- Calculate item unit costs at different bulk order volumes using tiered pricing structures.
- Populate internal ERP or catalog systems with manufacturer part numbers, weights, and descriptions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adafruit/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "5300"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | No | Numeric Adafruit product ID (e.g. 5300). |
| `url` | string | No | Full Adafruit product URL (e.g. https://www.adafruit.com/product/5300). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country_of_origin": "US",
  "currency": "USD",
  "date_added": "2023-05-31 15:57:18",
  "description_text": "We've got a new machine here at Adafruit, it can uncover your deepest desires. Don't believe me? I'll turn it on right now to prove it to you! What, you want...",
  "discontinue_status": "None",
  "discount_pricing": [
    {
      "discounted_percent": 0,
      "discounted_price": 24.95,
      "min_qty": 1,
      "qty_label": "1-9"
    }
  ],
  "hts_code": "8542.31.0000",
  "image_url": "https://cdn-shop.adafruit.com/640x480/5300-06.jpg",
  "in_stock": true,
  "manufacturer": "Adafruit",
  "master_category_id": "946",
  "mpn": "ADA5300",
  "name": "Adafruit ESP32-S2 TFT Feather - 4MB Flash, 2MB PSRAM, STEMMA QT",
  "price": 24.95,
  "product_id": "5300",
  "rohs_compliant": true,
  "shipping_weight_grams": 9.1,
  "source_url": "https://www.adafruit.com/api/product/5300",
  "stock": 15,
  "url": "https://www.adafruit.com/product/5300"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | Numeric identifier for the product as a string. |
| `mpn` | Manufacturer part number assigned by Adafruit. |
| `stock` | Current integer quantity of items available in inventory. |
| `in_stock` | Boolean flag indicating whether the item is currently available for purchase. |
| `discount_pricing[].min_qty` | Minimum unit quantity required to activate the associated discounted price tier. |
| `discount_pricing[].discounted_price` | Unit price applied when purchasing at or above the tier's minimum quantity. |
| `hts_code` | Harmonized Tariff Schedule classification code for customs. |
| `country_of_origin` | Two-letter country code representing where the item was manufactured. |
| `shipping_weight_grams` | Total shipping weight of the packaged product measured in grams. |
| `discontinue_status` | Lifecycle status indicating if the item has been retired or discontinued. |

### Notes

- Pass either a numeric product_id or a full product URL in the request body.
- If you do not know the product ID, locate it using [adafruit/search-products](search-products.md).
- Use the returned master_category_id with [adafruit/get-category](get-category.md) to inspect the parent category taxonomy.
- Data comes from Adafruit Open Hardware Catalog and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adafruit/get-product.json`](../../../catalog/models/adafruit/get-product.json) · Store page: https://www.sandbase.ai/model/adafruit/get-product
