# Shanghai Stock Exchange Market Value Ranking API: pricing, parameters and code examples

`sse-com-cn/market-value-ranking` · data API · Shanghai Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shanghai-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sse-com-cn%2Fmarket-value-ranking#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The largest companies on a board by market capitalisation, today or on a past trading day.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fmarket-value-ranking#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fmarket-value-ranking#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sse-com-cn/market-value-ranking"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sse-com-cn/market-value-ranking', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sse-com-cn/market-value-ranking", {});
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
	result, err := c.Run(ctx, "sse-com-cn/market-value-ranking", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sse-com-cn/market-value-ranking` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Trading day yyyy-MM-dd; empty or omitted = latest.  |
| `board` | string |  | LIST_BOARD 1 or 2.  |
| `limit` | number |  | Top N (1-100).  |

## Details

This API returns the market capitalization rankings for stocks listed on the Shanghai Stock Exchange's Main Board or STAR Market, ordered by largest total market value first. Requests accept an optional board selection, a target trading date, and a limit on the number of ranked companies to return.

### Use cases

- Track the largest publicly traded companies on the SSE Main Board or STAR Market for the latest trading day.
- Analyze historical board concentration by comparing a company's market share percentage over past trading dates.
- Retrieve top-weighted stocks to inform index weighting models or portfolio screening pipelines.
- Identify discrepancies between total market capitalization and negotiable float capitalization among top-ranked firms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sse-com-cn/market-value-ranking" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `board` | string | No | LIST_BOARD 1 or 2. |
| `date` | string | No | Trading day yyyy-MM-dd; empty or omitted = latest. |
| `limit` | number | No | Top N (1-100). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board": "main_board",
  "count": 10,
  "date_requested": null,
  "limit": 10,
  "observed_at_ms": 1798474819444,
  "page_url": "https://www.sse.com.cn/market/stockdata/marketvalue/",
  "rankings": [
    {
      "code": "601288",
      "name": "农业银行",
      "negotiable_market_value_10k_cny": 243583332.82,
      "negotiable_market_value_share_pct": 5.09,
      "rank": 1,
      "total_market_value_10k_cny": 243583332.82,
      "total_market_value_share_pct": 4.89,
      "trade_date": "2026-12-28",
      "url": "https://www.sse.com.cn/assortment/stock/list/info/company/index.shtml?COMPANY_CODE=601288"
    }
  ],
  "source_url": "https://query.sse.com.cn/commonQuery.do?sqlId=COMMON_SSE_SJ_SZPM_L&LIST_BOARD=1&SEARCH_DATE=&TOTAL_VALUE_DESC=1&isPagination=true&pageHelp.pageSize=10&pageHe...",
  "trade_date": "2026-12-28",
  "units": {
    "market_value": "万元 (10 thousand CNY)",
    "share": "percent of the board's total"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board` | The market board identifier queried, such as 'main_board'. |
| `trade_date` | The trading date of the ranking in YYYY-MM-DD format. |
| `rankings[].rank` | The stock's rank position on the specified board based on total market capitalization. |
| `rankings[].code` | The six-digit stock ticker symbol. |
| `rankings[].name` | The registered Chinese name of the listed company. |
| `rankings[].total_market_value_10k_cny` | The total market capitalization of the company expressed in units of 10,000 CNY. |
| `rankings[].total_market_value_share_pct` | The percentage share of the board's total market value represented by this company. |
| `rankings[].negotiable_market_value_10k_cny` | The tradable (negotiable) market capitalization of the company in units of 10,000 CNY. |
| `rankings[].negotiable_market_value_share_pct` | The company's tradable market value as a percentage of the board's total tradable market value. |
| `units.market_value` | The unit of measurement applied to the market value fields, defined as 10,000 CNY. |

### Notes

- The `date` parameter expects a `yyyy-MM-dd` format; querying a non-trading day returns `not_found`, and omitting it defaults to the latest trading session.
- The `limit` parameter supports returning between 1 and 100 top companies per request.
- For detailed company profiles or real-time trading metrics of ranked tickers, refer to [sse-com-cn/company-profile](company-profile.md) and [sse-com-cn/quote](quote.md).
- Data comes from Shanghai Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sse-com-cn/market-value-ranking.json`](../../../catalog/models/sse-com-cn/market-value-ranking.json) · Store page: https://www.sandbase.ai/model/sse-com-cn/market-value-ranking
