# NSE India Historical Prices API: pricing, parameters and code examples

`nseindia/historical-prices` · data API · NSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nseindia%2Fhistorical-prices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Past prices for a known symbol.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Fhistorical-prices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Fhistorical-prices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nseindia/historical-prices", "symbol": "RELIANCE"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nseindia/historical-prices', {'symbol': 'RELIANCE'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nseindia/historical-prices", {
  "symbol": "RELIANCE"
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
	result, err := c.Run(ctx, "nseindia/historical-prices", sandbase.Params{
		"symbol": "RELIANCE",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nseindia/historical-prices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `series` | string |  | Trading series such as EQ (default), BE, T0. `quote` lists `active_series`. Pattern: ^[A-Za-z0-9]+$.  |
| `symbol` | string | yes | NSE ticker symbol, e.g. RELIANCE, TCS, M&M, BAJAJ-AUTO (case-insensitive). Pattern: ^[A-Za-z0-9&\-]+$.  |
| `to_date` | string |  | End date (inclusive). Defaults to today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from_date` | string |  | Start date (inclusive). Defaults to 30 days before to_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

The NSE India Historical Prices API returns daily end-of-day OHLCV trading data for a specified equity and trading series. It requires an NSE stock symbol and accepts optional parameters for the series and an inclusive date range up to 366 days. By default, it retrieves the last 30 days of trading records sorted from newest to oldest.

### Use cases

- Charting historical daily price action and moving averages for NSE-listed equities.
- Analyzing historical trading volumes and total turnover values over a specific date range.
- Auditing past trade statistics, including VWAP and trade counts, against execution benchmarks.
- Validating split- or corporate-action-adjusted price histories using rolling 52-week high and low markers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nseindia/historical-prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "RELIANCE"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from_date` | string | No | Start date (inclusive). Defaults to 30 days before to_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `series` | string | No | Trading series such as EQ (default), BE, T0. `quote` lists `active_series`. Pattern: ^[A-Za-z0-9]+$. |
| `symbol` | string | Yes | NSE ticker symbol, e.g. RELIANCE, TCS, M&M, BAJAJ-AUTO (case-insensitive). Pattern: ^[A-Za-z0-9&\-]+$. |
| `to_date` | string | No | End date (inclusive). Defaults to today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "country": "IN",
  "currency": "INR",
  "exchange": "NSE",
  "from_date": "2026-11-28",
  "observed_at_ms": 1798474535519,
  "rows": [
    {
      "close": 1230.4,
      "date": "2026-12-28",
      "high": 1237.7,
      "last": 1230.4,
      "low": 1220.1,
      "open": 1228,
      "previous_close": 1228.8,
      "series": "EQ",
      "trades": 106684,
      "value": 8981610059.4,
      "volume": 7298496,
      "vwap": 1230.61,
      "week52_high": 1611.8,
      "week52_low": 1152.2
    }
  ],
  "series": "EQ",
  "source_url": "https://www.nseindia.com/api/NextApi/apiClient/GetQuoteApi?functionName=getHistoricalTradeData&symbol=RELIANCE&series=EQ&fromDate=28-11-2026&toDate=28-12-2026",
  "symbol": "RELIANCE",
  "to_date": "2026-12-28"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of daily trading records returned in the rows array. |
| `rows[].date` | Trading session date formatted as YYYY-MM-DD. |
| `rows[].open` | Opening trade price for the session in INR. |
| `rows[].high` | Highest recorded price during the trading session in INR. |
| `rows[].low` | Lowest recorded price during the trading session in INR. |
| `rows[].close` | Final closing price for the session in INR. |
| `rows[].volume` | Total number of shares traded during the session. |
| `rows[].value` | Total traded turnover value for the session in INR. |
| `rows[].vwap` | Volume-weighted average price for the session in INR. |
| `rows[].trades` | Total count of executed trade transactions during the session. |

### Notes

- Dates must follow the YYYY-MM-DD format, and the requested span between from_date and to_date cannot exceed 366 days per query.
- Trading series defaults to EQ; alternative series can be determined using [nseindia/quote](quote.md).
- Queries covering only non-trading periods such as weekends and market holidays return an empty rows array with a count of 0.
- Data comes from NSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nseindia/historical-prices.json`](../../../catalog/models/nseindia/historical-prices.json) · Store page: https://www.sandbase.ai/model/nseindia/historical-prices
