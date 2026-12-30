# Taiwan Stock Exchange Monthly Prices API: pricing, parameters and code examples

`twse-com-tw/monthly-prices` · data API · Taiwan Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twse-com-tw%2Fmonthly-prices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Month-by-month summary for a security; one call per year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fmonthly-prices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fmonthly-prices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twse-com-tw/monthly-prices", "stock_no": "00632R", "year": 2025}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twse-com-tw/monthly-prices', {'stock_no': '00632R', 'year': 2025})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twse-com-tw/monthly-prices", {
  "stock_no": "00632R",
  "year": 2025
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
	result, err := c.Run(ctx, "twse-com-tw/monthly-prices", sandbase.Params{
		"stock_no": "00632R",
		"year": 2025,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twse-com-tw/monthly-prices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number | yes | Gregorian year.  |
| `stock_no` | string | yes | TWSE security code as the exchange states it, e.g. 0050, 00631L, 00632R, 2330. Case-insensitive; normalized to upper case. Pattern: ^[0-9A-Za-z]{4,6}$.  |

## Details

This API returns monthly trading metrics for a single Taiwan Stock Exchange (TWSE) listed security across a designated calendar year. Each call requires a valid security code and a four-digit Gregorian year. The response provides monthly aggregated trade volume, trade value, transaction counts, price extremes, and volume-weighted average prices.

### Use cases

- Analyzing historical monthly price ranges and volatility for a specific stock or ETF over a calendar year.
- Tracking shifts in monthly trading volume and share turnover rates to gauge liquidity trends.
- Backfilling macro-level monthly performance charts without parsing and aggregating daily market data.
- Validating monthly high and low execution boundaries for financial reporting and portfolio audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twse-com-tw/monthly-prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"stock_no": "00632R", "year": 2025}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `stock_no` | string | Yes | TWSE security code as the exchange states it, e.g. 0050, 00631L, 00632R, 2330. Case-insensitive; normalized to upper case. Pattern: ^[0-9A-Za-z]{4,6}$. |
| `year` | number | Yes | Gregorian year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 12,
  "currency": "TWD",
  "exchange": "TWSE",
  "name": "元大台灣50反1",
  "notes": [
    "本統計資訊含一般、零股、盤後定價、鉅額交易，不含拍賣、標購。"
  ],
  "observed_at_ms": 1798477779030,
  "rows": [
    {
      "high": 23.42,
      "low": 22.02,
      "month": 1,
      "transactions": 61396,
      "turnover_pct": 30.28,
      "value": 7867526754,
      "volume": 345159886,
      "weighted_average": 22.79,
      "year": 2025
    }
  ],
  "source_url": "https://www.twse.com.tw/rwd/zh/afterTrading/FMSRFK?date=20250101&stockNo=00632R&response=json",
  "stock_no": "00632R",
  "year": 2025
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | Official Chinese name of the requested security. |
| `currency` | Currency of the traded values and prices, typically TWD. |
| `rows[].month` | Calendar month represented as an integer from 1 to 12. |
| `rows[].high` | Highest price traded during the month in the stated currency. |
| `rows[].low` | Lowest price traded during the month in the stated currency. |
| `rows[].weighted_average` | Volume-weighted average trading price for the month. |
| `rows[].transactions` | Total count of executed transactions recorded during the month. |
| `rows[].volume` | Total number of shares traded during the month. |
| `rows[].value` | Total trade value transacted in the stated currency during the month. |
| `rows[].turnover_pct` | Share turnover rate for the month expressed as a percentage. |

### Notes

- The `stock_no` parameter accepts four to six alphanumeric characters and is normalized to uppercase.
- The `year` parameter expects a standard Gregorian calendar year (such as 2025) rather than the Republic of China (ROC) calendar format.
- For day-level granularity within a month, query [twse-com-tw/daily-prices](daily-prices.md); for multi-year high-level history, use [twse-com-tw/yearly-prices](yearly-prices.md).
- Data comes from Taiwan Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twse-com-tw/monthly-prices.json`](../../../catalog/models/twse-com-tw/monthly-prices.json) · Store page: https://www.sandbase.ai/model/twse-com-tw/monthly-prices
