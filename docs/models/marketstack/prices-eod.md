# Marketstack Prices Eod API: pricing, parameters and code examples

`marketstack/prices-eod` · data API · Marketstack · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/marketstack.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketstack%2Fprices-eod#inspect)

**Price:** variable (reference: $0.02) · **Modes:** sync

Read daily open, high, low, close, and volume for one stock ticker, with split and dividend adjusted values.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.02)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketstack%2Fprices-eod#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketstack%2Fprices-eod#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketstack/prices-eod", "symbols": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketstack/prices-eod', {'symbols': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketstack/prices-eod", {
  "symbols": "AAPL"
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
	result, err := c.Run(ctx, "marketstack/prices-eod", sandbase.Params{
		"symbols": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marketstack/prices-eod` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Order by date. DESC, newest first, is the default.  |
| `limit` | number |  | Rows per page, from 1 to 100. Default 100. The request costs the same whatever the row count.  |
| `offset` | number |  | Rows to skip for the next page. Default 0.  |
| `date_to` | string |  | Latest date, YYYY-MM-DD.  |
| `symbols` | string | yes | One ticker, such as AAPL. A comma-separated list is not accepted. Use a hyphen for a class share, such as BRK-B.  |
| `exchange` | string |  | Filter by exchange MIC, such as XNAS. Find one with exchanges/list.  |
| `date_from` | string |  | Earliest date, YYYY-MM-DD.  |

## Details

This API returns daily end-of-day price bars, volume, and adjusted values for a given equity ticker. Requests require a single stock symbol and support optional filters for date range, exchange code, sort direction, and pagination.

### Use cases

- Fetching the latest closing price and volume for an equity by querying a ticker with limit set to 1.
- Exporting historical open, high, low, and close (OHLC) series to generate candlestick charts.
- Evaluating multi-year price performance using split- and dividend-adjusted closing figures.
- Analyzing historical trading activity and volume trends across specific date intervals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketstack/prices-eod" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbols": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbols` | string | Yes | One ticker, such as AAPL. A comma-separated list is not accepted. Use a hyphen for a class share, such as BRK-B. |
| `exchange` | string | No | Filter by exchange MIC, such as XNAS. Find one with exchanges/list. |
| `sort` | string | No | Order by date. DESC, newest first, is the default. |
| `date_from` | string | No | Earliest date, YYYY-MM-DD. |
| `date_to` | string | No | Latest date, YYYY-MM-DD. |
| `limit` | number | No | Rows per page, from 1 to 100. Default 100. The request costs the same whatever the row count. |
| `offset` | number | No | Rows to skip for the next page. Default 0. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "adj_close": 345.67,
      "adj_high": 345.67,
      "adj_low": 345.67,
      "adj_open": 345.67,
      "adj_volume": null,
      "asset_type": "Stock",
      "close": 345.67,
      "date": "2026-12-25T00:00:00+0000",
      "dividend": 0,
      "exchange": "XNAS",
      "exchange_code": "NASDAQ",
      "high": 345.67,
      "low": 345.67,
      "name": "Apple Inc",
      "open": 345.67,
      "price_currency": "USD",
      "split_factor": 1,
      "symbol": "AAPL",
      "volume": null
    }
  ],
  "pagination": {
    "count": 100,
    "limit": 100,
    "offset": 0,
    "total": 7546
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[].date` | The date and timestamp of the trading day in ISO 8601 format. |
| `data[].close` | The unadjusted closing price at the end of the trading day in the listed currency. |
| `data[].adj_close` | The closing price adjusted for historical corporate actions such as stock splits and dividend distributions. |
| `data[].volume` | The total number of shares traded during the session, which can be null for certain trading days. |
| `data[].split_factor` | The multiplier applied to adjust prices for stock splits on this date. |
| `data[].dividend` | The cash dividend amount distributed per share on the trading day. |
| `data[].price_currency` | The currency denomination of the price figures, such as USD or GBX (pence for LSE). |
| `pagination.total` | The total count of daily price records available across all pages for the query. |

### Notes

- The `symbols` parameter accepts only one ticker at a time; comma-separated lists are not permitted. Use hyphens for share classes, such as `BRK-B`.
- Results default to descending order (`DESC`), returning the newest trading day first. Pagination is controlled via `limit` (up to 100) and `offset`.
- To find ticker identifiers or market MIC codes, consult [marketstack/tickers-search](tickers-search.md) and [marketstack/exchanges-list](exchanges-list.md).
- Data comes from Marketstack and is returned as the source publishes it.

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketstack/prices-eod.json`](../../../catalog/models/marketstack/prices-eod.json) · Store page: https://www.sandbase.ai/model/marketstack/prices-eod
