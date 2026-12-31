# Discount Tire Product Search API: pricing, parameters and code examples

`discounttire/search` · data API · Discount Tire · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/discount-tire.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=discounttire%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find tires and prices at Discount Tire for a size or a brand or model; pass a result id to product for specs and all sizes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=discounttire%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=discounttire%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "discounttire/search", "query": "michelin defender"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('discounttire/search', {'query': 'michelin defender'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("discounttire/search", {
  "query": "michelin defender"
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
	result, err := c.Run(ctx, "discounttire/search", sandbase.Params{
		"query": "michelin defender",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/discounttire/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 20 results.  |
| `query` | string | yes | A metric tire size (225/65R17, P225/65ZR17, LT265/70R17, 225-65-17) or keywords (michelin defender). Anything that is not a metric size is a keyword search.  |
| `store_code` | string |  | Discount Tire store number, the digits at the end of a store page URL (discounttire.com/store/az/chandler/s/1024). Prices and stock messages are per store; default 1024 (Chandler, AZ). Pattern: ^[0-9]{1,6}$.  |

## Details

The Discount Tire Search API queries Discount Tire's product catalog by keyword brand and model names or by standard metric tire sizes. It returns product lines and individual tire variants along with store-specific pricing, customer ratings, and inventory availability. Requests require a search query and accept an optional store code for localized inventory and price data.

### Use cases

- Look up all available tire options and store prices for a specific vehicle tire size like 225/65R17.
- Search for specific tire models like Michelin Defender to compare price ranges across product lines.
- Check localized stock messages and earliest pickup availability for tires at a specific Discount Tire store.
- Retrieve product IDs and product line slugs to feed into downstream product detail endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/discounttire/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "michelin defender"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page of 20 results. |
| `query` | string | Yes | A metric tire size (225/65R17, P225/65ZR17, LT265/70R17, 225-65-17) or keywords (michelin defender). Anything that is not a metric size is a keyword search. |
| `store_code` | string | No | Discount Tire store number, the digits at the end of a store page URL (discounttire.com/store/az/chandler/s/1024). Prices and stock messages are per store; default 1024 (Chandler, AZ). Pattern: ^[0-9]{1,6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "mode": "keyword",
  "observed_at_ms": 1798474517929,
  "page": 1,
  "query": "michelin defender",
  "results": [
    {
      "availability": null,
      "brand": "Michelin",
      "codes": [
        "108568"
      ],
      "id": "michelin-defender-2",
      "kind": "line",
      "model": "Defender 2",
      "price": null,
      "price_max": 327,
      "price_min": 180,
      "rating": 4.8,
      "review_count": null,
      "size": null,
      "url": "https://www.discounttire.com/buy-tires/michelin-defender-2",
      "warranty_miles": null
    }
  ],
  "size": null,
  "store_code": "1024",
  "total_pages": 1,
  "total_results": 5
}
```

### Response fields

| Field | Meaning |
|---|---|
| `mode` | Indicates whether the query was interpreted as a general keyword search or a specific tire size search. |
| `results[].id` | Unique identifier for the entry, representing either a specific product code or a model line slug. |
| `results[].kind` | The entry type, designated as 'line' for a family of tires or 'tire' for an individual sized product. |
| `results[].price` | Single-tire price in US dollars, populated for specific tire items and null for multi-size product lines. |
| `results[].price_min` | Lowest unit price in US dollars across all tires available in a product line. |
| `results[].price_max` | Highest unit price in US dollars across all tires available in a product line. |
| `results[].availability` | Local inventory or delivery status message relative to the selected store. |
| `results[].warranty_miles` | Manufacturer treadwear warranty coverage expressed as total miles. |
| `results[].codes[]` | Discount Tire internal product identification numbers associated with the tire or product line. |
| `total_results` | Total count of matching catalog items found for the submitted query. |

### Notes

- Queries that match metric tire sizing patterns (such as 225/65R17, P225/65ZR17, or 225-65-17) automatically switch the search into size mode to return all matching tires.
- Results are paginated at 20 items per page using the 1-based 'page' parameter.
- Pricing and availability depend on the 'store_code' parameter, which defaults to store 1024 (Chandler, AZ) if omitted.
- Data comes from Discount Tire and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/discounttire/search.json`](../../../catalog/models/discounttire/search.json) · Store page: https://www.sandbase.ai/model/discounttire/search
