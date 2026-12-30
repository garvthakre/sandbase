# Eastmoney data center Leaderboard Stock History API: pricing, parameters and code examples

`data-eastmoney/leaderboard-stock-history` · data API · Eastmoney data center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eastmoney-data-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-eastmoney%2Fleaderboard-stock-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

How often and when a stock has been on the leaderboard; chain each `trade_date` into leaderboard_stock.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fleaderboard-stock-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fleaderboard-stock-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-eastmoney/leaderboard-stock-history", "code": "000504"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-eastmoney/leaderboard-stock-history', {'code': '000504'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-eastmoney/leaderboard-stock-history", {
  "code": "000504"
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
	result, err := c.Run(ctx, "data-eastmoney/leaderboard-stock-history", sandbase.Params{
		"code": "000504",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-eastmoney/leaderboard-stock-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | 6-digit A-share security code as Eastmoney spells it, e.g. 000504 or 600519. Pattern: ^[0-9]{6}$.  |
| `page` | number |  | 1-based page number (datacenter pageNumber).  |
| `page_size` | number |  | Rows per page (datacenter pageSize), 1-1000.  |

## Details

This API returns the historical dates on which a specific A-share security appeared on the Dragon and Tiger (龙虎榜) leaderboard, ordered newest first. It also delivers rolling 1-, 3-, and 6-month appearance frequency, average post-appearance return percentages, and current quote metrics. Queries require a 6-digit security code and accept optional pagination parameters.

### Use cases

- Track the historical frequency and timing of a stock's appearances on the daily leaderboard.
- Extract historical leaderboard trading dates to feed into the [data-eastmoney/leaderboard-stock](leaderboard-stock.md) API for detailed seat-level transaction data.
- Assess post-appearance price performance over 1-, 3-, and 6-month windows for a target security.
- Monitor recent retail and institutional focus on a stock alongside circulating market capitalization and turnover rate.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-eastmoney/leaderboard-stock-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "000504"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | 6-digit A-share security code as Eastmoney spells it, e.g. 000504 or 600519. Pattern: ^[0-9]{6}$. |
| `page` | number | No | 1-based page number (datacenter pageNumber). |
| `page_size` | number | No | Rows per page (datacenter pageSize), 1-1000. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": "000504",
  "dates": [
    "2026-09-30"
  ],
  "name": "南华生物",
  "observed_at_ms": 1798474676707,
  "page": 1,
  "page_size": 100,
  "pages": 1,
  "secucode": "000504.SZ",
  "source_url": "https://data.eastmoney.com/stock/lhb/000504.html",
  "stats": {
    "appearances_1m": 0,
    "appearances_3m": 1,
    "appearances_6m": 6,
    "avg_change_1m_pct": -6.66666667,
    "avg_change_3m_pct": -54.11507647,
    "avg_change_6m_pct": -12.98342541,
    "change_pct": -0.16,
    "float_market_cap": 2073471107,
    "price": 6.3,
    "turnover_rate_pct": 1.65
  },
  "total": 97
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | Six-digit A-share security identifier without exchange suffix. |
| `dates[]` | Trading day on which the security appeared on the leaderboard, formatted as YYYY-MM-DD. |
| `total` | Total historical count of leaderboard appearance dates recorded for this security. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the snapshot was recorded. |
| `stats.appearances_3m` | Number of leaderboard appearances for this security over the trailing 3 months. |
| `stats.avg_change_1m_pct` | Average percentage price change observed across all appearances over a 1-month post-appearance window. |
| `stats.float_market_cap` | Floating market capitalization in Chinese yuan. |
| `stats.turnover_rate_pct` | Turnover rate of the security as a percentage on the latest observed trading day. |

### Notes

- The `code` input must be a 6-digit string matching `^[0-9]{6}$` (e.g., `000504` or `600519`).
- Results are paginated using 1-based `page` and `page_size` (supporting 1 to 1000 records per request).
- Securities that have never appeared on the Dragon and Tiger list return a `not_found` status.
- Individual dates from `dates[]` can be chained into [data-eastmoney/leaderboard-stock](leaderboard-stock.md) to retrieve trade breakdowns and seat transactions for that day.
- Data comes from Eastmoney data center and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-eastmoney/leaderboard-stock-history.json`](../../../catalog/models/data-eastmoney/leaderboard-stock-history.json) · Store page: https://www.sandbase.ai/model/data-eastmoney/leaderboard-stock-history
