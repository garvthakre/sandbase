# Coinglass Price Kline API: pricing, parameters and code examples

`coinglass/price-kline` · data API · Coinglass · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinglass.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinglass%2Fprice-kline#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent price history for a coin at m5..d1 resolution.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fprice-kline#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fprice-kline#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinglass/price-kline", "symbol": "BTC"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinglass/price-kline', {'symbol': 'BTC'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinglass/price-kline", {
  "symbol": "BTC"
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
	result, err := c.Run(ctx, "coinglass/price-kline", sandbase.Params{
		"symbol": "BTC",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinglass/price-kline` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `symbol` | string | yes | Pattern: ^[A-Za-z0-9._-]{1,20}$.  |
| `exchange` | string |  | Exchange display name, e.g. `Binance`; omit for the aggregated price. Pattern: ^[A-Za-z0-9. _-]{1,40}$.  |
| `interval` | string |  | Interval.  |

## Details

This API retrieves historical OHLCV price candlestick data for a cryptocurrency asset over selectable timeframes. It requires a coin symbol and can return either market-wide aggregated index prices or data from a specific exchange. Optional parameters let you configure the candlestick interval and limit the number of returned records.

### Use cases

- Plotting historical OHLCV candlestick charts across multiple timeframes like 4-hour or daily intervals.
- Backtesting technical trading strategies against aggregated benchmark or exchange-specific prices.
- Monitoring market trading volume denominated in quote USD alongside price movement.
- Comparing single-venue perpetual contract prices with broader index price levels.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinglass/price-kline" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "BTC"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `exchange` | string | No | Exchange display name, e.g. `Binance`; omit for the aggregated price. Pattern: ^[A-Za-z0-9. _-]{1,40}$. |
| `interval` | string | No | Interval. |
| `limit` | number | No | Limit. |
| `symbol` | string | Yes | Pattern: ^[A-Za-z0-9._-]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "candles": [
    {
      "close": 58344.01,
      "high": 58922.16,
      "low": 57300.38,
      "open": 58640.34,
      "time_ms": 1795608000000,
      "volume": 366522423.5092
    }
  ],
  "count": 200,
  "exchange": null,
  "interval": "h4",
  "observed_at_ms": 1798474656243,
  "symbol": "BTC"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `candles[]` | List of historical OHLCV candle objects ordered chronologically. |
| `candles[].open` | Opening price of the asset during the interval window in USD. |
| `candles[].high` | Highest price reached during the interval window in USD. |
| `candles[].low` | Lowest price reached during the interval window in USD. |
| `candles[].close` | Final closing price of the asset for the interval window in USD. |
| `candles[].time_ms` | Timestamp marking the start of the candle period, in Unix epoch milliseconds. |
| `candles[].volume` | Total trading volume transacted during the interval, measured in quote USD. |
| `count` | Total number of candlestick entries returned in the payload. |
| `exchange` | Exchange name if scoped to a specific venue, or null when delivering aggregated index data. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the dataset was captured. |

### Notes

- Omit the `exchange` parameter to receive aggregate index pricing, or specify an exchange name like `Binance` to pull data for that venue's perpetual contract.
- Supported timeframe intervals range from 5-minute (`m5`) up to 1-day (`d1`) resolutions, such as `h4`.
- To correlate price trends with derivatives positioning, inspect [coinglass/open-interest-history](open-interest-history.md) or [coinglass/funding-rate-history](funding-rate-history.md).
- Data comes from Coinglass and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinglass/price-kline.json`](../../../catalog/models/coinglass/price-kline.json) · Store page: https://www.sandbase.ai/model/coinglass/price-kline
