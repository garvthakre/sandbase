# Eastmoney data center Broker Branch Trades API: pricing, parameters and code examples

`data-eastmoney/broker-branch-trades` · data API · Eastmoney data center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eastmoney-data-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-eastmoney%2Fbroker-branch-trades#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Follow a broker seat from leaderboard_stock (`dept_code`) across time.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fbroker-branch-trades#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fbroker-branch-trades#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-eastmoney/broker-branch-trades", "dept_code": "10634757"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-eastmoney/broker-branch-trades', {'dept_code': '10634757'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-eastmoney/broker-branch-trades", {
  "dept_code": "10634757"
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
	result, err := c.Run(ctx, "data-eastmoney/broker-branch-trades", sandbase.Params{
		"dept_code": "10634757",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-eastmoney/broker-branch-trades` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (datacenter pageNumber).  |
| `dept_code` | string | yes | Broker branch id (OPERATEDEPT_CODE), e.g. 10025390. Pattern: ^[0-9]{1,12}$.  |
| `page_size` | number |  | Rows per page (datacenter pageSize), 1-500.  |

## Details

This API returns the historical dragon-and-tiger leaderboard trading activity for a specific broker branch seat (营业部), sorted from newest to oldest. It requires a numeric broker branch code (`dept_code`) and supports optional pagination parameters. Each record includes trade amounts, daily price changes, listing explanations, and subsequent post-trade returns.

### Use cases

- Track all historical dragon-and-tiger board appearances for a specific broker seat over time.
- Evaluate post-listing stock performance across various time horizons after a broker branch enters a position.
- Identify which stocks a broker branch is actively buying or selling on a given trading date.
- Calculate historical net capital flows and positioning for institutional or proprietary trading desks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-eastmoney/broker-branch-trades" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dept_code": "10634757"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dept_code` | string | Yes | Broker branch id (OPERATEDEPT_CODE), e.g. 10025390. Pattern: ^[0-9]{1,12}$. |
| `page` | number | No | 1-based page number (datacenter pageNumber). |
| `page_size` | number | No | Rows per page (datacenter pageSize), 1-500. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dept_code": "10634757",
  "dept_code_old": "80601499",
  "dept_name": "深股通专用",
  "dept_name_abbr": "深股通专用",
  "observed_at_ms": 1798474670068,
  "page": 1,
  "page_size": 50,
  "pages": 428,
  "rows": [
    {
      "buy": 12097414,
      "change_pct": -10.0291,
      "code": "002467",
      "explanation": "日跌幅偏离值达到7%的前5只证券",
      "name": "二六三",
      "net": -24960169.04,
      "return_d10_pct": null,
      "return_d1_pct": null,
      "return_d20_pct": null,
      "return_d2_pct": null,
      "return_d30_pct": null,
      "return_d3_pct": null,
      "return_d5_pct": null,
      "secucode": "002467.SZ",
      "sell": 37057583.04,
      "source_url": "https://data.eastmoney.com/stock/lhb/002467.html",
      "trade_date": "2026-12-28"
    }
  ],
  "total": 21372
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dept_code` | The unique numeric identifier of the broker branch seat. |
| `dept_name` | The full name of the broker branch or dedicated trading seat. |
| `rows[].trade_date` | The date when the trade appeared on the leaderboard, in YYYY-MM-DD format. |
| `rows[].secucode` | The stock symbol with exchange suffix (e.g., 002467.SZ). |
| `rows[].buy` | Total buy amount executed by the broker branch for this stock, denominated in RMB. |
| `rows[].sell` | Total sell amount executed by the broker branch for this stock, denominated in RMB. |
| `rows[].net` | Net transaction value (buy minus sell) executed by the seat, denominated in RMB. |
| `rows[].change_pct` | The percentage price change of the stock on the trading date. |
| `rows[].explanation` | The regulatory reason for the stock appearing on the daily leaderboard. |
| `rows[].return_d1_pct` | The percentage return of the stock 1 trading day after the listing date, or null if not yet available. |

### Notes

- Use `dept_code` obtained from [data-eastmoney/leaderboard-stock](leaderboard-stock.md) or [data-eastmoney/broker-branch-rankings](broker-branch-rankings.md) as the branch identifier.
- Pagination uses 1-based indexing via `page`, with `page_size` supporting values from 1 to 500.
- Subsequent performance fields (`return_d1_pct` through `return_d30_pct`) are null for recent trades that have not yet reached the respective time horizons.
- Data comes from Eastmoney data center and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-eastmoney/broker-branch-trades.json`](../../../catalog/models/data-eastmoney/broker-branch-trades.json) · Store page: https://www.sandbase.ai/model/data-eastmoney/broker-branch-trades
