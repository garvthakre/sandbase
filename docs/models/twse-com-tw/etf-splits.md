# Taiwan Stock Exchange Etf Splits API: pricing, parameters and code examples

`twse-com-tw/etf-splits` · data API · Taiwan Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twse-com-tw%2Fetf-splits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Corporate actions that change an ETF's raw price level; join on code and resume_date with daily_prices rows marked **.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fetf-splits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fetf-splits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twse-com-tw/etf-splits", "end_date": "2025-12-31", "start_date": "2024-11-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twse-com-tw/etf-splits', {'end_date': '2025-12-31', 'start_date': '2024-11-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twse-com-tw/etf-splits", {
  "end_date": "2025-12-31",
  "start_date": "2024-11-01"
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
	result, err := c.Run(ctx, "twse-com-tw/etf-splits", sandbase.Params{
		"end_date": "2025-12-31",
		"start_date": "2024-11-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twse-com-tw/etf-splits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end_date` | string | yes | Latest resume-trading date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `stock_no` | string |  | Optional: keep only this ETF's records (client-side filter; the exchange returns all ETFs). Pattern: ^[0-9A-Za-z]{4,6}$.  |
| `start_date` | string | yes | Earliest resume-trading date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

The Taiwan Stock Exchange Etf Splits API returns records of ETF split and reverse-split corporate actions for funds resuming trading within a specified date range. Each record includes the resumption date, last closing price before trading was halted, opening reference price, and resumption-day price limits. Requests require start and end dates in YYYY-MM-DD format, with an optional parameter to filter by ETF code.

### Use cases

- Adjusting historical ETF price series to account for structural price level shifts caused by splits and reverse splits.
- Reconciling split-adjusted trading sessions by joining records on security code and resume date with rows marked with asterisks in [twse-com-tw/daily-prices](daily-prices.md).
- Verifying daily upper and lower price band limits set for an ETF's first trading session following a corporate action.
- Updating portfolio accounting systems with the official reference prices established for post-split trading.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twse-com-tw/etf-splits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"end_date": "2025-12-31", "start_date": "2024-11-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | Yes | Latest resume-trading date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `start_date` | string | Yes | Earliest resume-trading date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `stock_no` | string | No | Optional: keep only this ETF's records (client-side filter; the exchange returns all ETFs). Pattern: ^[0-9A-Za-z]{4,6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "currency": "TWD",
  "end_date": "2025-12-31",
  "exchange": "TWSE",
  "notes": [
    "開盤競價基準：取最接近恢復買賣參考價之檔位價。"
  ],
  "observed_at_ms": 1798474889234,
  "source_url": "https://www.twse.com.tw/rwd/zh/split/TWTCAU?startDate=20241101&endDate=20251231&response=json",
  "splits": [
    {
      "action": "反分割",
      "action_type": "reverse_split",
      "code": "00632R",
      "last_close": 3.28,
      "limit_down": 20.67,
      "limit_up": 25.25,
      "name": "元大台灣50反1",
      "opening_reference": 22.96,
      "reference_price": 22.96,
      "resume_date": "2024-12-11"
    }
  ],
  "start_date": "2024-11-01",
  "stock_no": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of split and reverse-split records returned for the specified date range. |
| `splits[].code` | Security ticker symbol for the ETF on the Taiwan Stock Exchange. |
| `splits[].action_type` | Standardized corporate action classification, returning values such as split or reverse_split. |
| `splits[].resume_date` | Date on which trading of the ETF resumed following the corporate action, formatted as YYYY-MM-DD. |
| `splits[].last_close` | Closing price of the ETF on the final trading day prior to the split-related halt, denominated in TWD. |
| `splits[].reference_price` | Adjusted benchmark price calculated for trading resumption, denominated in TWD. |
| `splits[].opening_reference` | Opening auction reference price set for the resumption trading session, denominated in TWD. |
| `splits[].limit_up` | Maximum allowable trading price on the resumption date, denominated in TWD. |
| `splits[].limit_down` | Minimum allowable trading price on the resumption date, denominated in TWD. |

### Notes

- Both `start_date` and `end_date` are required and must conform to the `YYYY-MM-DD` date format.
- The `stock_no` parameter is an optional 4- to 6-character alphanumeric filter to restrict results to a single ETF.
- Resumption records can be combined with trading volume and price data from [twse-com-tw/daily-prices](daily-prices.md) using `code` and `resume_date`.
- Data comes from Taiwan Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twse-com-tw/etf-splits.json`](../../../catalog/models/twse-com-tw/etf-splits.json) · Store page: https://www.sandbase.ai/model/twse-com-tw/etf-splits
