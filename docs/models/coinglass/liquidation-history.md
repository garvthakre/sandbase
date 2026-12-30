# Coinglass Liquidation History API: pricing, parameters and code examples

`coinglass/liquidation-history` · data API · Coinglass · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinglass.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinglass%2Fliquidation-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Liquidation totals over time; the issue's 'historical liquidations' example.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fliquidation-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fliquidation-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinglass/liquidation-history"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinglass/liquidation-history', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinglass/liquidation-history", {});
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
	result, err := c.Run(ctx, "coinglass/liquidation-history", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinglass/liquidation-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A coinglass.com coin page URL, alternative to `symbol`.  |
| `limit` | number |  | Keep only the most recent N buckets.  |
| `range` | string |  | History window; `90d` is what the site's chart requests and the only value verified live.  |
| `symbol` | string |  | Coin ticker; omit for the all-coins aggregate. Pattern: ^[A-Za-z0-9._-]{1,20}$.  |

## Details

This API returns historical cryptocurrency futures liquidation data aggregated into daily time buckets for an individual coin or the entire market. It provides long and short liquidation volumes in USD, order counts, coin prices, and per-exchange breakdowns. All query parameters are optional, defaulting to market-wide data over a 90-day range.

### Use cases

- Plotting long versus short liquidation volumes across the market over time.
- Comparing liquidation volumes across major derivative exchanges like Binance, Bybit, and Hyperliquid.
- Measuring the relationship between asset price drawdowns and spikes in long liquidations.
- Identifying historical liquidation cascades to set threshold parameters for risk models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinglass/liquidation-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Keep only the most recent N buckets. |
| `range` | string | No | History window; `90d` is what the site's chart requests and the only value verified live. |
| `symbol` | string | No | Coin ticker; omit for the all-coins aggregate. Pattern: ^[A-Za-z0-9._-]{1,20}$. |
| `url` | string | No | A coinglass.com coin page URL, alternative to `symbol`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "buckets": [
    {
      "exchanges": [
        {
          "exchange": "Binance",
          "liquidation_count": 34863,
          "long_liquidation_usd": 56279640.25070587,
          "short_liquidation_usd": 64756514.51447183
        }
      ],
      "liquidation_count": 76817,
      "long_liquidation_count": 42834,
      "long_liquidation_usd": 134449492.44112587,
      "price": 83580.4,
      "short_liquidation_count": 33983,
      "short_liquidation_usd": 134378515.5960453,
      "time_ms": 1790726400000
    }
  ],
  "count": 90,
  "observed_at_ms": 1798474647835,
  "range": "90d",
  "symbol": null,
  "total_points": 90,
  "url": "https://www.coinglass.com/liquidations"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `buckets[].time_ms` | Bucket timestamp representing the day, formatted in milliseconds since Unix epoch. |
| `buckets[].price` | Reference price of the asset during the bucket interval, in USD. |
| `buckets[].liquidation_count` | Total count of liquidation orders executed across all tracked exchanges during the day. |
| `buckets[].long_liquidation_usd` | Total value of liquidated long positions during the day, in USD. |
| `buckets[].short_liquidation_usd` | Total value of liquidated short positions during the day, in USD. |
| `buckets[].exchanges[].exchange` | Name of the exchange reporting the liquidation figures. |
| `buckets[].exchanges[].long_liquidation_usd` | Value of liquidated long positions on the specific exchange, in USD. |
| `buckets[].exchanges[].short_liquidation_usd` | Value of liquidated short positions on the specific exchange, in USD. |
| `count` | Number of daily buckets returned in the response. |
| `symbol` | The queried coin ticker, or null if the response contains all-coins aggregate data. |

### Notes

- Omit the symbol parameter to receive market-wide aggregate data, or provide a coin ticker (such as BTC) to scope liquidations to one asset.
- The limit parameter controls the maximum number of recent daily buckets returned.
- For granular, individual liquidation event feeds instead of daily aggregations, refer to [coinglass/liquidation-orders](liquidation-orders.md).
- Data comes from Coinglass and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinglass/liquidation-history.json`](../../../catalog/models/coinglass/liquidation-history.json) · Store page: https://www.sandbase.ai/model/coinglass/liquidation-history
