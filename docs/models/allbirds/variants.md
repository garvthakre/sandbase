# Allbirds Variants API: pricing, parameters and code examples

`allbirds/variants` · data API · Allbirds · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/allbirds.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=allbirds%2Fvariants#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare published sizes, SKUs, color labels and size-level prices and stock for one product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=allbirds%2Fvariants#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=allbirds%2Fvariants#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "allbirds/variants", "url": "https://www.allbirds.com/products/mens-dasher-nz-blizzard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('allbirds/variants', {'url': 'https://www.allbirds.com/products/mens-dasher-nz-blizzard'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("allbirds/variants", {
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
	result, err := c.Run(ctx, "allbirds/variants", sandbase.Params{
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

Same call via the path form: `POST /v1/api/allbirds/variants` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Pattern: ^https://www\.allbirds\.com/products/[a-z0-9-]+$.  |

## Details

This API retrieves variant-level details for a specific Allbirds product, including sizes, unique SKUs, color names, and stock status. It requires a valid Allbirds product URL matching the standard path format. The response provides an array of item variants along with pricing amounts and currency codes.

### Use cases

- Check real-time stock availability across individual shoe sizes for a given product.
- Map product SKUs to specific size and color configurations for inventory management.
- Track price changes across different variants and sizes of a single shoe model.
- Extract direct URLs for purchasing specific sizes of an Allbirds item.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/allbirds/variants" \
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
  "observed_at_ms": 1798477531943,
  "records": [
    {
      "color": "Men's Dasher NZ - Blizzard (Blizzard Sole)",
      "name": "Men's Dasher NZ - Blizzard (Blizzard Sole) - Size 8",
      "offer": {
        "amount": 112,
        "available": true,
        "currency": "USD",
        "shipping_included": null,
        "tax_basis": "unknown"
      },
      "size": "8",
      "sku": "A12445M080",
      "url": "https://www.allbirds.com/products/mens-dasher-nz-blizzard?size=8"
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
| `records[].sku` | The unique stock keeping unit identifier assigned to the specific product variant. |
| `records[].size` | The size string published for this variant, such as '8' or '8.5'. |
| `records[].color` | The full label describing the product's color and sole style. |
| `records[].name` | The full display title of the variant, incorporating the model, colorway, and size. |
| `records[].offer.amount` | The numeric price of the variant in the currency specified. |
| `records[].offer.available` | A boolean indicating whether the variant is currently in stock. |
| `records[].offer.currency` | The ISO currency code for the offer price, such as 'USD'. |
| `records[].url` | The direct product URL with query parameters set for the specific size selection. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the product variant data was extracted. |

### Notes

- The input `url` must strictly match the regex pattern `^https://www\.allbirds\.com/products/[a-z0-9-]+$`.
- Data reflects the US storefront only; tax and shipping inclusion are marked as unknown or null.
- For general product-level metadata instead of individual size variants, consider using [allbirds/product](product.md) or [allbirds/details](details.md).
- Data comes from Allbirds and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/allbirds/variants.json`](../../../catalog/models/allbirds/variants.json) · Store page: https://www.sandbase.ai/model/allbirds/variants
