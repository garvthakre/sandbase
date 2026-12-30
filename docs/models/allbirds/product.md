# Allbirds Product API: pricing, parameters and code examples

`allbirds/product` · data API · Allbirds · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/allbirds.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=allbirds%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the canonical product profile and source-labelled offer currency; stock is a source snapshot.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=allbirds%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=allbirds%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "allbirds/product", "url": "https://www.allbirds.com/products/mens-dasher-nz-blizzard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('allbirds/product', {'url': 'https://www.allbirds.com/products/mens-dasher-nz-blizzard'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("allbirds/product", {
  "url": "https://www.allbirds.com/products/mens-dasher-nz-blizzard"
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
	result, err := c.Run(ctx, "allbirds/product", sandbase.Params{
		"url": "https://www.allbirds.com/products/mens-dasher-nz-blizzard",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/allbirds/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Pattern: ^https://www\.allbirds\.com/products/[a-z0-9-]+$.  |

## Details

The Allbirds Product API retrieves canonical product metadata and current purchase offers for a specific item page. It requires a direct Allbirds product URL matching the US storefront path pattern. The returned payload includes product descriptions, group identifiers, pricing, currency, and a snapshot of current stock availability.

### Use cases

- Tracking price adjustments and inventory availability for individual Allbirds footwear and apparel items.
- Ingesting product descriptions and group IDs into an external e-commerce catalog database.
- Verifying currency and base pricing against competitor footwear offerings.
- Validating product active status by checking whether canonical URLs return valid records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/allbirds/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.allbirds.com/products/mens-dasher-nz-blizzard"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Pattern: ^https://www\.allbirds\.com/products/[a-z0-9-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": true,
  "next_page": null,
  "observed_at_ms": 1798477528958,
  "records": [
    {
      "brand": "Allbirds",
      "description": "A new take on our fan-favorite Dasher, made for busy days and spontaneous plans. Lightweight, breathable comfort keeps you cool as you move, with added heel ...",
      "group_id": "MENS_DASHER_NZ",
      "name": "Men's Dasher NZ",
      "offer": {
        "amount": 112,
        "available": true,
        "currency": "USD",
        "shipping_included": null,
        "tax_basis": "unknown"
      }
    }
  ],
  "source_url": "https://www.allbirds.com/products/mens-dasher-nz-blizzard",
  "warnings": [
    "US storefront only. Discovery omits unlabelled prices; product offers retain explicit source currency. Tax and shipping basis are unknown. Stock is a source ..."
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the data was captured. |
| `records[].brand` | Brand name associated with the product. |
| `records[].name` | The canonical product title displayed on the storefront. |
| `records[].group_id` | Internal identifier representing the product family or model group. |
| `records[].description` | The product summary text describing materials, design, and features. |
| `records[].offer.amount` | The numerical price listed for the product offer. |
| `records[].offer.currency` | The three-letter currency code for the offer price, such as USD. |
| `records[].offer.available` | Boolean indicator showing if the product offer is currently in stock. |
| `source_url` | The product webpage URL supplied in the request. |

### Notes

- The input `url` must be a valid Allbirds US product link matching the regex `^https://www\.allbirds\.com/products/[a-z0-9-]+$`.
- Stock availability and pricing represent a point-in-time snapshot, and tax or shipping inclusions are marked unknown by the source storefront.
- For multi-item catalog discovery or SKU-level breakdown, see [allbirds/collections](collections.md) and [allbirds/variants](variants.md).
- Data comes from Allbirds and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/allbirds/product.json`](../../../catalog/models/allbirds/product.json) · Store page: https://www.sandbase.ai/model/allbirds/product
