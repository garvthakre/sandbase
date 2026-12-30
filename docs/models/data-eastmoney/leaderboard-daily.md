# Eastmoney data center Leaderboard Daily API: pricing, parameters and code examples

`data-eastmoney/leaderboard-daily` · data API · Eastmoney data center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eastmoney-data-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-eastmoney%2Fleaderboard-daily#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which stocks made the 龙虎榜 on a given day.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fleaderboard-daily#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fleaderboard-daily#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-eastmoney/leaderboard-daily", "date": "2026-09-24"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-eastmoney/leaderboard-daily', {'date': '2026-09-24'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-eastmoney/leaderboard-daily", {
  "date": "2026-09-24"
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
	result, err := c.Run(ctx, "data-eastmoney/leaderboard-daily", sandbase.Params{
		"date": "2026-09-24",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-eastmoney/leaderboard-daily` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string | yes | Trading day, YYYY-MM-DD (China trading calendar). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page` | number |  | 1-based page number (datacenter pageNumber).  |
| `order` | string |  | Order.  |
| `date_to` | string |  | Optional end of a date range (inclusive); defaults to `date`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `sort_by` | string |  | Datacenter column to sort by.  |
| `page_size` | number |  | Rows per page (datacenter pageSize), 1-500.  |

## Details

This API returns the daily Chinese stock exchange brokerage leaderboard (龙虎榜) records for a single trading day or an inclusive date range. It provides listed securities, triggering criteria explanations, transaction totals, and forward multi-day returns. Requests require a trading date in `YYYY-MM-DD` format with optional pagination and range parameters.

### Use cases

- Identify which stocks qualified for exchange leaderboard disclosures on a given trading day.
- Screen for stocks with the highest net buying volume by disclosed top brokerage and institutional seats.
- Evaluate historical post-leaderboard performance using forward 1-, 2-, 5-, and 10-day return percentages.
- Extract security codes and dates to query individual brokerage seat breakdowns using [data-eastmoney/leaderboard-stock](leaderboard-stock.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-eastmoney/leaderboard-daily" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-09-24"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | Yes | Trading day, YYYY-MM-DD (China trading calendar). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Optional end of a date range (inclusive); defaults to `date`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `order` | string | No | Order. |
| `page` | number | No | 1-based page number (datacenter pageNumber). |
| `page_size` | number | No | Rows per page (datacenter pageSize), 1-500. |
| `sort_by` | string | No | Datacenter column to sort by. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "2026-09-24",
  "date_to": "2026-09-24",
  "observed_at_ms": 1798474669011,
  "page": 1,
  "page_size": 50,
  "pages": 2,
  "rows": [
    {
      "billboard_buy_amount": 234403387,
      "billboard_deal_amount": 351727941,
      "billboard_net_amount": 117078833,
      "billboard_sell_amount": 117324554,
      "change_pct": 7.6019,
      "close_price": 13.73,
      "code": "000504",
      "deal_ratio_pct": 23.062728754817,
      "explanation": "日振幅值达到15%的前5只证券",
      "float_market_cap": 4518850524.54,
      "name": "南华生物",
      "net_ratio_pct": 7.676835001316,
      "return_d10_pct": -28.91478514,
      "return_d1_pct": -9.97815004,
      "return_d2_pct": -17.77130371,
      "return_d5_pct": -14.12964312,
      "secucode": "000504.SZ",
      "security_type_code": "058001001",
      "source_url": "https://data.eastmoney.com/stock/lhb/000504.html",
      "summary": "2家机构买入，成功率42.58%",
      "trade_date": "2026-09-24",
      "turnover_amount": 1525092476,
      "turnover_rate_pct": 35.0013
    }
  ],
  "total": 81
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of leaderboard records matching the date filter across all pages. |
| `rows[].code` | Six-digit security ticker symbol without exchange suffix. |
| `rows[].secucode` | Security ticker symbol with exchange identifier (such as .SZ or .SH). |
| `rows[].explanation` | Specific trading anomaly criterion that triggered the leaderboard listing, such as high turnover or price deviation. |
| `rows[].close_price` | Closing price of the stock on the trading day in RMB. |
| `rows[].change_pct` | Price percentage change of the security on the listing date. |
| `rows[].billboard_net_amount` | Net capital flow in RMB across the disclosed leaderboard seats (buy amount minus sell amount). |
| `rows[].turnover_rate_pct` | Daily turnover rate of the stock expressed as a percentage. |
| `rows[].return_d1_pct` | Subsequent 1-day percentage price return following the leaderboard appearance. |

### Notes

- Dates must use `YYYY-MM-DD` format matching the China mainland trading calendar; weekends and public holidays return an empty `rows` list.
- A single stock may appear multiple times on the same trading day if it met more than one leaderboard qualification rule.
- Pagination is 1-based using `page`, with `page_size` supporting values between 1 and 500.
- Pass `code` and `trade_date` into [data-eastmoney/leaderboard-stock](leaderboard-stock.md) to inspect specific buying and selling branch seats.
- Data comes from Eastmoney data center and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-eastmoney/leaderboard-daily.json`](../../../catalog/models/data-eastmoney/leaderboard-daily.json) · Store page: https://www.sandbase.ai/model/data-eastmoney/leaderboard-daily
