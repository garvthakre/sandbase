# Quiver Quantitative Politician Trades API: pricing, parameters and code examples

`quiverquant/politician-trades` · data API · Quiver Quantitative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quiver-quantitative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quiverquant%2Fpolitician-trades#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Everything one member traded; key is the bioguide_id from politician_search or congress_trades.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fpolitician-trades#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fpolitician-trades#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quiverquant/politician-trades", "bioguide_id": "A000372"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quiverquant/politician-trades', {'bioguide_id': 'A000372'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quiverquant/politician-trades", {
  "bioguide_id": "A000372"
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
	result, err := c.Run(ctx, "quiverquant/politician-trades", sandbase.Params{
		"bioguide_id": "A000372",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quiverquant/politician-trades` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of trades to return (default 100).  |
| `bioguide_id` | string | yes | Congress bioguide id (P000197), from politician_search or the bioguide_id of a trade. Case-insensitive. Pattern: ^[A-Za-z][0-9]{6}$.  |

## Details

This API returns the disclosed trading profile and transaction history for a specific member of the United States Congress. It requires a congressional bioguide ID and accepts an optional limit parameter to control the number of trades returned. The response includes total trade volume, annual breakdown, sector distributions, net worth estimates, and individual trade details.

### Use cases

- Audit all stock and bond transactions reported by a specific lawmaker over their legislative tenure.
- Evaluate annual buy versus sell transaction volumes to track changes in a politician's trading activity.
- Identify which market sectors a congressional member trades most frequently.
- Compare trade execution dates against filing dates to assess compliance with reporting disclosure timelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quiverquant/politician-trades" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bioguide_id": "A000372"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bioguide_id` | string | Yes | Congress bioguide id (P000197), from politician_search or the bioguide_id of a trade. Case-insensitive. Pattern: ^[A-Za-z][0-9]{6}$. |
| `limit` | number | No | Maximum number of trades to return (default 100). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bioguide_id": "A000372",
  "chamber": "House",
  "name": "Rick W. Allen",
  "net_worth_estimate_usd": 24130346.8670845,
  "observed_at_ms": 1798474620043,
  "party": "Republican",
  "returned": 100,
  "sector_trade_counts": [
    {
      "sector": "Financials",
      "trade_count": 42
    }
  ],
  "state": "Georgia",
  "trade_count": 279,
  "trade_volume_by_year": [
    {
      "buy_usd": 619000,
      "sell_usd": 881500,
      "year": 2026
    }
  ],
  "trade_volume_total_usd": 12653500,
  "trades": [
    {
      "amount_midpoint_usd": 8000,
      "amount_range": "$1,001 - $15,000",
      "asset_name": "SHERWIN-WILLIAMS COMPANY",
      "asset_type": "Stock",
      "chamber": "House",
      "description": null,
      "excess_return_pct": 13.480070030150998,
      "filed_date": "2026-11-11",
      "party": "R",
      "sector": "Materials",
      "ticker": "SHW",
      "trade_id": "House-A000372-316",
      "trade_url": "https://www.quiverquant.com/congresstrading/trade/House-A000372-316",
      "traded_date": "2026-10-09",
      "transaction": "Sale"
    }
  ],
  "url": "https://www.quiverquant.com/congresstrading/politician/Rick%20W.%20Allen-A000372"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `net_worth_estimate_usd` | Estimated net worth of the politician in US dollars. |
| `trade_volume_total_usd` | Cumulative transaction volume across all recorded trades in US dollars. |
| `sector_trade_counts[].sector` | Name of the industry sector categorized for the traded assets. |
| `trade_volume_by_year[].buy_usd` | Total estimated purchase volume in US dollars for the given calendar year. |
| `trades[].ticker` | Stock ticker symbol or security identifier, such as a CUSIP for debt instruments. |
| `trades[].amount_midpoint_usd` | Midpoint value in US dollars calculated from the politician's reported disclosure bracket. |
| `trades[].amount_range` | Reported transaction value bracket disclosed in congressional filings. |
| `trades[].traded_date` | Date the transaction took place, formatted as YYYY-MM-DD. |
| `trades[].filed_date` | Date the periodic transaction report was filed, formatted as YYYY-MM-DD. |
| `trades[].excess_return_pct` | Calculated percentage return above benchmark performance, or null if not applicable. |

### Notes

- The required `bioguide_id` is case-insensitive and follows the standard format of one letter followed by six digits (for example, `A000372`); valid IDs can be discovered using [quiverquant/politician-search](politician-search.md) or [quiverquant/congress-trades](congress-trades.md).
- The `limit` parameter defaults to 100 and restricts the count of trade records returned in the `trades` array.
- Non-equity assets, such as Treasury notes and government debt, generally report `null` for `sector` and `excess_return_pct`.
- Data comes from Quiver Quantitative and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quiverquant/politician-trades.json`](../../../catalog/models/quiverquant/politician-trades.json) · Store page: https://www.sandbase.ai/model/quiverquant/politician-trades
