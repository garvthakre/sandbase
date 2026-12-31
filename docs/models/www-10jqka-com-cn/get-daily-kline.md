# 10jqka China Stock Fundamentals Daily K-Line Bars API: pricing, parameters and code examples

`www-10jqka-com-cn/get-daily-kline` · data API · 10jqka China Stock Fundamentals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/10jqka-china-stock-fundamentals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=www-10jqka-com-cn%2Fget-daily-kline#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching recent daily price bars, trading volume, and turnover history for an A-share security.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=www-10jqka-com-cn%2Fget-daily-kline#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=www-10jqka-com-cn%2Fget-daily-kline#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "www-10jqka-com-cn/get-daily-kline", "code": "600519"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('www-10jqka-com-cn/get-daily-kline', {'code': '600519'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("www-10jqka-com-cn/get-daily-kline", {
  "code": "600519"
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
	result, err := c.Run(ctx, "www-10jqka-com-cn/get-daily-kline", sandbase.Params{
		"code": "600519",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/www-10jqka-com-cn/get-daily-kline` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | 6-digit mainland China A-share stock code (e.g. '600519'). Pattern: ^[0-9]{6}$.  |
| `limit` | number |  | Maximum number of most recent trading days to return.  |

## Details

This API retrieves recent daily OHLCV trading history for mainland China A-share stocks. It requires a 6-digit stock code and optionally takes a limit to control how many recent trading days are returned. Each record includes open, high, low, close prices, traded volume, total turnover, and turnover rate.

### Use cases

- Rendering daily candlestick charts and volume histograms for A-share equities.
- Calculating short-term technical indicators such as moving averages, RSI, and MACD.
- Monitoring recent changes in daily trading turnover and turnover rates.
- Backtesting daily price action and execution strategies on recent Chinese market data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/www-10jqka-com-cn/get-daily-kline" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "600519"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | 6-digit mainland China A-share stock code (e.g. '600519'). Pattern: ^[0-9]{6}$. |
| `limit` | number | No | Maximum number of most recent trading days to return. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bars": [
    {
      "close": 1432.1,
      "date": "2026-11-17",
      "high": 1436,
      "low": 1412.11,
      "open": 1433.28,
      "turnover": 5094594700,
      "turnover_rate_pct": 0.281,
      "volume": 3511645
    }
  ],
  "code": "600519",
  "name": "贵州茅台",
  "returned": 30,
  "source_url": "https://d.10jqka.com.cn/v6/line/hs_600519/01/last.js",
  "start_date": "20010827",
  "total_trading_days": 6073
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The 6-digit mainland China A-share stock code. |
| `name` | The Chinese company or security name. |
| `bars[].date` | The trading session date in YYYY-MM-DD format. |
| `bars[].open` | The opening price of the stock for the trading day in CNY. |
| `bars[].close` | The closing price of the stock for the trading day in CNY. |
| `bars[].volume` | The total number of shares traded during the session. |
| `bars[].turnover` | The total monetary transaction value for the session in CNY. |
| `bars[].turnover_rate_pct` | The daily turnover rate expressed as a percentage. |
| `total_trading_days` | The total cumulative number of historical trading days on record for the security. |

### Notes

- The `code` parameter must be a 6-digit numeric string matching the pattern `^[0-9]{6}$`.
- Use the optional `limit` parameter to restrict the number of recent daily bars returned in the `bars` list.
- To find a valid stock code by company name or ticker snippet, use [www-10jqka-com-cn/search-stocks](search-stocks.md).
- For valuation metrics and corporate performance data for the same stock, refer to [www-10jqka-com-cn/get-financial-indicators](get-financial-indicators.md).
- Data comes from 10jqka China Stock Fundamentals and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/www-10jqka-com-cn/get-daily-kline.json`](../../../catalog/models/www-10jqka-com-cn/get-daily-kline.json) · Store page: https://www.sandbase.ai/model/www-10jqka-com-cn/get-daily-kline
