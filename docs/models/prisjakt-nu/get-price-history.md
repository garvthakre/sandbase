# Prisjakt Sweden Get Price History API: pricing, parameters and code examples

`prisjakt-nu/get-price-history` · data API · Prisjakt Sweden · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjakt-sweden.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjakt-nu%2Fget-price-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Judging whether a current price is a good deal or when a product was cheapest.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Fget-price-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Fget-price-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjakt-nu/get-price-history", "product_id": 12105524}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjakt-nu/get-price-history', {'product_id': 12105524})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjakt-nu/get-price-history", {
  "product_id": 12105524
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
	result, err := c.Run(ctx, "prisjakt-nu/get-price-history", sandbase.Params{
		"product_id": 12105524,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjakt-nu/get-price-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `range` | string |  | Range.  |
| `product_id` | number | yes | Product id.  |

## Details

This API retrieves historical lowest-price records for a specific product on Prisjakt Sweden across a specified timeframe. It returns chronological price points, stores offering those prices, boundary metrics, and a calendar of major retail sale periods. The request requires a numeric product_id and a time range string.

### Use cases

- Determine whether an item's current retail price represents a genuine discount relative to its historical low.
- Evaluate price drops during major promotional periods like Black Friday and Cyber Monday.
- Identify which merchants have repeatedly offered the lowest price for a specific product.
- Plot price trend charts over periods ranging from three months to all-time history.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjakt-nu/get-price-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 12105524, "range": "three_months"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | number | Yes | Product id. |
| `range` | string | No | Range. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "SE",
  "currency": "SEK",
  "important_dates": [
    {
      "end_date": "2017-11-26",
      "name": "Black Week",
      "start_date": "2017-11-20"
    }
  ],
  "max_price": 7987,
  "min_price": 4915,
  "newest": "2026-11-24T18:22:22.667Z",
  "observed_at_ms": 1798477226066,
  "oldest": "2023-09-12T21:53:15.899Z",
  "point_count": 21,
  "points": [
    {
      "active": true,
      "date": "2026-09-28T22:00:00Z",
      "is_member_price": false,
      "is_paid_membership": false,
      "offer_name": "Apple iPhone 15 128GB Blå",
      "price": 7490,
      "store_id": 429,
      "store_name": "CDON"
    }
  ],
  "product_id": 12105524,
  "range": "three_months",
  "stores": [
    {
      "id": 8338,
      "name": "C&C"
    }
  ],
  "url": "https://www.prisjakt.nu/produkt.php?p=12105524"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | The currency used for all price values in the response, represented as a three-letter ISO code (e.g., SEK). |
| `min_price` | The lowest price recorded for the product within the requested time range. |
| `max_price` | The highest price among the recorded lowest-price data points within the requested time range. |
| `points[].date` | The UTC timestamp in ISO 8601 format when the price point was recorded. |
| `points[].price` | The price recorded at that timestamp, expressed in the local currency. |
| `points[].store_name` | The name of the store that offered the price. |
| `points[].is_member_price` | A boolean indicating whether the recorded price required a customer membership at the store. |
| `important_dates[].name` | The name of a retail sales period that overlaps with the product's history, such as Black Week or Cyber Monday. |
| `stores[].name` | The display name of a retailer tracked during the specified time range. |

### Notes

- You can look up valid product IDs using [prisjakt-nu/search-products](search-products.md) or fetch general item specifications via [prisjakt-nu/get-product](get-product.md).
- The range parameter accepts intervals such as 'three_months', 'six_months', 'one_year', 'two_years', or 'all'.
- Prices reflect the lowest available offer at each recorded date and do not include secondary or higher offers from other stores at that same moment.
- Data comes from Prisjakt Sweden and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjakt-nu/get-price-history.json`](../../../catalog/models/prisjakt-nu/get-price-history.json) · Store page: https://www.sandbase.ai/model/prisjakt-nu/get-price-history
