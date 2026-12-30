# Quiver Quantitative Stock Institutional Holders API: pricing, parameters and code examples

`quiverquant/stock-institutional-holders` · data API · Quiver Quantitative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quiver-quantitative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quiverquant%2Fstock-institutional-holders#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who owns a stock institutionally; fund names key into institution_leaderboard and the site's institution pages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-institutional-holders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-institutional-holders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quiverquant/stock-institutional-holders", "ticker": "NVDA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quiverquant/stock-institutional-holders', {'ticker': 'NVDA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quiverquant/stock-institutional-holders", {
  "ticker": "NVDA"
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
	result, err := c.Run(ctx, "quiverquant/stock-institutional-holders", sandbase.Params{
		"ticker": "NVDA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quiverquant/stock-institutional-holders` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of holders (applied to shares and options separately) to return (default 50).  |
| `ticker` | string | yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$.  |

## Details

This API returns 13F institutional equity holdings and major call and put option positions for a specified stock ticker. It provides fund names, total shares held, quarterly position changes, filing dates, and current dollar values. The endpoint requires a ticker symbol and optionally accepts a limit on the number of holders returned.

### Use cases

- Identify the largest institutional shareholders and index funds invested in a public company.
- Track quarter-over-quarter net share changes and position rebalancing by major investment managers.
- Inspect large call and put option positions held by institutional hedge funds and market makers.
- Extract standardized institution names to cross-reference against fund-level holding data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quiverquant/stock-institutional-holders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 10, "ticker": "NVDA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of holders (applied to shares and options separately) to return (default 50). |
| `ticker` | string | Yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "holders": [
    {
      "change_shares": -1032471,
      "filed_at": "2026-11-13T20:52:08",
      "fund": "BlackRock, Inc.",
      "new_position": false,
      "pct_change": -0.0005316757941237186,
      "report_period": "2026-09-30",
      "shares": 1940885915,
      "url": "https://www.quiverquant.com/institutions/BlackRock%2C%20Inc./",
      "value_usd": 443259525267.7
    }
  ],
  "observed_at_ms": 1798477697623,
  "option_holders": [
    {
      "change_shares": 2599100,
      "filed_at": "2026-11-16T00:00:00",
      "fund": "SUSQUEHANNA INTERNATIONAL GROUP, LLP",
      "new_position": false,
      "option_type": "Call",
      "pct_change": 0.023527995336222848,
      "report_period": "2026-09-30",
      "shares": 113067500,
      "url": "https://www.quiverquant.com/institutions/SUSQUEHANNA%20INTERNATIONAL%20GROUP%2C%20LLP/",
      "value_usd": 25822355650
    }
  ],
  "returned_holders": 10,
  "returned_option_holders": 10,
  "source_url": "https://www.quiverquant.com/stock/NVDA/",
  "ticker": "NVDA",
  "total_holders": 5927,
  "total_option_holders": 470
}
```

### Response fields

| Field | Meaning |
|---|---|
| `holders[].fund` | Legal name of the institutional investment manager holding the position. |
| `holders[].shares` | Total count of shares held by the institution as of the reporting date. |
| `holders[].change_shares` | Net change in total shares held since the prior 13F reporting period. |
| `holders[].pct_change` | Decimal percentage change in shares owned compared to the prior report period. |
| `holders[].value_usd` | Total market value of the equity position in US dollars at the end of the reporting period. |
| `holders[].report_period` | End date of the fiscal quarter covered by the 13F filing in YYYY-MM-DD format. |
| `option_holders[].option_type` | Type of derivative position held by the institution, typically 'Call' or 'Put'. |
| `total_holders` | Total number of institutional equity holders on record for the ticker. |
| `total_option_holders` | Total number of institutional option positions reported for the ticker. |

### Notes

- The 'ticker' parameter is case-insensitive and accepts standard stock symbols up to 12 characters (for example, 'NVDA' or 'BRK.B').
- The 'limit' parameter defaults to 50 and is applied independently to both the 'holders' array and the 'option_holders' array.
- Fund names returned in 'holders[].fund' can be cross-referenced with the [quiverquant/institution-leaderboard](institution-leaderboard.md) API to view broader fund portfolios.
- Data comes from Quiver Quantitative and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quiverquant/stock-institutional-holders.json`](../../../catalog/models/quiverquant/stock-institutional-holders.json) · Store page: https://www.sandbase.ai/model/quiverquant/stock-institutional-holders
