# Eastmoney data center Leaderboard Stock API: pricing, parameters and code examples

`data-eastmoney/leaderboard-stock` · data API · Eastmoney data center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eastmoney-data-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-eastmoney%2Fleaderboard-stock#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After leaderboard_daily, to see which broker branches bought and sold.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fleaderboard-stock#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fleaderboard-stock#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-eastmoney/leaderboard-stock", "code": "000504", "date": "2026-09-24"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-eastmoney/leaderboard-stock', {'code': '000504', 'date': '2026-09-24'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-eastmoney/leaderboard-stock", {
  "code": "000504",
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
	result, err := c.Run(ctx, "data-eastmoney/leaderboard-stock", sandbase.Params{
		"code": "000504",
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

Same call via the path form: `POST /v1/api/data-eastmoney/leaderboard-stock` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | 6-digit A-share security code as Eastmoney spells it, e.g. 000504 or 600519. Pattern: ^[0-9]{6}$.  |
| `date` | string | yes | Trading day, YYYY-MM-DD (China trading calendar). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

Returns China A-share daily Dragon and Tiger leaderboard details for a single security on a specified trading date. It lists each qualification reason alongside overall transaction totals and the top-5 buying and selling brokerage branches. Requests require a 6-digit security code and a date formatted as YYYY-MM-DD.

### Use cases

- Identify which institutional or retail broker seats drove unusual price swings for a stock on a given date.
- Extract broker seat identifiers (`dept_code`) to query their broader activity in [broker-branch-trades](broker-branch-trades.md).
- Analyze net capital flow and total turnover across distinct exchange listing reasons for the same trading day.
- Assess the 3-day historical post-announcement rise probability for the top broker seats active on the stock.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-eastmoney/leaderboard-stock" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "000504", "date": "2026-09-24"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | 6-digit A-share security code as Eastmoney spells it, e.g. 000504 or 600519. Pattern: ^[0-9]{6}$. |
| `date` | string | Yes | Trading day, YYYY-MM-DD (China trading calendar). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": "000504",
  "name": "南华生物",
  "observed_at_ms": 1798474673574,
  "reasons": [
    {
      "buy_ratio_top": 0.089958291876,
      "buyers": [
        {
          "appearances_3month": 85,
          "buy": 80396068,
          "buy_ratio": 0.027305090553,
          "dept_code": "10025390",
          "dept_code_old": "80034460",
          "dept_name": "国泰海通证券股份有限公司北京知春路证券营业部",
          "net": 79084439,
          "rise_probability_3day_pct": 49.411764705882,
          "sell": 1311629,
          "sell_ratio": 0.000445471396
        }
      ],
      "change_pct": 7.6019,
      "change_type": "137001002001002",
      "close_price": 13.73,
      "explanation": "连续三个交易日内，涨幅偏离值累计达到20%的证券",
      "sell_ratio_top": 0.084070614239,
      "sellers": [
        {
          "appearances_3month": 2,
          "buy": 521820,
          "buy_ratio": 0.000177226856,
          "dept_code": "10023631",
          "dept_code_old": "80033914",
          "dept_name": "西南证券股份有限公司重庆第二分公司",
          "net": -53045345,
          "rise_probability_3day_pct": 50,
          "sell": 53567165,
          "sell_ratio": 0.018193132169
        }
      ],
      "total_buy": 264869766.2,
      "total_net": 17335453.65,
      "total_sell": 247534312.55,
      "trade_id": "100418215",
      "turnover_amount": 2944361889,
      "turnover_rate_pct": 35.0013,
      "volume": 225715674
    }
  ],
  "secucode": "000504.SZ",
  "source_url": "https://data.eastmoney.com/stock/lhb/000504.html",
  "trade_date": "2026-09-24"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The 6-digit A-share security code. |
| `reasons[].explanation` | Official stock exchange reason triggering the leaderboard appearance, such as turnover or price deviation thresholds. |
| `reasons[].change_pct` | Percentage price change of the security associated with the listing reason. |
| `reasons[].total_net` | Net transaction value across the top broker seats for this listing reason, denominated in RMB. |
| `reasons[].buyers[].dept_code` | Brokerage branch identifier, where '0' represents aggregated institutional accounts. |
| `reasons[].buyers[].dept_name` | Full registered name of the purchasing brokerage operating branch or institutional seat. |
| `reasons[].buyers[].buy` | Total buy amount executed by the broker branch, denominated in RMB. |
| `reasons[].buyers[].buy_ratio` | Ratio of the branch's buy amount relative to the security's total turnover amount. |
| `reasons[].buyers[].rise_probability_3day_pct` | Historical percentage probability that stocks rise over the following 3 trading days after this branch appears on the leaderboard. |

### Notes

- Returns `not_found` if the specified security did not qualify for the Dragon and Tiger leaderboard on the requested trading day.
- The `code` parameter strictly requires a 6-digit string (e.g., '000504'), and `date` must adhere to the 'YYYY-MM-DD' calendar format.
- A single stock can qualify under multiple exchange listing criteria on the same day, generating multiple entries in the `reasons[]` array.
- Pair this endpoint with [leaderboard-daily](leaderboard-daily.md) to discover which securities appeared on the board before querying specific seat breakdowns.
- Data comes from Eastmoney data center and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-eastmoney/leaderboard-stock.json`](../../../catalog/models/data-eastmoney/leaderboard-stock.json) · Store page: https://www.sandbase.ai/model/data-eastmoney/leaderboard-stock
