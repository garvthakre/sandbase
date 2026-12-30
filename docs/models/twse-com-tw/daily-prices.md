# Taiwan Stock Exchange Daily Prices API: pricing, parameters and code examples

`twse-com-tw/daily-prices` · data API · Taiwan Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twse-com-tw%2Fdaily-prices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Historical daily execution prices for a stock or ETF.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fdaily-prices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fdaily-prices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twse-com-tw/daily-prices", "month": "2024-11", "stock_no": "00631L"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twse-com-tw/daily-prices', {'month': '2024-11', 'stock_no': '00631L'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twse-com-tw/daily-prices", {
  "month": "2024-11",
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
	result, err := c.Run(ctx, "twse-com-tw/daily-prices", sandbase.Params{
		"month": "2024-11",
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

Same call via the path form: `POST /v1/api/twse-com-tw/daily-prices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `month` | string | yes | First (or only) calendar month, YYYY-MM. Pattern: ^[0-9]{4}-[0-9]{2}$.  |
| `stock_no` | string | yes | TWSE security code as the exchange states it, e.g. 0050, 00631L, 00632R, 2330. Case-insensitive; normalized to upper case. Pattern: ^[0-9A-Za-z]{4,6}$.  |
| `through_month` | string |  | Last calendar month, inclusive; at most 12 months after `month`. Defaults to `month`. Pattern: ^[0-9]{4}-[0-9]{2}$.  |

## Details

This API returns unadjusted daily trading data for a single Taiwan Stock Exchange (TWSE) security across one or more calendar months. It requires a security code and a starting month in YYYY-MM format, with an optional ending month parameter. Outputs include daily open, high, low, and close prices, trading volume, transaction counts, and turnover value in TWD.

### Use cases

- Retrieve historical daily OHLC execution prices for backtesting trading strategies on TWSE stocks and ETFs.
- Monitor daily trading liquidity by evaluating trade counts, share volume, and total turnover value.
- Identify corporate action anomalies by checking price movement flags and signs against raw close prices.
- Extract complete monthly trading records for end-of-month portfolio valuation and accounting reconciliations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twse-com-tw/daily-prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"month": "2024-11", "stock_no": "00631L"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `month` | string | Yes | First (or only) calendar month, YYYY-MM. Pattern: ^[0-9]{4}-[0-9]{2}$. |
| `stock_no` | string | Yes | TWSE security code as the exchange states it, e.g. 0050, 00631L, 00632R, 2330. Case-insensitive; normalized to upper case. Pattern: ^[0-9A-Za-z]{4,6}$. |
| `through_month` | string | No | Last calendar month, inclusive; at most 12 months after `month`. Defaults to `month`. Pattern: ^[0-9]{4}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 21,
  "currency": "TWD",
  "exchange": "TWSE",
  "month": "2024-11",
  "months_fetched": 1,
  "name": "元大台灣50正2",
  "notes": [
    "符號說明:+/-/X表示漲/跌/不比價"
  ],
  "observed_at_ms": 1798474889353,
  "rows": [
    {
      "change": -2.4,
      "change_sign": "-",
      "close": 236.65,
      "date": "2024-11-01",
      "high": 237.75,
      "low": 227.5,
      "mark": null,
      "open": 227.95,
      "transactions": 11037,
      "value": 1957651584,
      "volume": 8446363
    }
  ],
  "source_urls": [
    "https://www.twse.com.tw/rwd/zh/afterTrading/STOCK_DAY?date=20241101&stockNo=00631L&response=json"
  ],
  "stock_no": "00631L",
  "through_month": "2024-11"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `stock_no` | The TWSE security code corresponding to the requested security, such as 00631L or 2330. |
| `name` | The official name of the security in Traditional Chinese. |
| `month` | The starting calendar month of the queried data range in YYYY-MM format. |
| `through_month` | The ending calendar month of the queried data range in YYYY-MM format. |
| `rows[].date` | The trading date for the record formatted as YYYY-MM-DD. |
| `rows[].open` | The opening traded price in TWD. |
| `rows[].close` | The final executed closing price of the day in TWD. |
| `rows[].change_sign` | The directional sign of the daily price change, such as '+' or '-'. |
| `rows[].volume` | The total number of shares traded during the session across standard, odd-lot, and after-hours trading. |
| `rows[].value` | The total aggregate transaction value for the day in TWD. |

### Notes

- The stock_no parameter accepts 4 to 6 alphanumeric characters and is normalized to uppercase.
- Dates are queried by month (YYYY-MM), and through_month must be within 12 consecutive months of month.
- Prices are raw and unadjusted for corporate events; cross-reference with [twse-com-tw/etf-splits](etf-splits.md) and [twse-com-tw/ex-dividends](ex-dividends.md) to account for distribution and split adjustments.
- Data comes from Taiwan Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twse-com-tw/daily-prices.json`](../../../catalog/models/twse-com-tw/daily-prices.json) · Store page: https://www.sandbase.ai/model/twse-com-tw/daily-prices
