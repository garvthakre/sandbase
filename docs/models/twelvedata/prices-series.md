# Twelve Data Prices Series API: pricing, parameters and code examples

`twelvedata/prices-series` · data API · Twelve Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twelve-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twelvedata%2Fprices-series#inspect)

**Price:** variable (reference: $0.2) · **Modes:** sync

Read OHLCV history for one symbol at an interval from 1min to 1month.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.2)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twelvedata%2Fprices-series#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twelvedata%2Fprices-series#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twelvedata/prices-series", "interval": "1day"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twelvedata/prices-series', {'interval': '1day'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twelvedata/prices-series", {
  "interval": "1day"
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
	result, err := c.Run(ctx, "twelvedata/prices-series", sandbase.Params{
		"interval": "1day",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twelvedata/prices-series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dp` | number |  | Decimal places from 0 to 11. -1 lets Twelve Data choose. Default -1.  |
| `date` | string |  | One session: YYYY-MM-DD, YYYY-MM-DDTHH:MM:SS, today, or yesterday.  |
| `figi` | string |  | FIGI for one instrument. Twelve Data limits this parameter to Ultra and Enterprise plans.  |
| `isin` | string |  | ISIN for one instrument. Returning ISIN values in the body needs the ISIN add-on.  |
| `type` | string |  | Asset class, used to disambiguate a ticker.  |
| `cusip` | string |  | CUSIP for one instrument. Returning CUSIP values in the body needs the CUSIP add-on.  |
| `order` | string |  | Sort. Default desc, newest first.  |
| `adjust` | string |  | Price adjustment. Default splits.  |
| `symbol` | string |  | Ticker. One instrument, such as AAPL, EUR/USD, or BTC/USD. A comma-separated list is not accepted.  |
| `country` | string |  | Country name or ISO code, such as United States or US.  |
| `prepost` | boolean |  | Include US equity pre-market and post-market data. Twelve Data limits this to Pro and Venture plans and above, at 1min, 5min, 15min, and 30min. Default false.  |
| `end_date` | string |  | Range end, YYYY-MM-DD or YYYY-MM-DDTHH:MM:SS.  |
| `exchange` | string |  | Exchange name, such as NASDAQ.  |
| `interval` | string | yes | Bar size. Required.  |
| `mic_code` | string |  | ISO 10383 MIC, such as XNAS.  |
| `timezone` | string |  | Exchange, UTC, or an IANA name. Applies to intraday bars and to start_date and end_date. Default Exchange.  |
| `outputsize` | number |  | Bars to return, from 1 to 5000. When omitted and no date is set, Twelve Data returns 30. A date range without outputsize returns up to the maximum. The credit is still one per symbol.  |
| `start_date` | string |  | Range start, YYYY-MM-DD or YYYY-MM-DDTHH:MM:SS. Can be sent alone or with end_date.  |
| `previous_close` | boolean |  | Add the previous bar close on each point. Default false.  |

## Details

This API returns historical OHLCV (open, high, low, close, volume) bar data for a single financial instrument. It requires a symbol identifier and an interval ranging from 1 minute to 1 month. Optional parameters allow adjusting the date range, sort order, and timezone.

### Use cases

- Plotting historical candlestick charts for daily or intraday trading sessions.
- Backtesting algorithmic trading strategies against historical price bars.
- Calculating technical indicators like moving averages over custom date ranges.
- Auditing historical price and volume action around specific market dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twelvedata/prices-series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "AAPL", "interval": "1day"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbol` | string | No | Ticker. One instrument, such as AAPL, EUR/USD, or BTC/USD. A comma-separated list is not accepted. |
| `figi` | string | No | FIGI for one instrument. Twelve Data limits this parameter to Ultra and Enterprise plans. |
| `isin` | string | No | ISIN for one instrument. Returning ISIN values in the body needs the ISIN add-on. |
| `cusip` | string | No | CUSIP for one instrument. Returning CUSIP values in the body needs the CUSIP add-on. |
| `exchange` | string | No | Exchange name, such as NASDAQ. |
| `mic_code` | string | No | ISO 10383 MIC, such as XNAS. |
| `country` | string | No | Country name or ISO code, such as United States or US. |
| `type` | string | No | Asset class, used to disambiguate a ticker. |
| `interval` | string | Yes | Bar size. Required. |
| `outputsize` | number | No | Bars to return, from 1 to 5000. When omitted and no date is set, Twelve Data returns 30. A date range without outputsize returns up to the maximum. The credit is still one per symbol. |
| `prepost` | boolean | No | Include US equity pre-market and post-market data. Twelve Data limits this to Pro and Venture plans and above, at 1min, 5min, 15min, and 30min. Default false. |
| `dp` | number | No | Decimal places from 0 to 11. -1 lets Twelve Data choose. Default -1. |
| `order` | string | No | Sort. Default desc, newest first. |
| `timezone` | string | No | Exchange, UTC, or an IANA name. Applies to intraday bars and to start_date and end_date. Default Exchange. |
| `date` | string | No | One session: YYYY-MM-DD, YYYY-MM-DDTHH:MM:SS, today, or yesterday. |
| `start_date` | string | No | Range start, YYYY-MM-DD or YYYY-MM-DDTHH:MM:SS. Can be sent alone or with end_date. |
| `end_date` | string | No | Range end, YYYY-MM-DD or YYYY-MM-DDTHH:MM:SS. |
| `previous_close` | boolean | No | Add the previous bar close on each point. Default false. |
| `adjust` | string | No | Price adjustment. Default splits. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "meta": {
    "currency": "USD",
    "exchange": "NASDAQ",
    "exchange_timezone": "America/New_York",
    "interval": "1day",
    "mic_code": "XNGS",
    "symbol": "AAPL",
    "type": "Common Stock"
  },
  "status": "ok",
  "values": [
    {
      "close": "344.2",
      "datetime": "2026-12-28",
      "high": "347.99",
      "low": "342.71",
      "open": "346.92",
      "volume": "361070"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `meta.symbol` | The ticker symbol of the returned instrument, such as AAPL. |
| `meta.currency` | The base currency in which prices are quoted, such as USD. |
| `meta.exchange` | The primary exchange where the instrument is traded, such as NASDAQ. |
| `meta.exchange_timezone` | The IANA timezone identifier for the exchange, such as America/New_York. |
| `meta.interval` | The aggregation timeframe for each bar, matching the requested interval. |
| `status` | The execution status of the API request, returning 'ok' on success. |
| `values[].datetime` | The timestamp or date for the bar in YYYY-MM-DD or YYYY-MM-DD HH:MM:SS format. |
| `values[].open` | The opening price of the bar as a decimal string. |
| `values[].high` | The highest price reached during the bar interval as a decimal string. |
| `values[].low` | The lowest price reached during the bar interval as a decimal string. |

### Notes

- Results default to descending order (newest bars first) and return up to 30 bars if outputsize and date bounds are omitted.
- Comma-separated symbol lists are not accepted; query one instrument at a time.
- An empty values list is still returned with a 200 OK status if no trading data matches the selected window.
- To retrieve just the current bar and 52-week metrics instead of a full time series, use [twelvedata/prices-quote](prices-quote.md).
- Data comes from Twelve Data and is returned as the source publishes it.

### Pricing

$0.2 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twelvedata/prices-series.json`](../../../catalog/models/twelvedata/prices-series.json) · Store page: https://www.sandbase.ai/model/twelvedata/prices-series
