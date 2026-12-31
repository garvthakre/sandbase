# Micro Center US Product Details API: pricing, parameters and code examples

`microcenter/get-product` · data API · Micro Center US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/micro-center-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=microcenter%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One known product id (from search results, a SKU lookup or a microcenter.com/product/ URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=microcenter%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=microcenter%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "microcenter/get-product", "product_id": "692369", "store_id": "101"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('microcenter/get-product', {'product_id': '692369', 'store_id': '101'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("microcenter/get-product", {
  "product_id": "692369",
  "store_id": "101"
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
	result, err := c.Run(ctx, "microcenter/get-product", sandbase.Params{
		"product_id": "692369",
		"store_id": "101",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/microcenter/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A microcenter.com/product/{id}/{slug} URL; alternative to product_id.  |
| `store_id` | string |  | 3-digit store number; default 029 (Shippable Items). Pattern: ^[0-9]{3}$.  |
| `product_id` | string |  | Numeric product id from /product/{id}/..., search results or a SKU lookup. Pattern: ^[0-9]{1,8}$.  |

## Details

The Micro Center US Get Product API returns complete product specifications, pricing, stock levels, and store availability for a specific item at a chosen store location. Requests require either a numeric product ID or a Micro Center product URL, along with an optional store ID. If omitted, the store ID defaults to the shippable inventory store.

### Use cases

- Checking local in-store inventory and purchase eligibility for hardware at a specific branch.
- Monitoring price changes and active stock availability for high-demand computer components.
- Extracting technical specifications and model identifiers such as UPC, MPN, and SKU.
- Gathering customer review ratings, review counts, and product image links for catalog pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/microcenter/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "692369", "store_id": "101"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | No | Numeric product id from /product/{id}/..., search results or a SKU lookup. Pattern: ^[0-9]{1,8}$. |
| `store_id` | string | No | 3-digit store number; default 029 (Shippable Items). Pattern: ^[0-9]{3}$. |
| `url` | string | No | A microcenter.com/product/{id}/{slug} URL; alternative to product_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": "OutOfStock",
  "availability_code": "Available for In-Store Pickup Only.",
  "brand": "Zotac",
  "category": "Graphics Cards",
  "category_path": [
    "Computer Parts"
  ],
  "condition": "NewCondition",
  "currency": "USD",
  "description": "NVIDIA GeForce RTX 5070 SOLID Triple Fan 12GB GDDR7 PCIe 5.0 Graphics Card",
  "images": [
    "https://productimages.microcenter.com/0692369_829093.jpg"
  ],
  "in_stock": false,
  "inventory_count": null,
  "inventory_message": "SOLD OUT",
  "key_features": [
    "12GB GDDR7 192-bit Memory"
  ],
  "max_web_order_qty": 1,
  "member_savings": null,
  "mpn": "ZT-B50700D-10P",
  "name": "Zotac NVIDIA GeForce RTX 5070 SOLID Triple Fan 12GB GDDR7 PCIe 5.0 Graphics Card",
  "observed_at_ms": 1798477194616,
  "price": 999.99,
  "product_id": "692369",
  "rating": 4.8197,
  "review_count": 61,
  "shipping_message": "Shipping Not Available",
  "sku": "829093",
  "specs": [
    {
      "group": "Product Information",
      "name": "SKU",
      "value": "829093"
    }
  ],
  "store": {
    "name": "Tustin",
    "store_id": "101",
    "url": "https://www.microcenter.com/site/stores/tustin.aspx"
  },
  "store_id": "101",
  "upc": "810012085502",
  "url": "https://www.microcenter.com/product/692369/zotac-nvidia-geforce-rtx-5070-solid-triple-fan-12gb-gddr7-pcie-50-graphics-card"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique 1- to 8-digit identifier for the item as a string. |
| `in_stock` | A boolean indicating whether the item is currently available to purchase at the specified store. |
| `price` | The active selling price for the product in USD as a floating-point number. |
| `inventory_message` | Human-readable status text indicating store stock conditions, such as 'SOLD OUT'. |
| `store.store_id` | The 3-digit store identifier corresponding to the location evaluated for price and stock. |
| `images[]` | A list of absolute URLs pointing to product images and thumbnails. |
| `specs[].name` | The technical specification property name, such as 'SKU' or 'Mfr Part#'. |
| `specs[].value` | The value corresponding to the specification field. |
| `rating` | The average customer review score on a 5-point scale. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the product data was captured. |

### Notes

- Supply either `product_id` (1–8 digits) or a canonical `url`; passing both is not required.
- The `store_id` parameter expects a 3-digit string (e.g., '101') and defaults to '029' for Shippable Items if omitted; see [microcenter/list-stores](list-stores.md) to find store IDs.
- If you only have a Micro Center catalog SKU instead of a product ID, locate the item first using [microcenter/lookup-by-sku](lookup-by-sku.md).
- Field `inventory_count` may return `null` when exact unit numbers are not exposed or the item is out of stock.
- Data comes from Micro Center US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/microcenter/get-product.json`](../../../catalog/models/microcenter/get-product.json) · Store page: https://www.sandbase.ai/model/microcenter/get-product
