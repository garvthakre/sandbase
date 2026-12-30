# Taiwan Stock Exchange ETF Daily Summary API: pricing, parameters and code examples

`twse-com-tw/etf-daily-summary` · data API · Taiwan Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twse-com-tw%2Fetf-daily-summary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Whole-ETF-market snapshot for one date; empty on non-trading days.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fetf-daily-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fetf-daily-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twse-com-tw/etf-daily-summary", "date": "2024-11-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twse-com-tw/etf-daily-summary', {'date': '2024-11-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twse-com-tw/etf-daily-summary", {
  "date": "2024-11-01"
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
	result, err := c.Run(ctx, "twse-com-tw/etf-daily-summary", sandbase.Params{
		"date": "2024-11-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twse-com-tw/etf-daily-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string | yes | Trading day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `limit` | number |  | Rows to return.  |
| `offset` | number |  | Rows to skip, for paging.  |

## Details

This API returns a daily trading summary of all exchange-traded funds (ETFs) listed on the Taiwan Stock Exchange (TWSE) for a specified date. Each record includes open, high, low, and close prices, price changes, transaction counts, trade volume, and total trade value. Requests require a target date in YYYY-MM-DD format, with optional limit and offset parameters for pagination.

### Use cases

- Capturing end-of-day market snapshots for all Taiwan-listed ETFs on a specific trading date.
- Ranking daily ETF market activity by trade volume, transaction value, or trade count.
- Ingesting daily OHLC and net price changes into historical market data stores.
- Calculating daily aggregate market turnover across all exchange-listed ETFs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twse-com-tw/etf-daily-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2024-11-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | Yes | Trading day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows to return. |
| `offset` | number | No | Rows to skip, for paging. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 175,
  "currency": "TWD",
  "date": "2024-11-01",
  "etfs": [
    {
      "change": -1.3,
      "close": 190.5,
      "code": "0050",
      "high": 190.55,
      "low": 185.95,
      "name": "元大台灣50",
      "open": 186.15,
      "transactions": 31562,
      "value": 3965634116,
      "volume": 21072030
    }
  ],
  "exchange": "TWSE",
  "next_offset": null,
  "observed_at_ms": 1798474890428,
  "offset": 0,
  "source_url": "https://www.twse.com.tw/rwd/zh/ETFReport/ETFDaily?date=20241101&response=json",
  "total": {
    "transactions": 550784,
    "value": 38271427065,
    "volume": 1792491721
  },
  "total_count": 175
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date` | Trading day of the report in YYYY-MM-DD format. |
| `currency` | Currency code for all price and transaction value fields (e.g., TWD). |
| `etfs[].code` | Unique ticker symbol or security code identifying the ETF. |
| `etfs[].name` | Official name of the ETF in Traditional Chinese. |
| `etfs[].close` | Final traded price of the ETF at market close in TWD. |
| `etfs[].change` | Net price change relative to the previous trading day's closing price. |
| `etfs[].volume` | Total number of ETF shares traded during the day. |
| `etfs[].value` | Total monetary value of all completed trades in TWD. |
| `total.value` | Aggregate trading value across all listed ETFs for the day in TWD. |
| `total_count` | Total number of ETFs listed and reported for the trading session. |

### Notes

- Dates must follow the YYYY-MM-DD pattern; queries on weekends, holidays, and non-trading days return empty records.
- Responses paginate via `limit` and `offset`, where `next_offset` provides the cursor for the subsequent page or returns null when complete.
- You can verify market operating dates prior to querying by using the [twse-com-tw/trading-calendar](trading-calendar.md) API.
- To obtain directory information and metadata for listed funds, consult [twse-com-tw/list-etfs](list-etfs.md).
- Data comes from Taiwan Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twse-com-tw/etf-daily-summary.json`](../../../catalog/models/twse-com-tw/etf-daily-summary.json) · Store page: https://www.sandbase.ai/model/twse-com-tw/etf-daily-summary
