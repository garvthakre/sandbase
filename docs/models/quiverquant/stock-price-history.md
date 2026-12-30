# Quiver Quantitative Stock Price History API: pricing, parameters and code examples

`quiverquant/stock-price-history` · data API · Quiver Quantitative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quiver-quantitative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quiverquant%2Fstock-price-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Price series for charts or return calculations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-price-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-price-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quiverquant/stock-price-history", "ticker": "NVDA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quiverquant/stock-price-history', {'ticker': 'NVDA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quiverquant/stock-price-history", {
  "ticker": "NVDA"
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
	result, err := c.Run(ctx, "quiverquant/stock-price-history", sandbase.Params{
		"ticker": "NVDA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quiverquant/stock-price-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of trading days (most recent) to return (default 60).  |
| `ticker` | string | yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$.  |

## Details

This API returns daily OHLCV (open, high, low, close, adjusted close, volume) historical records and trailing percentage returns for a specified stock ticker. It requires a stock ticker symbol and optionally accepts a limit for the maximum number of recent trading days to return.

### Use cases

- Plotting historical price and volume series on stock charting dashboards.
- Evaluating recent momentum using precalculated 1-month, 3-month, and year-to-date trailing returns.
- Calculating technical indicators and historical volatility using adjusted close price series.
- Correlating past price movements with events like insider trades or congressional stock purchases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quiverquant/stock-price-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 5, "ticker": "NVDA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of trading days (most recent) to return (default 60). |
| `ticker` | string | Yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "first_date": "2014-01-02",
  "observed_at_ms": 1798477698203,
  "premium": false,
  "prices": [
    {
      "adjusted_close": 141.22,
      "close": 141.22,
      "date": "2026-12-18",
      "high": 141.715,
      "low": 134.57,
      "note": null,
      "open": 137.685,
      "volume": 380979974
    }
  ],
  "returned": 5,
  "returns": [
    {
      "key": "1M",
      "label": "1 month",
      "pct": -8.72
    }
  ],
  "source_url": "https://www.quiverquant.com/stock/NVDA/historical-prices/",
  "ticker": "NVDA",
  "trading_days": 3264
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Currency code used for all pricing metrics, such as USD. |
| `first_date` | The earliest trading date available in the ticker's historical record, in YYYY-MM-DD format. |
| `trading_days` | Total count of historical trading days recorded for the ticker. |
| `prices[].date` | Trading day date formatted as YYYY-MM-DD. |
| `prices[].open` | Opening price of the stock on that trading day. |
| `prices[].close` | Unadjusted closing price at the end of the regular trading session. |
| `prices[].adjusted_close` | Closing price adjusted for corporate actions such as stock splits and dividend distributions. |
| `prices[].volume` | Number of shares traded during the session. |
| `returns[].key` | Identifier code for the trailing return interval, such as 1M, 3M, or YTD. |
| `returns[].pct` | Trailing return over the period expressed as a percentage. |

### Notes

- The ticker parameter is case-insensitive and supports standard share class separators such as dots and hyphens (e.g., BRK.B).
- The limit parameter controls the number of most recent trading days returned and defaults to 60 if not set.
- For current pricing metrics and single-point price snapshots, see [quiverquant/stock-quote](stock-quote.md).
- Data comes from Quiver Quantitative and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quiverquant/stock-price-history.json`](../../../catalog/models/quiverquant/stock-price-history.json) · Store page: https://www.sandbase.ai/model/quiverquant/stock-price-history
