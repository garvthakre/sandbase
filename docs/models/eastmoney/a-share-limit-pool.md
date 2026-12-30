# Eastmoney A-share market data A Share Limit Pool API: pricing, parameters and code examples

`eastmoney/a-share-limit-pool` · data API · Eastmoney A-share market data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eastmoney-a-share-market-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=eastmoney%2Fa-share-limit-pool#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Which Chinese stocks hit limit-up or limit-down today or on a recent day, how strongly they are sealed, consecutive limit-up streaks (连板), or which broke the limit (炸板).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=eastmoney%2Fa-share-limit-pool#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=eastmoney%2Fa-share-limit-pool#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "eastmoney/a-share-limit-pool", "kind": "limit_up"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('eastmoney/a-share-limit-pool', {'kind': 'limit_up'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("eastmoney/a-share-limit-pool", {
  "kind": "limit_up"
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
	result, err := c.Run(ctx, "eastmoney/a-share-limit-pool", sandbase.Params{
		"kind": "limit_up",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/eastmoney/a-share-limit-pool` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Trading day YYYY-MM-DD (Beijing); defaults to the latest. A date after the latest trading day answers the latest.  |
| `kind` | string | yes | Kind.  |
| `page` | number |  | 1-based page; pass next_page from a previous response.  |
| `page_size` | number |  | Rows per page; defaults to 50.  |

## Details

This API returns daily limit pool data for Mainland China A-shares traded on the Shanghai, Shenzhen, and Beijing exchanges. It provides lists of stocks that hit limit-up, limit-down, or broke limit-up during trading, along with board-sealing metrics and consecutive streak counts. Requests require a limit category (`kind`) and accept optional parameters for trading date and pagination.

### Use cases

- Identify A-share stocks maintaining consecutive daily limit-up streaks (连板).
- Screen for stocks that broke their limit-up status (炸板) during the trading session.
- Assess the buying strength behind limit-up stocks using the total sealed order value.
- Track which stocks hit limit-down to evaluate intraday downside momentum.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/eastmoney/a-share-limit-pool" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kind": "limit_up"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Trading day YYYY-MM-DD (Beijing); defaults to the latest. A date after the latest trading day answers the latest. |
| `kind` | string | Yes | Kind. |
| `page` | number | No | 1-based page; pass next_page from a previous response. |
| `page_size` | number | No | Rows per page; defaults to 50. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": false,
  "kind": "limit_up",
  "next_page": null,
  "observed_at_ms": 1798474905544,
  "page": 1,
  "page_size": 50,
  "records": [
    {
      "amplitude_pct": null,
      "board_opens": null,
      "change_pct": 10.0354,
      "change_speed_pct": null,
      "code": "002212",
      "consecutive_limit_downs": null,
      "consecutive_limit_ups": 3,
      "first_limit_time": "09:25:00",
      "float_market_cap": 10875034385.56,
      "industry": "软件开发",
      "last_limit_time": "09:42:21",
      "limit_breaks": 3,
      "limit_price": null,
      "limit_up_stats": {
        "count": 5,
        "days": 9
      },
      "name": "天融信",
      "pe_dynamic": null,
      "price": 9.32,
      "sealed_amount": 236143477,
      "symbol": "002212.SZ",
      "total_market_cap": 10992510087.04,
      "turnover": 2405814176,
      "turnover_at_limit": null,
      "turnover_rate_pct": 22.2783
    }
  ],
  "source_url": "https://push2ex.eastmoney.com/getTopicZTPool?ut=7eea3edcaed734bea9cbfc24409ed989&dpt=wz.ztzt&Pageindex=0&pagesize=50&sort=fbt:asc&date=20261229",
  "total": 44,
  "trade_date": "2026-12-28"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `trade_date` | Trading day formatted as YYYY-MM-DD in Beijing time. |
| `total` | Total count of stocks matching the selected limit pool category for the trading day. |
| `records[].symbol` | Ticker symbol with exchange suffix, such as .SZ for Shenzhen or .SH for Shanghai. |
| `records[].consecutive_limit_ups` | Number of consecutive trading sessions the stock has closed at limit-up. |
| `records[].first_limit_time` | Time of day (HH:MM:SS) when the stock first reached its price limit. |
| `records[].last_limit_time` | Time of day (HH:MM:SS) when the stock was most recently sealed at its price limit. |
| `records[].limit_breaks` | Count of times the stock broke away from the limit-up price during the session. |
| `records[].sealed_amount` | Total monetary value of buy orders queued at the limit price, denominated in CNY. |
| `records[].limit_up_stats.count` | Number of sessions the stock reached limit-up within the rolling window specified by limit_up_stats.days. |
| `records[].turnover_rate_pct` | Trading turnover rate for the session expressed as a percentage. |

### Notes

- Historical data is accessible for roughly 15 trading days; requests for older dates, non-trading days, or weekends return a `total` of 0.
- Pagination uses 1-based indexing with `page` and `page_size`, and provides `next_page` as `null` when no further pages exist.
- To analyze overall market sentiment alongside limit counts, consider checking [eastmoney/a-share-market-breadth](a-share-market-breadth.md).
- Data comes from Eastmoney A-share market data and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/eastmoney/a-share-limit-pool.json`](../../../catalog/models/eastmoney/a-share-limit-pool.json) · Store page: https://www.sandbase.ai/model/eastmoney/a-share-limit-pool
