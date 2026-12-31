# TipRanks Stock Price History API: pricing, parameters and code examples

`tipranks/get-price-history` · data API · TipRanks · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tipranks.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tipranks%2Fget-price-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Chart or compute returns for a stock or ETF over a recent window.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tipranks%2Fget-price-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tipranks%2Fget-price-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tipranks/get-price-history", "ticker": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tipranks/get-price-history', {'ticker': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tipranks/get-price-history", {
  "ticker": "AAPL"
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
	result, err := c.Run(ctx, "tipranks/get-price-history", sandbase.Params{
		"ticker": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tipranks/get-price-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A tipranks.com stock or ETF page URL, e.g. https://www.tipranks.com/stocks/aapl/forecast or https://www.tipranks.com/etf/spy. Give exactly one of ticker or url.  |
| `days` | number |  | Calendar days back from today (default 30).  |
| `ticker` | string |  | TipRanks ticker, e.g. AAPL, BRK.B, or an exchange-prefixed listing such as GB:0LQQ or DE:VODI (as returned by search_stocks). Give exactly one of ticker or url.  |

## Details

This API returns daily historical OHLC (open, high, low, close) prices and trading volume for a specified stock or ETF. Requests require either a TipRanks ticker symbol or a TipRanks asset page URL. An optional lookback period can be provided in calendar days up to a maximum of 2000.

### Use cases

- Rendering candlestick or line charts showing price trends over recent trading sessions.
- Computing asset return, daily price change, and volatility metrics over a designated window.
- Analyzing historical daily trading volume patterns around market events or earnings dates.
- Backtesting price-action trading strategies using daily open, close, and range data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tipranks/get-price-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ticker": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `days` | number | No | Calendar days back from today (default 30). |
| `ticker` | string | No | TipRanks ticker, e.g. AAPL, BRK.B, or an exchange-prefixed listing such as GB:0LQQ or DE:VODI (as returned by search_stocks). Give exactly one of ticker or url. |
| `url` | string | No | A tipranks.com stock or ETF page URL, e.g. https://www.tipranks.com/stocks/aapl/forecast or https://www.tipranks.com/etf/spy. Give exactly one of ticker or url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 19,
  "days": 30,
  "observed_at_ms": 1798477662743,
  "prices": [
    {
      "close": 354,
      "date": "2026-11-30",
      "high": 359.44,
      "low": 352.11,
      "open": 359.045,
      "previous_close": 358.54,
      "volume": 61782520
    }
  ],
  "ticker": "AAPL"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of trading day records included in the prices array. |
| `days` | The lookback window in calendar days used to query the price history. |
| `observed_at_ms` | Epoch timestamp in milliseconds indicating when the data was retrieved. |
| `ticker` | The ticker symbol of the queried stock or ETF. |
| `prices[].date` | The trading date for the record in YYYY-MM-DD format. |
| `prices[].open` | The opening price of the asset on that trading day. |
| `prices[].high` | The highest price reached by the asset during the trading day. |
| `prices[].low` | The lowest price reached by the asset during the trading day. |
| `prices[].close` | The final settlement or closing price of the asset for the day. |
| `prices[].volume` | The total number of shares or units traded during the session. |

### Notes

- You must provide exactly one identifier: either `ticker` (such as `AAPL` or `GB:0LQQ`) or `url`. Tickers can be found using [tipranks/search-stocks](search-stocks.md).
- The `days` parameter sets the lookback window in calendar days (defaults to 30, with a maximum allowed value of 2000).
- Historical entries in the `prices` array are sorted chronologically with the oldest date first.
- Data comes from TipRanks and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tipranks/get-price-history.json`](../../../catalog/models/tipranks/get-price-history.json) · Store page: https://www.sandbase.ai/model/tipranks/get-price-history
