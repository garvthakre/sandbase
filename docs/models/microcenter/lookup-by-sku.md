# Micro Center US SKU Price and Stock API: pricing, parameters and code examples

`microcenter/lookup-by-sku` · data API · Micro Center US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/micro-center-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=microcenter%2Flookup-by-sku#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You know the 6-digit SKU and need the current price/stock at a specific store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=microcenter%2Flookup-by-sku#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=microcenter%2Flookup-by-sku#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "microcenter/lookup-by-sku", "sku": "829093"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('microcenter/lookup-by-sku', {'sku': '829093'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("microcenter/lookup-by-sku", {
  "sku": "829093"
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
	result, err := c.Run(ctx, "microcenter/lookup-by-sku", sandbase.Params{
		"sku": "829093",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/microcenter/lookup-by-sku` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sku` | string | yes | 6-digit Micro Center SKU. Pattern: ^[0-9]{6}$.  |
| `store_id` | string |  | 3-digit store number; default 029 (Shippable Items). Pattern: ^[0-9]{3}$.  |

## Details

This API retrieves current price, stock availability, and basic catalog details for a single Micro Center item at a specified store. It requires a 6-digit SKU and optionally accepts a 3-digit store identifier, defaulting to online shippable inventory. Discontinued items still resolve, returning the store's current stock status such as no longer carried.

### Use cases

- Check live pricing and stock availability for a specific hardware component at a local store.
- Calculate the total cost and stock coverage for a PC parts list at a designated store location.
- Verify whether an item is restricted to in-store pickup or eligible for shipping.
- Detect whether a tracked SKU has been marked as discontinued or out of stock.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/microcenter/lookup-by-sku" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sku": "829093"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `sku` | string | Yes | 6-digit Micro Center SKU. Pattern: ^[0-9]{6}$. |
| `store_id` | string | No | 3-digit store number; default 029 (Shippable Items). Pattern: ^[0-9]{3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability_message": "Available for In-Store Pickup Only.",
  "brand": "Zotac",
  "category": "Graphics Cards",
  "currency": "USD",
  "image_url": "https://productimages.microcenter.com/0692369_829093.jpg",
  "in_stock": false,
  "inventory_count": null,
  "member_savings": null,
  "name": "NVIDIA GeForce RTX 5070 SOLID Triple Fan 12GB GDDR7 PCIe 5.0 Graphics Card",
  "observed_at_ms": 1798474046214,
  "price": 999.99,
  "product_id": "692369",
  "purchase_restriction": "In Store Only",
  "search_url": "https://www.microcenter.com/search/search_results.aspx?Ntt=829093&storeid=029&myStore=false",
  "sku": "829093",
  "store_id": "029",
  "store_name": null,
  "url": "https://www.microcenter.com/product/692369/zotac-nvidia-geforce-rtx-5070-solid-triple-fan-12gb-gddr7-pcie-50-graphics-card"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sku` | The 6-digit Micro Center SKU requested. |
| `store_id` | The 3-digit store code used for the lookup. |
| `price` | The current displayed price for the item, formatted as a decimal number in USD. |
| `in_stock` | Boolean indicating whether the item is currently in stock at the target store. |
| `inventory_count` | The exact quantity of units available in inventory, or null if unlisted or out of stock. |
| `availability_message` | Store fulfillment status text, such as pickup availability or discontinued notices. |
| `purchase_restriction` | Sales channel restriction applied to the product, such as In Store Only, or null if unrestricted. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the item status was captured. |
| `url` | Full web address for the product page on microcenter.com. |

### Notes

- The `sku` parameter requires a 6-digit numeric string, and `store_id` defaults to `029` (shippable inventory) if omitted.
- Use [microcenter/list-stores](list-stores.md) to find valid 3-digit `store_id` codes.
- SKUs that a store no longer carries will still return a response with `in_stock` set to `false` and relevant stock notices in `availability_message`.
- This endpoint focuses on store-level pricing and availability; use [microcenter/get-product](get-product.md) for full technical specifications and reviews.
- Data comes from Micro Center US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/microcenter/lookup-by-sku.json`](../../../catalog/models/microcenter/lookup-by-sku.json) · Store page: https://www.sandbase.ai/model/microcenter/lookup-by-sku
