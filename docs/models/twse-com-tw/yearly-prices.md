# Taiwan Stock Exchange Yearly Prices API: pricing, parameters and code examples

`twse-com-tw/yearly-prices` · data API · Taiwan Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twse-com-tw%2Fyearly-prices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Long-run annual summary for a security in one call.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fyearly-prices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fyearly-prices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twse-com-tw/yearly-prices", "stock_no": "00631L"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twse-com-tw/yearly-prices', {'stock_no': '00631L'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twse-com-tw/yearly-prices", {
  "stock_no": "00631L"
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
	result, err := c.Run(ctx, "twse-com-tw/yearly-prices", sandbase.Params{
		"stock_no": "00631L",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twse-com-tw/yearly-prices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `stock_no` | string | yes | TWSE security code as the exchange states it, e.g. 0050, 00631L, 00632R, 2330. Case-insensitive; normalized to upper case. Pattern: ^[0-9A-Za-z]{4,6}$.  |

## Details

This API returns year-by-year trading summaries for a single security across its entire listing history on the Taiwan Stock Exchange. Each yearly record includes total trading volume, transaction value, total trade count, annual high and low prices with dates, and the average closing price. Requests require a single parameter: the security code (stock_no).

### Use cases

- Analyze multi-year trading volume and turnover trends for a stock or ETF.
- Retrieve the historical all-time high and low prices and their exact occurrence dates.
- Calculate long-term annual price performance using annual average closing values.
- Benchmark annual liquidity trends by tracking yearly transaction counts over a security's lifetime.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twse-com-tw/yearly-prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"stock_no": "00631L"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `stock_no` | string | Yes | TWSE security code as the exchange states it, e.g. 0050, 00631L, 00632R, 2330. Case-insensitive; normalized to upper case. Pattern: ^[0-9A-Za-z]{4,6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 12,
  "currency": "TWD",
  "exchange": "TWSE",
  "name": "元大台灣50正2",
  "notes": [
    "本統計資訊含一般、零股、盤後定價、鉅額交易，不含拍賣、標購。"
  ],
  "observed_at_ms": 1798474896041,
  "period_high": {
    "date": "2025-12-31",
    "price": 364
  },
  "period_low": {
    "date": "2015-08-24",
    "price": 13.47
  },
  "rows": [
    {
      "average_close": 20.68,
      "high": 21.76,
      "high_date": "2014-12-30",
      "low": 19.48,
      "low_date": "2014-12-17",
      "transactions": 29023,
      "value": 5053523704,
      "volume": 245749985,
      "year": 2014
    }
  ],
  "source_url": "https://www.twse.com.tw/rwd/zh/afterTrading/FMNPTK?stockNo=00631L&response=json",
  "stock_no": "00631L"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `stock_no` | The normalized, uppercase Taiwan Stock Exchange security code. |
| `count` | Total number of annual rows returned for the security. |
| `period_high.price` | The highest price recorded across the entire listing history, denominated in the local currency (TWD). |
| `period_high.date` | The calendar date on which the historical high occurred, formatted as YYYY-MM-DD. |
| `period_low.price` | The lowest price recorded across the entire listing history, denominated in the local currency (TWD). |
| `rows[].year` | The four-digit calendar year represented by the summary row. |
| `rows[].average_close` | Average closing price across all trading days in the year, in TWD. |
| `rows[].high` | The highest trade price reached during the specified year in TWD. |
| `rows[].volume` | Total number of shares or units traded during the year. |
| `rows[].value` | Total turnover value traded during the year in TWD. |

### Notes

- The stock_no parameter requires an alphanumeric string of 4 to 6 characters (e.g., 0050, 00631L, 2330) and is case-insensitive.
- All available historical listing years are returned in a single response without pagination.
- For granular month-level or day-level price breakdowns, use [twse-com-tw/monthly-prices](monthly-prices.md) or [twse-com-tw/daily-prices](daily-prices.md).
- Data comes from Taiwan Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twse-com-tw/yearly-prices.json`](../../../catalog/models/twse-com-tw/yearly-prices.json) · Store page: https://www.sandbase.ai/model/twse-com-tw/yearly-prices
