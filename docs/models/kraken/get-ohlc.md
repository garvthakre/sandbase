# Kraken OHLC Candlesticks API: pricing, parameters and code examples

`kraken/get-ohlc` · data API · Kraken · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kraken.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kraken%2Fget-ohlc#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Retrieving historical price candles, VWAP, and volume bars for charting or backtesting.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kraken%2Fget-ohlc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kraken%2Fget-ohlc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kraken/get-ohlc", "pair": "XBTUSD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kraken/get-ohlc', {'pair': 'XBTUSD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kraken/get-ohlc", {
  "pair": "XBTUSD"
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
	result, err := c.Run(ctx, "kraken/get-ohlc", sandbase.Params{
		"pair": "XBTUSD",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kraken/get-ohlc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pair` | string | yes | Kraken trading pair code (e.g. XBTUSD, ETHUSD, SOLUSD).  |
| `limit` | number |  | Maximum number of most recent candles to return (default 50, max 720).  |
| `since` | number |  | Optional Unix timestamp (seconds) to return candles since.  |
| `interval` | number |  | Candle interval in minutes (default 60). Allowed: 1, 5, 15, 30, 60, 240, 1440, 10080, 21600.  |

## Details

This API returns historical OHLCV candlestick data, volume-weighted average prices, and trade counts for a specified Kraken spot trading pair. It requires a trading pair symbol and accepts optional parameters for candle interval, timestamp filtering, and record limits. Use it to pull structured time-series market data for analysis or display.

### Use cases

- Plotting interactive OHLC candlestick and volume charts on financial dashboards.
- Backtesting algorithmic trading strategies against historical price movements.
- Computing technical indicators such as moving averages, RSI, and MACD across various timeframes.
- Evaluating historical liquidity and intraday execution quality using volume-weighted average price (VWAP).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kraken/get-ohlc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"interval": 1440, "limit": 10, "pair": "XBTUSD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `interval` | number | No | Candle interval in minutes (default 60). Allowed: 1, 5, 15, 30, 60, 240, 1440, 10080, 21600. |
| `limit` | number | No | Maximum number of most recent candles to return (default 50, max 720). |
| `pair` | string | Yes | Kraken trading pair code (e.g. XBTUSD, ETHUSD, SOLUSD). |
| `since` | number | No | Optional Unix timestamp (seconds) to return candles since. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "candles": [
    {
      "close": 47040.6,
      "count": 138341,
      "high": 47445.4,
      "low": 45671.1,
      "open": 45700.1,
      "time": 1797638400,
      "volume": 3617.55226774,
      "vwap": 46898.4
    }
  ],
  "interval": 1440,
  "last": 1798329600,
  "pair": "XXBTZUSD",
  "source_url": "https://api.kraken.com/0/public/OHLC?pair=XBTUSD&interval=1440"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `candles[]` | List of candlestick bars for the specified pair and time interval. |
| `candles[].time` | The Unix timestamp in seconds indicating the opening time of the candle bar. |
| `candles[].open` | The opening price of the asset pair for the period. |
| `candles[].high` | The highest price traded during the period. |
| `candles[].low` | The lowest price traded during the period. |
| `candles[].close` | The closing price of the asset pair for the period. |
| `candles[].vwap` | The volume-weighted average price over the candle timeframe. |
| `candles[].volume` | Total asset volume traded during the candle timeframe. |
| `candles[].count` | Total number of executed trades during the candle timeframe. |
| `interval` | The candle interval duration in minutes. |

### Notes

- Allowed values for `interval` are 1, 5, 15, 30, 60, 240, 1440, 10080, and 21600 minutes.
- The `limit` parameter defaults to 50 and accepts a maximum value of 720 candles.
- Use the `last` timestamp from the response in the `since` query parameter to paginate forward and fetch subsequent candles.
- Valid trading pair identifiers can be discovered by querying [kraken/get-asset-pairs](get-asset-pairs.md).
- Data comes from Kraken and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kraken/get-ohlc.json`](../../../catalog/models/kraken/get-ohlc.json) · Store page: https://www.sandbase.ai/model/kraken/get-ohlc
