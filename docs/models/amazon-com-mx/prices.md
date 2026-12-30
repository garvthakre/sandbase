# Amazon México Prices API: pricing, parameters and code examples

`amazon-com-mx/prices` · data API · Amazon México · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-m-xico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-mx%2Fprices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Monitor prices or stock for several known ASINs; use product for the full offer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Fprices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Fprices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-mx/prices", "asins": ["B0CFX3B9ZS", "B07R8YNPTN"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-mx/prices', {'asins': ['B0CFX3B9ZS', 'B07R8YNPTN']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-mx/prices", {
  "asins": [
    "B0CFX3B9ZS",
    "B07R8YNPTN"
  ]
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
	result, err := c.Run(ctx, "amazon-com-mx/prices", sandbase.Params{
		"asins": []any{"B0CFX3B9ZS", "B07R8YNPTN"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-mx/prices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `asins` | array | yes | 1 to 10 ASINs; duplicates are collapsed.  |

## Details

The Amazon México Prices API returns current buy-box pricing, stock availability, and Prime delivery eligibility for specified products on Amazon.com.mx. It accepts a JSON array containing up to 10 ASIN strings per request. The endpoint provides lightweight status tracking for batch ASIN lookups.

### Use cases

- Tracking buy-box price changes across a list of monitored competitor ASINs.
- Checking stock status flags for large catalogs across scheduled intervals.
- Verifying Amazon Prime eligibility across a batch of candidate inventory.
- Alerting automated purchasing systems when out-of-stock items become available.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-mx/prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asins": ["B0CFX3B9ZS", "B07R8YNPTN"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asins` | array<string> | Yes | 1 to 10 ASINs; duplicates are collapsed. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "country": "MX",
  "observed_at_ms": 1798477169800,
  "ok_count": 2,
  "results": [
    {
      "asin": "B0CFX3B9ZS",
      "availability_text": "Disponible",
      "available": true,
      "error": null,
      "is_fod": false,
      "price": {
        "amount": 298,
        "currency": "MXN",
        "display": "$298.00"
      },
      "prime_eligible": false,
      "url": "https://www.amazon.com.mx/dp/B0CFX3B9ZS"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of ASIN result objects returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds when the price and availability data was recorded. |
| `results[].asin` | The 10-character Amazon Standard Identification Number queried. |
| `results[].available` | Boolean indicating whether the ASIN is currently available for purchase. |
| `results[].availability_text` | Raw localized availability text as displayed on Amazon.com.mx, such as 'Disponible'. |
| `results[].price.amount` | Buy-box price as a numeric value. |
| `results[].price.currency` | Three-letter ISO currency code, typically 'MXN'. |
| `results[].prime_eligible` | Boolean indicating whether the item is eligible for Amazon Prime shipping. |
| `results[].error` | Error message string if Amazon returned no variant slot for the ASIN, otherwise null. |

### Notes

- The request body accepts an array of 1 to 10 ASINs; duplicate ASINs in the input list are automatically deduplicated.
- Invalid or unrecognized ASINs return as unavailable with a null price, identical to the response for an out-of-stock item.
- For complete product details, reviews, or seller breakdowns, use [amazon-com-mx/product](product.md) or [amazon-com-mx/offers](offers.md).
- Data comes from Amazon México and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-mx/prices.json`](../../../catalog/models/amazon-com-mx/prices.json) · Store page: https://www.sandbase.ai/model/amazon-com-mx/prices
