# BSE India Get Price History API: pricing, parameters and code examples

`bseindia/get-price-history` · data API · BSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bseindia%2Fget-price-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Past prices and volumes for a scrip between two dates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Fget-price-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Fget-price-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bseindia/get-price-history", "from_date": "2026-08-01", "scripcode": "500325", "to_date": "2026-09-23"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bseindia/get-price-history', {'from_date': '2026-08-01', 'scripcode': '500325', 'to_date': '2026-09-23'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bseindia/get-price-history", {
  "from_date": "2026-08-01",
  "scripcode": "500325",
  "to_date": "2026-09-23"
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
	result, err := c.Run(ctx, "bseindia/get-price-history", sandbase.Params{
		"from_date": "2026-08-01",
		"scripcode": "500325",
		"to_date": "2026-09-23",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bseindia/get-price-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to_date` | string | yes | End date, YYYY-MM-DD, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from_date` | string | yes | Start date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `scripcode` | string | yes | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$.  |
| `granularity` | string |  | D daily, M monthly, Y yearly rows.  |

## Details

This API returns historical price and trading volume data for a single Bombay Stock Exchange (BSE) equity over a specified time window. It requires a 6-digit scrip code along with inclusive start and end dates formatted as YYYY-MM-DD. The response includes open, high, low, close (OHLC) values, turnover, weighted average price, and delivery statistics across daily, monthly, or yearly intervals.

### Use cases

- Calculating technical indicators and moving averages for algorithmic trading backtests.
- Analyzing delivery percentage trends to identify accumulation patterns versus intraday speculation.
- Populating historical candlestick and OHLC charts for stock analysis dashboards.
- Auditing historical trading volume and total turnover across custom reporting windows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bseindia/get-price-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"from_date": "2026-08-01", "scripcode": "500325", "to_date": "2026-09-23"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from_date` | string | Yes | Start date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `granularity` | string | No | D daily, M monthly, Y yearly rows. |
| `scripcode` | string | Yes | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$. |
| `to_date` | string | Yes | End date, YYYY-MM-DD, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 31,
  "currency": "INR",
  "granularity": "D",
  "name": "Reliance Industries Ltd",
  "observed_at_ms": 1798474662112,
  "period_from": "2026-08-01",
  "period_to": "2026-09-23",
  "prices": [
    {
      "close": 1247.05,
      "date": "23/09/26",
      "delivery_pct": 59.53,
      "delivery_qty": 333778,
      "high": 1253.05,
      "iso_date": "2026-09-23T00:00:00",
      "low": 1239.2,
      "open": 1241.8,
      "trades": 18202,
      "turnover": 699214048,
      "volume": 560680,
      "wap": 1247.08
    }
  ],
  "scripcode": "500325",
  "security_id": "RELIANCE",
  "url": "https://www.bseindia.com/stock-share-price/reliance-industries-ltd/reliance/500325/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of price records returned for the specified date range. |
| `currency` | Currency of the price and turnover values, such as INR. |
| `prices[].iso_date` | Timestamp of the trading interval in ISO 8601 format (YYYY-MM-DDTHH:MM:SS). |
| `prices[].open` | Opening price of the stock during the period in INR. |
| `prices[].high` | Highest traded price during the period in INR. |
| `prices[].low` | Lowest traded price during the period in INR. |
| `prices[].close` | Closing price of the stock for the period in INR. |
| `prices[].wap` | Volume-weighted average price for the trading period in INR. |
| `prices[].volume` | Total number of shares traded during the period. |
| `prices[].turnover` | Total value of all executed trades during the period in INR. |

### Notes

- Both `from_date` and `to_date` must strictly follow the `YYYY-MM-DD` format, with `to_date` being inclusive.
- The `scripcode` must be a valid 6-digit identifier; find codes by symbol or company name via [bseindia/search-securities](search-securities.md).
- The `granularity` parameter accepts `D` for daily, `M` for monthly, or `Y` for yearly aggregations.
- To retrieve real-time snapshot pricing rather than historical series, use [bseindia/get-quote](get-quote.md).
- Data comes from BSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bseindia/get-price-history.json`](../../../catalog/models/bseindia/get-price-history.json) · Store page: https://www.sandbase.ai/model/bseindia/get-price-history
