# Apple Store Product Search API: pricing, parameters and code examples

`apple/product-search` · data API · Apple Store · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-store.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apple%2Fproduct-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Going from a product name to the part numbers product_availability takes, or listing the configurations of a current Apple product in the US store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apple%2Fproduct-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apple%2Fproduct-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apple/product-search", "product": "iphone duo"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apple/product-search', {'product': 'iphone duo'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apple/product-search", {
  "product": "iphone duo"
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
	result, err := c.Run(ctx, "apple/product-search", sandbase.Params{
		"product": "iphone duo",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apple/product-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `carrier` | string |  | iPhone carrier variant to keep. Apple sells each iPhone configuration under a different part number per carrier; unlocked (default) is the SIM-free one. Ignored for products without carrier variants.  |
| `product` | string | yes | What to look up: a product name ("iPhone Duo", "iphone 18 pro max 256gb black", "ipad air 13 inch", "apple watch ultra"), a US buy-page URL (https://www.apple.com/shop/buy-iphone/iphone-duo, optionally with a…  |

## Details

This API resolves Apple product names, store URLs, or part numbers into official US Apple Store part numbers and configuration attributes. It returns variant specifications including color, storage, carrier, buyable status, and list prices in USD. Queries require a product identifier string and accept an optional carrier filter for iPhone models.

### Use cases

- Find the specific part numbers required to query stock levels in [apple/product-availability](product-availability.md).
- List all available storage, color, and model configurations for a current Apple device family.
- Retrieve current US retail prices for hardware variants across current iPhone, iPad, Mac, and Apple Watch lines.
- Resolve an Apple Store buy-page URL to its structured product attributes and part number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apple/product-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product": "iphone duo"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `carrier` | string | No | iPhone carrier variant to keep. Apple sells each iPhone configuration under a different part number per carrier; unlocked (default) is the SIM-free one. Ignored for products without carrier variants. |
| `product` | string | Yes | What to look up: a product name ("iPhone Duo", "iphone 18 pro max 256gb black", "ipad air 13 inch", "apple watch ultra"), a US buy-page URL (https://www.apple.com/shop/buy-iphone/iphone-duo, optionally with a configuration segment), an apple.com/shop/product URL, or a part number such as MK1F4LL/A. Words after the family name narrow by model, color and storage. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "family": {
    "line": "iphone",
    "slug": "iphone-duo",
    "url": "https://www.apple.com/shop/buy-iphone/iphone-duo"
  },
  "observed_at_ms": 1798473951115,
  "product": "iphone duo",
  "total_variants": 8,
  "truncated": false,
  "unmatched_terms": [],
  "variants": [
    {
      "attributes": {
        "color": "Night Sky",
        "storage": "256GB"
      },
      "buyable": true,
      "carrier": "unlocked",
      "color": "Night Sky",
      "model": null,
      "name": "iPhone Duo 256GB Night Sky",
      "part_number": "MK1F4LL/A",
      "price_usd": 1999,
      "storage": "256GB",
      "url": "https://www.apple.com/shop/buy-iphone/iphone-duo/7.6-inch-display-256gb-night-sky-unlocked"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `family.slug` | Identifier slug for the product family used in Apple Store URLs. |
| `total_variants` | Total count of hardware configurations matching the search criteria. |
| `unmatched_terms` | List of words from the input query that did not match any catalog attributes or family names. |
| `variants[].name` | Full descriptive product title as listed on the US Apple Store. |
| `variants[].part_number` | Apple part number identifying the specific configuration (for example, MK1F4LL/A). |
| `variants[].price_usd` | Standard retail price in US dollars as an integer. |
| `variants[].buyable` | Boolean indicating if the variant is currently available to purchase online. |
| `variants[].attributes` | Key-value dictionary containing variant-specific traits like color, storage, and display size. |

### Notes

- The product parameter accepts natural language names, US buy-page URLs, or specific part numbers.
- For iPhone models, carrier configurations default to unlocked unless filtered using the carrier parameter.
- Part numbers returned in the variants list can be supplied directly to [apple/product-availability](product-availability.md) or [apple/store-pickup-availability](store-pickup-availability.md).
- Data comes from Apple Store and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apple/product-search.json`](../../../catalog/models/apple/product-search.json) · Store page: https://www.sandbase.ai/model/apple/product-search
