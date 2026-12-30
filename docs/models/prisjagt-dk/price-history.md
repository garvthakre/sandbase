# Prisjagt Denmark Price History API: pricing, parameters and code examples

`prisjagt-dk/price-history` · data API · Prisjagt Denmark · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjagt-denmark.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjagt-dk%2Fprice-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Past prices of a known product id, to judge whether today's lowest price is a good one.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjagt-dk%2Fprice-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjagt-dk%2Fprice-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjagt-dk/price-history", "product_id": 14127380, "time_range": "ThreeMonths"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjagt-dk/price-history', {'product_id': 14127380, 'time_range': 'ThreeMonths'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjagt-dk/price-history", {
  "product_id": 14127380,
  "time_range": "ThreeMonths"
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
	result, err := c.Run(ctx, "prisjagt-dk/price-history", sandbase.Params{
		"product_id": 14127380,
		"time_range": "ThreeMonths",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjagt-dk/price-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A prisjagt.dk/product.php?p=<id> URL instead of product_id.  |
| `product_id` | number |  | Prisjagt product id (the `p` in /product.php?p=). From search_products, suggest, list_category or get_products.  |
| `time_range` | string |  | History window. The site's TimeRange enum is not introspectable; ThreeMonths is the value the web client uses.  |

## Details

The Prisjagt Denmark Price History API returns historical lowest price records for a specific product over time, along with overall minimum and maximum price metrics. Requests require either a numeric Prisjagt product ID or a direct Prisjagt product URL, along with a specified time range.

### Use cases

- Evaluate whether a current Danish retail offer represents a genuine discount against recent pricing trends.
- Monitor how competitive pricing moves across major Danish merchants such as Proshop and Happii over time.
- Display historical price charts for Danish consumer electronics and appliances.
- Trigger purchase alerts when a product approaches its lowest recorded price in the selected period.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjagt-dk/price-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 14127380, "time_range": "ThreeMonths"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | number | No | Prisjagt product id (the `p` in /product.php?p=). From search_products, suggest, list_category or get_products. |
| `time_range` | string | No | History window. The site's TimeRange enum is not introspectable; ThreeMonths is the value the web client uses. |
| `url` | string | No | A prisjagt.dk/product.php?p=<id> URL instead of product_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 37,
  "currency": "DKK",
  "highest_price": 1115,
  "history": [
    {
      "active": true,
      "date": "2026-09-28T22:00:00Z",
      "member_price": false,
      "offer_name": "Philips 3000 series NA332/00 fryer",
      "price": 991,
      "store_id": 36097,
      "store_name": "Proshop"
    }
  ],
  "lowest_price": 699,
  "market": "DK",
  "name": "Philips Air Fryer 3000 Series NA332/00 6.2L",
  "newest_history_at": "2026-12-28T15:29:45.258Z",
  "observed_at_ms": 1798477767877,
  "oldest_history_at": "2024-12-11T15:35:43.198Z",
  "product_id": 14127380,
  "stores": [
    {
      "id": 45646,
      "name": "Tiny Lux"
    }
  ],
  "time_range": "ThreeMonths",
  "url": "https://prisjagt.dk/product.php?p=14127380"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique numeric identifier for the product on Prisjagt Denmark. |
| `currency` | The three-letter currency code for all recorded price figures, such as DKK. |
| `lowest_price` | The lowest recorded price for the item across all stores during the requested time window. |
| `highest_price` | The highest recorded price for the item across all stores during the requested time window. |
| `history[].date` | The ISO 8601 UTC timestamp indicating when the historical price was recorded. |
| `history[].price` | The lowest active price recorded on that date, in the stated currency. |
| `history[].store_name` | The display name of the retailer that offered the price point on that date. |
| `stores[].id` | The unique identifier of a retailer offering the product. |
| `time_range` | The string representing the historical window used for the response. |

### Notes

- You can locate valid product IDs using [prisjagt-dk/search-products](search-products.md) or [prisjagt-dk/get-product](get-product.md).
- You must supply either `product_id` or a full Prisjagt URL via `url` to identify the product.
- The `time_range` parameter is typically set to `ThreeMonths`, which is the standard interval supported by the platform interface.
- Data comes from Prisjagt Denmark and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjagt-dk/price-history.json`](../../../catalog/models/prisjagt-dk/price-history.json) · Store page: https://www.sandbase.ai/model/prisjagt-dk/price-history
