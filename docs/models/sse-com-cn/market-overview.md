# Shanghai Stock Exchange Market Overview API: pricing, parameters and code examples

`sse-com-cn/market-overview` · data API · Shanghai Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shanghai-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sse-com-cn%2Fmarket-overview#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Historical or latest month-end / year-end / daily counts of listed stocks per board and the market-wide trading statistics behind them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fmarket-overview#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fmarket-overview#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sse-com-cn/market-overview"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sse-com-cn/market-overview', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sse-com-cn/market-overview", {});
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
	result, err := c.Run(ctx, "sse-com-cn/market-overview", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sse-com-cn/market-overview` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Period key: yyyy-MM-dd for day (any day of the week for week), yyyy-MM for month, yyyy for year. Empty or omitted = the latest published period (not allowed for week).  |
| `period` | string |  | Which overview table: 每日概况 (day), 每周概况 (week), 每月概况 (month) or 每年概况 (year).  |
| `end_date` | string |  | Week only: last day of the week window, yyyy-MM-dd. Default: the Friday of the week containing `date`.  |

## Details

This API provides aggregated market overview statistics for the Shanghai Stock Exchange categorized by trading board, including Main Board A, Main Board B, and the STAR Market. It delivers period-level aggregates such as listed company counts, total and negotiable market capitalization, turnover volume, turnover amounts, average P/E ratios, and periodic turnover extremes. Users can query by timeframe table (day, week, month, or year) and target dates.

### Use cases

- Tracking historical changes in listed company counts across SSE boards on a monthly or yearly basis.
- Comparing aggregate valuation metrics like average P/E ratios between the Main Board and the STAR Market.
- Monitoring market liquidity and trading activity using total turnover amount and turnover rates.
- Identifying peak trading days within a given month or week through turnover high and low records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sse-com-cn/market-overview" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Period key: yyyy-MM-dd for day (any day of the week for week), yyyy-MM for month, yyyy for year. Empty or omitted = the latest published period (not allowed for week). |
| `end_date` | string | No | Week only: last day of the week window, yyyy-MM-dd. Default: the Friday of the week containing `date`. |
| `period` | string | No | Which overview table: 每日概况 (day), 每周概况 (week), 每月概况 (month) or 每年概况 (year). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "boards": [
    {
      "avg_pe": 13.46,
      "board": "main_board_a",
      "board_code": "01",
      "data_date": "2026-11-30",
      "high_turnover_amount": {
        "date": "2026-11-30",
        "value": 6705.1098
      },
      "high_turnover_volume": {
        "date": "2026-11-27",
        "value": 571.4238
      },
      "listed_count": 1700,
      "low_turnover_amount": {
        "date": "2026-11-19",
        "value": 4092.4866
      },
      "low_turnover_volume": {
        "date": "2026-11-10",
        "value": 364.2859
      },
      "negotiable_market_value_100m_cny": 483376.28,
      "negotiable_turnover_rate_pct": 22.5021,
      "total_market_value_100m_cny": 503029.12,
      "trade_date": "2026-11-30",
      "trade_num": 1700,
      "trading_days": 21,
      "turnover_amount_100m_cny": 108390.2083,
      "turnover_rate_pct": 21.6289,
      "turnover_volume_100m_shares": 9401.419
    }
  ],
  "data_date": "2026-11-30",
  "date_requested": null,
  "end_date_requested": null,
  "observed_at_ms": 1798474818350,
  "page_url": "https://www.sse.com.cn/market/stockdata/overview/monthly/",
  "period": "month",
  "source_url": "https://query.sse.com.cn/commonQuery.do?sqlId=COMMON_SSE_SJ_GPSJ_CJGK_MYGK_C&PRODUCT_CODE=01%2C02%2C03%2C11%2C17&type=inParams&SEARCH_DATE=",
  "units": {
    "market_value": "亿元 (100 million CNY)",
    "rates": "percent",
    "turnover_amount": "亿元 (100 million CNY)",
    "turnover_volume": "亿股/亿份 (100 million shares or units)"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `period` | The reporting interval of the overview table, such as day, week, month, or year. |
| `data_date` | The cutoff date representing the reporting period in YYYY-MM-DD format. |
| `boards[].board` | The identifier of the trading board, such as main_board_a, main_board_b, or star. |
| `boards[].listed_count` | The total number of listed securities on the specified board as of the period end. |
| `boards[].total_market_value_100m_cny` | The total market capitalization of all listed stocks on the board, measured in units of 100 million CNY. |
| `boards[].negotiable_market_value_100m_cny` | The negotiable (free-float) market capitalization for the board, denominated in 100 million CNY. |
| `boards[].turnover_amount_100m_cny` | The total traded turnover amount during the period, measured in 100 million CNY. |
| `boards[].avg_pe` | The weighted average price-to-earnings ratio across all stocks on the board. |
| `boards[].high_turnover_amount.date` | The specific trading date on which the period's highest daily turnover amount occurred. |
| `boards[].high_turnover_amount.value` | The maximum single-day turnover amount reached during the period, measured in 100 million CNY. |

### Notes

- The `date` parameter accepts `yyyy-MM-dd` for daily or weekly periods, `yyyy-MM` for monthly periods, and `yyyy` for annual periods; omitting it returns the most recent published period.
- Weekly overview queries require `date` to be specified and accept an optional `end_date` (defaults to the Friday of that week).
- Daily, monthly, and yearly historical records are available back to December 2021; periods prior to this date return `not_found`.
- For month-end counts dating back to 2019, use [sse-com-cn/stock-statistics](stock-statistics.md).
- Data comes from Shanghai Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sse-com-cn/market-overview.json`](../../../catalog/models/sse-com-cn/market-overview.json) · Store page: https://www.sandbase.ai/model/sse-com-cn/market-overview
