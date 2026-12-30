# Bybit Spot Klines API: pricing, parameters and code examples

`bybit/spot-klines` · data API · Bybit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bybit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bybit%2Fspot-klines#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Spot or tokenized-stock price history.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fspot-klines#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fspot-klines#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bybit/spot-klines", "symbol": "BTCUSDT"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bybit/spot-klines', {'symbol': 'BTCUSDT'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bybit/spot-klines", {
  "symbol": "BTCUSDT"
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
	result, err := c.Run(ctx, "bybit/spot-klines", sandbase.Params{
		"symbol": "BTCUSDT",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bybit/spot-klines` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows to return (1-200, default 24).  |
| `symbol` | string | yes | Spot pair (BTCUSDT) or tokenized stock (SOXL-US, NVDA-US). Pattern: ^[A-Z0-9]{2,30}(-US)?$.  |
| `interval` | string |  | Interval.  |

## Details

This API returns recent candlestick (OHLCV) market data for Bybit spot pairs and tokenized US stocks. Requests require a target symbol such as BTCUSDT or SOXL-US, with optional parameters to customize the time interval and the number of candles returned.

### Use cases

- Rendering recent price charts for cryptocurrency spot markets.
- Calculating technical analysis indicators like moving averages for tokenized US stocks.
- Tracking trading volume and quote turnover across specified candle intervals.
- Backtesting short-term trading strategies using recent spot price action.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bybit/spot-klines" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "BTCUSDT"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `interval` | string | No | Interval. |
| `limit` | number | No | Maximum rows to return (1-200, default 24). |
| `symbol` | string | Yes | Spot pair (BTCUSDT) or tokenized stock (SOXL-US, NVDA-US). Pattern: ^[A-Z0-9]{2,30}(-US)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "interval": "1h",
  "klines": [
    {
      "close": "50201.1",
      "high": "50333.6",
      "low": "50082.3",
      "open": "50180.1",
      "time_ms": 1798394400000,
      "turnover": "28988345.3555709",
      "volume": "577.547585"
    }
  ],
  "market": "spot",
  "observed_at_ms": 1798477649045,
  "source_url": "https://www.bybit.com/x-api/spot/api/quote/v5/klines?symbol=BTCUSDT&interval=1h&limit=24",
  "symbol": "BTCUSDT",
  "time_now_ms": 1798477648849
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of candlestick records returned in the response. |
| `interval` | Timeframe represented by each candlestick, such as 1h. |
| `klines[].time_ms` | Candle start time as a Unix timestamp in milliseconds. |
| `klines[].open` | Opening price during the interval, returned as a numeric string. |
| `klines[].high` | Highest traded price during the interval, returned as a numeric string. |
| `klines[].low` | Lowest traded price during the interval, returned as a numeric string. |
| `klines[].close` | Closing price at the end of the interval, returned as a numeric string. |
| `klines[].volume` | Total base asset volume traded during the interval, returned as a numeric string. |
| `klines[].turnover` | Total quote asset turnover value traded during the interval, returned as a numeric string. |

### Notes

- Symbols ending with `-US` (such as `SOXL-US` or `NVDA-US`) represent tokenized stocks, while other symbols query spot crypto pairs.
- The `limit` parameter accepts integers from 1 to 200 and defaults to 24 rows.
- For derivatives and perpetual contract candles, query [bybit/klines](klines.md).
- Data comes from Bybit and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bybit/spot-klines.json`](../../../catalog/models/bybit/spot-klines.json) · Store page: https://www.sandbase.ai/model/bybit/spot-klines
