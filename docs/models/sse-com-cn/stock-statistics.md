# Shanghai Stock Exchange Listing Statistics API: pricing, parameters and code examples

`sse-com-cn/stock-statistics` · data API · Shanghai Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shanghai-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sse-com-cn%2Fstock-statistics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Month-end or any-day counts of listed companies and stock lines (all stocks vs STAR; Main Board from 2021-12), especially for dates before 2021-12.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fstock-statistics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fstock-statistics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sse-com-cn/stock-statistics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sse-com-cn/stock-statistics', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sse-com-cn/stock-statistics", {});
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
	result, err := c.Run(ctx, "sse-com-cn/stock-statistics", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sse-com-cn/stock-statistics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Trading day yyyy-MM-dd (e.g. the last trading day of a month). Empty or omitted = the latest trading day.  |

## Details

This API provides a trading day snapshot of Shanghai Stock Exchange aggregate market statistics, broken down across all stocks, the Main Board, and the STAR Market. It delivers metrics including listed company counts, listed security counts, market capitalization, share volume, average P/E ratios, and turnover. Queries accept an optional single date string in yyyy-MM-dd format and default to the latest available trading day.

### Use cases

- Track historical counts of listed companies and security lines on the Shanghai Stock Exchange prior to December 2021.
- Monitor aggregate valuation multiples like average P/E across the Main Board versus the STAR Market.
- Calculate negotiable vs. total market capitalization trends at month-end intervals.
- Assess daily turnover distribution between the STAR Market and the broader exchange.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sse-com-cn/stock-statistics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Trading day yyyy-MM-dd (e.g. the last trading day of a month). Empty or omitted = the latest trading day. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date_requested": null,
  "observed_at_ms": 1798474820729,
  "page_url": "https://www.sse.com.cn/market/stockdata/statistic/",
  "products": [
    {
      "avg_pe": 15.71,
      "listed_companies": 2322,
      "listed_securities": 2360,
      "negotiable_issue_volume_100m_shares": 48833.7,
      "negotiable_market_value_100m_cny": 563318.95,
      "product": "股票",
      "product_key": "all_stocks",
      "total_issue_volume_100m_shares": 51907.31,
      "total_market_value_100m_cny": 622748.67,
      "trade_date": "2026-12-28",
      "turnover_amount_100m_cny": 5211.81
    }
  ],
  "source_url": "https://query.sse.com.cn/commonQuery.do?sqlId=COMMON_SSE_SJ_GPSJ_GPSJZM_TJSJ_L&PRODUCT_NAME=%E8%82%A1%E7%A5%A8%2C%E4%B8%BB%E6%9D%BF%2C%E7%A7%91%E5%88%9B%E6%9...",
  "trade_date": "2026-12-28",
  "units": {
    "issue_volume": "亿股 (100 million shares)",
    "market_value": "亿元 (100 million CNY)",
    "turnover_amount": "亿元 (100 million CNY)"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `trade_date` | The trading date of the returned market statistics in yyyy-MM-dd format. |
| `products[].product_key` | Identifier for the market segment, such as all_stocks, main_board, or star. |
| `products[].listed_companies` | The total number of companies listed on the specified board or market segment. |
| `products[].listed_securities` | The total count of listed stock securities or lines for the segment. |
| `products[].total_market_value_100m_cny` | Total market capitalization denominated in hundreds of millions of CNY. |
| `products[].negotiable_market_value_100m_cny` | Negotiable (free-float or tradable) market value denominated in hundreds of millions of CNY. |
| `products[].avg_pe` | The average price-to-earnings ratio across stocks in the board segment. |
| `products[].turnover_amount_100m_cny` | Aggregate trading turnover value for the day denominated in hundreds of millions of CNY. |

### Notes

- The date parameter must be formatted as yyyy-MM-dd; omitting it or passing an empty object returns figures for the latest trading day.
- Non-trading days or dates predating the series history (which begins in 2019) return not_found.
- The main_board segment statistics are only tracked and available starting from December 2021.
- For broader monthly market summaries from December 2021 onward, consider using [sse-com-cn/market-overview](market-overview.md).
- Data comes from Shanghai Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sse-com-cn/stock-statistics.json`](../../../catalog/models/sse-com-cn/stock-statistics.json) · Store page: https://www.sandbase.ai/model/sse-com-cn/stock-statistics
