# Coinbase Exchange Product Candles API: pricing, parameters and code examples

`coinbase-exchange/get-candles` · data API · Coinbase Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinbase-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinbase-exchange%2Fget-candles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get historical OHLCV candlestick data for a Coinbase Exchange trading pair by product ID, filtered by time range boundaries and granularity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinbase-exchange%2Fget-candles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinbase-exchange%2Fget-candles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinbase-exchange/get-candles", "product_id": "BTC-USD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinbase-exchange/get-candles', {'product_id': 'BTC-USD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinbase-exchange/get-candles", {
  "product_id": "BTC-USD"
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
	result, err := c.Run(ctx, "coinbase-exchange/get-candles", sandbase.Params{
		"product_id": "BTC-USD",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinbase-exchange/get-candles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end` | string |  | Inclusive range end, same forms as `start`. Defaults to now.  |
| `start` | string |  | Inclusive range start: RFC 3339 (`2026-07-24T00:00:00Z`) or a date (`2026-07-24`, midnight UTC). Defaults to `end` minus `max_candles` buckets.  |
| `product_id` | string | yes | Trading pair id `BASE-QUOTE` as listed by `list_products`, e.g. `BTC-USD`, `USELESS-USD`. Case-insensitive; the canonical upper-case id is returned. Pattern: ^[A-Za-z0-9]{1,20}-[A-Za-z0-9]{1,20}$.  |
| `granularity` | number |  | Bucket length in seconds: 60, 300, 900, 3600, 21600 or 86400.  |
| `max_candles` | number |  | Upper bound on buckets fetched in this call (300 per upstream request; requests are made sequentially to respect the 10 req/s public limit).  |

## Details

This API returns historical open, high, low, close, and volume (OHLCV) candle data for a specified trading pair across fixed time granularities, sorted in chronological order. It requires a `product_id` trading pair and accepts optional parameters for `granularity`, time range boundaries (`start` and `end`), and `max_candles`.

### Use cases

- Backtesting algorithmic trading strategies against historical price and volume trends.
- Rendering candlestick price charts across supported time intervals such as 1-minute or 1-day frames.
- Calculating technical indicators like moving averages, Bollinger Bands, and RSI over past time ranges.
- Analyzing historical trading activity and price volatility for a specific market between two fixed dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinbase-exchange/get-candles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "BTC-USD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | string | No | Inclusive range end, same forms as `start`. Defaults to now. |
| `granularity` | number | No | Bucket length in seconds: 60, 300, 900, 3600, 21600 or 86400. |
| `max_candles` | number | No | Upper bound on buckets fetched in this call (300 per upstream request; requests are made sequentially to respect the 10 req/s public limit). |
| `product_id` | string | Yes | Trading pair id `BASE-QUOTE` as listed by `list_products`, e.g. `BTC-USD`, `USELESS-USD`. Case-insensitive; the canonical upper-case id is returned. Pattern: ^[A-Za-z0-9]{1,20}-[A-Za-z0-9]{1,20}$. |
| `start` | string | No | Inclusive range start: RFC 3339 (`2026-07-24T00:00:00Z`) or a date (`2026-07-24`, midnight UTC). Defaults to `end` minus `max_candles` buckets. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "candles": [
    {
      "close": 46923.7,
      "high": 46923.7,
      "low": 46900.98,
      "open": 46910.51,
      "time": 1797245040,
      "time_iso": "2026-12-14T10:44:00Z",
      "volume": 3.04973571
    }
  ],
  "count": 300,
  "end": "2026-12-14T15:43:00Z",
  "expected_buckets": 300,
  "granularity": 60,
  "next_start": null,
  "observed_at_ms": 1797263026510,
  "product_id": "BTC-USD",
  "request_count": 1,
  "source_url": "https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=60&start=2026-12-14T10%3A44%3A00Z&end=2026-12-14T15%3A43%3A00Z",
  "start": "2026-12-14T10:44:00Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `candles[].time` | Unix timestamp in seconds marking the start of the candle bucket. |
| `candles[].time_iso` | Bucket start timestamp formatted as an ISO 8601 UTC date-time string. |
| `candles[].open` | Price of the first trade executed during the candle bucket. |
| `candles[].high` | Highest trade price recorded within the candle bucket. |
| `candles[].low` | Lowest trade price recorded within the candle bucket. |
| `candles[].close` | Price of the last trade executed during the candle bucket. |
| `candles[].volume` | Total trading volume executed in base currency during the bucket interval. |
| `count` | Total number of candle buckets returned in the current response. |
| `next_start` | ISO 8601 timestamp to use as `start` in the next request to continue reading chronologically, or null if the range is exhausted. |

### Notes

- Supported `granularity` values in seconds are 60 (1m), 300 (5m), 900 (15m), 3600 (1h), 21600 (6h), and 86400 (1d).
- Timestamps for `start` and `end` must be RFC 3339 date-time strings (e.g. `2026-07-24T00:00:00Z`) or UTC dates (`YYYY-MM-DD`).
- Buckets without trading activity are omitted, so illiquid pairs may return fewer candle rows than the duration between `start` and `end` implies.
- Valid trading pair identifiers for `product_id` can be retrieved using [coinbase-exchange/list-products](list-products.md).
- Data comes from Coinbase Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinbase-exchange/get-candles.json`](../../../catalog/models/coinbase-exchange/get-candles.json) · Store page: https://www.sandbase.ai/model/coinbase-exchange/get-candles
