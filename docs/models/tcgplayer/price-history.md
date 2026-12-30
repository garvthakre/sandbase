# TCGplayer US Price History API: pricing, parameters and code examples

`tcgplayer/price-history` · data API · TCGplayer US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tcgplayer-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tcgplayer%2Fprice-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Trend for a known productId.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fprice-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fprice-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tcgplayer/price-history", "product_id": 8055}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tcgplayer/price-history', {'product_id': 8055})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tcgplayer/price-history", {
  "product_id": 8055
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
	result, err := c.Run(ctx, "tcgplayer/price-history", sandbase.Params{
		"product_id": 8055,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tcgplayer/price-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `range` | string |  | History window; default quarter.  |
| `detailed` | boolean |  | true: per-SKU buckets with sales counts; false (default): one row per day with per-printing prices.  |
| `product_id` | number | yes | TCGplayer productId, the number in https://www.tcgplayer.com/product/{productId}.  |

## Details

Returns historical TCGplayer Market Price, average sales prices, and sales quantities for a single product over time. It requires a numeric product_id and accepts options for time range and detail level. Output can be grouped as a daily summary per printing or broken down into per-SKU sales buckets.

### Use cases

- Plotting quarterly or annual market price trends across different printings of a card.
- Evaluating historical sales volume and average transaction prices prior to buying inventory.
- Backtesting automated pricing strategies against past market movements.
- Analyzing historical price disparities between normal and foil printings of a specific product.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tcgplayer/price-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 8055}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `detailed` | boolean | No | true: per-SKU buckets with sales counts; false (default): one row per day with per-printing prices. |
| `product_id` | number | Yes | TCGplayer productId, the number in https://www.tcgplayer.com/product/{productId}. |
| `range` | string | No | History window; default quarter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "country": "US",
  "currency": "USD",
  "days": [
    {
      "date": "2026-12-28",
      "variants": [
        {
          "average_sales_price": 0.22,
          "market_price": 0.23,
          "printing": "Normal",
          "quantity": 0
        }
      ]
    }
  ],
  "detailed": false,
  "observed_at_ms": 1798477180744,
  "product_id": 8055,
  "range": "quarter",
  "skus": [],
  "url": "https://www.tcgplayer.com/product/8055"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The numeric TCGplayer product identifier requested. |
| `currency` | Three-letter ISO currency code for the reported monetary values, such as USD. |
| `range` | The time window queried for the price history, such as quarter or annual. |
| `days[].date` | Calendar date for the price snapshot in YYYY-MM-DD format. |
| `days[].variants[].printing` | The specific product variant or finish, such as Normal or Foil. |
| `days[].variants[].market_price` | The calculated TCGplayer market price in the response currency for that printing on that date. |
| `days[].variants[].average_sales_price` | The mean sale price for completed orders of that printing on that date, or 0 if no sales occurred. |
| `days[].variants[].quantity` | The total number of units sold for that printing on that date. |
| `observed_at_ms` | Epoch timestamp in milliseconds representing when the data snapshot was captured. |

### Notes

- Set detailed to true to retrieve per-SKU transaction buckets with low and high price data instead of daily per-printing summaries.
- The range parameter defaults to quarter if not explicitly specified.
- For current product pricing and real-time catalog metadata rather than historical data, use [tcgplayer/product](product.md).
- Data comes from TCGplayer US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tcgplayer/price-history.json`](../../../catalog/models/tcgplayer/price-history.json) · Store page: https://www.sandbase.ai/model/tcgplayer/price-history
