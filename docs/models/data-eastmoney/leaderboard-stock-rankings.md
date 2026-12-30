# Eastmoney data center Leaderboard Stock Rankings API: pricing, parameters and code examples

`data-eastmoney/leaderboard-stock-rankings` · data API · Eastmoney data center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eastmoney-data-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-eastmoney%2Fleaderboard-stock-rankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which stocks are most frequently on the 龙虎榜 recently.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fleaderboard-stock-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fleaderboard-stock-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-eastmoney/leaderboard-stock-rankings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-eastmoney/leaderboard-stock-rankings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-eastmoney/leaderboard-stock-rankings", {});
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
	result, err := c.Run(ctx, "data-eastmoney/leaderboard-stock-rankings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-eastmoney/leaderboard-stock-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (datacenter pageNumber).  |
| `cycle` | string |  | Statistics window: 1m, 3m, 6m or 1y (datacenter STATISTICS_CYCLE 01/02/03/04).  |
| `page_size` | number |  | Rows per page (datacenter pageSize), 1-500.  |

## Details

This API returns Chinese equity securities ranked by their frequency of appearance on the Dragon and Tiger leaderboard (龙虎榜) over a specified historical window. It provides aggregated trading statistics, including total turnover, net seat purchases, institutional participation, and recent price percentage changes. Requests accept an optional time cycle filter along with standard pagination controls.

### Use cases

- Identify stocks experiencing unusually high abnormal volatility or trading concentration over the past month.
- Screen for securities with the highest aggregate institutional net buying volume on recent leaderboards.
- Track the most frequently traded speculative names across 3-month, 6-month, and 1-year windows.
- Compare overall trading seat turnover against institutional trading activity for high-frequency leaderboard stocks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-eastmoney/leaderboard-stock-rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cycle` | string | No | Statistics window: 1m, 3m, 6m or 1y (datacenter STATISTICS_CYCLE 01/02/03/04). |
| `page` | number | No | 1-based page number (datacenter pageNumber). |
| `page_size` | number | No | Rows per page (datacenter pageSize), 1-500. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cycle": "1m",
  "observed_at_ms": 1798474676130,
  "page": 1,
  "page_size": 50,
  "pages": 13,
  "rows": [
    {
      "appearances": 25,
      "billboard_buy_amount": 9066550719.78,
      "billboard_deal_amount": 17978261828.45,
      "billboard_net_buy": 154839611.11,
      "billboard_sell_amount": 8911711108.67,
      "change_1m_pct": 46.31336406,
      "change_1y_pct": 165.69037657,
      "change_3m_pct": 211.2745098,
      "change_6m_pct": 289.57055215,
      "change_pct": -10.0567,
      "close_price": 6.35,
      "code": "002086",
      "institution_appearances": 59,
      "institution_buy_amount": 1908674095.03,
      "institution_buy_times": 28,
      "institution_net_buy": 336957567.13,
      "institution_sell_amount": 1571716527.9,
      "institution_sell_times": 31,
      "latest_trade_date": "2026-12-28",
      "name": "东方海洋",
      "secucode": "002086.SZ",
      "source_url": "https://data.eastmoney.com/stock/lhb/002086.html"
    }
  ],
  "total": 646
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cycle` | The statistical time window evaluated for the ranking, such as '1m', '3m', '6m', or '1y'. |
| `rows[].code` | The standard numeric exchange ticker symbol of the security. |
| `rows[].appearances` | The total number of times the stock appeared on the leaderboard within the designated cycle window. |
| `rows[].billboard_net_buy` | The total net purchase value across all reported trading seats on the leaderboard during the window, in CNY. |
| `rows[].billboard_deal_amount` | The cumulative buy and sell transaction amount reported across leaderboard appearances, in CNY. |
| `rows[].institution_appearances` | The count of times institutional-designated seats appeared on the leaderboard for this security. |
| `rows[].institution_net_buy` | The aggregate net purchase value attributed specifically to institutional seats, in CNY. |
| `rows[].change_1m_pct` | The 1-month price percentage change for the security. |
| `rows[].latest_trade_date` | The most recent date the security traded on the leaderboard, formatted as YYYY-MM-DD. |
| `total` | The total number of securities matching the criteria across all pages for the current cycle. |

### Notes

- The 'cycle' parameter accepts '1m', '3m', '6m', or '1y' and defaults to '1m' when omitted.
- Pagination is configured via 1-based 'page' numbers and 'page_size' values between 1 and 500.
- To view day-by-day seat breakdowns for a single ticker found in this list, query [data-eastmoney/leaderboard-stock](leaderboard-stock.md) or [data-eastmoney/leaderboard-stock-history](leaderboard-stock-history.md).
- Data comes from Eastmoney data center and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-eastmoney/leaderboard-stock-rankings.json`](../../../catalog/models/data-eastmoney/leaderboard-stock-rankings.json) · Store page: https://www.sandbase.ai/model/data-eastmoney/leaderboard-stock-rankings
