# FINRA bond, equity short Ats Weekly Volume API: pricing, parameters and code examples

`finra/ats-weekly-volume` · data API · FINRA bond, equity short · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finra-bond-equity-short.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finra%2Fats-weekly-volume#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which dark pools (ATS) or wholesalers (non_ats) traded a ticker most, or which stocks one ATS traded most.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fats-weekly-volume#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fats-weekly-volume#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finra/ats-weekly-volume", "symbol": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finra/ats-weekly-volume', {'symbol': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finra/ats-weekly-volume", {
  "symbol": "AAPL"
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
	result, err := c.Run(ctx, "finra/ats-weekly-volume", sandbase.Params{
		"symbol": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finra/ats-weekly-volume` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `mpid` | string |  | 4-character ATS MPID, e.g. JPBX or UBSA. ATS venue only. Pattern: ^[A-Za-z0-9]{4}$.  |
| `tier` | string |  | Restrict to one tier: T1 (NMS Tier 1), T2 (other NMS) or OTCE (OTC equities).  |
| `limit` | number |  | Limit.  |
| `venue` | string |  | ats for alternative trading systems, non_ats for other OTC (e.g. wholesaler) volume.  |
| `offset` | number |  | Offset.  |
| `symbol` | string |  | Equity ticker, e.g. AAPL. Class shares may be written BRK.B, BRK/B or BRK-B. Pattern: ^[A-Za-z0-9][A-Za-z0-9./ -]*$.  |
| `week_start` | string |  | YYYY-MM-DD of any day in the week (normalized to its Monday). Default: newest published week with data among the last 6. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns weekly aggregate trading statistics—including share volume, trade counts, and dollar notional—broken down by alternative trading system (ATS) or non-ATS OTC participant. Requests accept an equity symbol, a specific ATS identifier (MPID), a target trading tier, a venue type, and a target week start date.

### Use cases

- Identify which dark pool venues executed the highest share volume for a specific stock in a given week.
- Track the distribution of off-exchange wholesaler trading compared to alternative trading systems.
- Inspect the most active equity symbols traded within a single dark pool operator by filtering on its MPID.
- Analyze off-exchange market share and average trade size across Tier 1, Tier 2, or OTC equities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finra/ats-weekly-volume" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `mpid` | string | No | 4-character ATS MPID, e.g. JPBX or UBSA. ATS venue only. Pattern: ^[A-Za-z0-9]{4}$. |
| `offset` | number | No | Offset. |
| `symbol` | string | No | Equity ticker, e.g. AAPL. Class shares may be written BRK.B, BRK/B or BRK-B. Pattern: ^[A-Za-z0-9][A-Za-z0-9./ -]*$. |
| `tier` | string | No | Restrict to one tier: T1 (NMS Tier 1), T2 (other NMS) or OTCE (OTC equities). |
| `venue` | string | No | ats for alternative trading systems, non_ats for other OTC (e.g. wholesaler) volume. |
| `week_start` | string | No | YYYY-MM-DD of any day in the week (normalized to its Monday). Default: newest published week with data among the last 6. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "limit": 25,
  "mpid": null,
  "next_offset": 25,
  "observed_at_ms": 1798477684672,
  "offset": 0,
  "rows": [
    {
      "firm_crd": null,
      "issue_name": "Apple Inc. Common Stock",
      "last_updated": "2026-12-28",
      "mpid": "UBSA",
      "notional_usd": 1464561809.26,
      "participant_name": "UBSA UBS ATS",
      "rank": 1,
      "share_of_total_pct": 14.88,
      "shares": 4218881,
      "symbol": "AAPL",
      "tier": "T1",
      "trades": 86329,
      "week_start": "2026-12-07"
    }
  ],
  "source": "otcMarket/weeklySummary",
  "symbol": "AAPL",
  "tier": null,
  "tiers": [
    "T1"
  ],
  "total": 32,
  "total_shares": 28357891,
  "total_trades": 533636,
  "url": "https://otctransparency.finra.org/otctransparency/",
  "venue": "ats",
  "week_start": "2026-12-07"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `week_start` | The Monday start date of the reported trading week in YYYY-MM-DD format. |
| `total_shares` | Total number of shares traded across all reporting participants for the specified criteria. |
| `total_trades` | Total trade count reported across all reporting participants for the specified criteria. |
| `rows[].mpid` | The 4-character Market Participant Identifier representing the executing ATS or firm. |
| `rows[].participant_name` | The full commercial name of the executing venue or market participant. |
| `rows[].shares` | Total number of shares executed by the participant during the target week. |
| `rows[].trades` | Total number of distinct trade executions handled by the participant during the target week. |
| `rows[].notional_usd` | Total dollar value traded through the venue for the ticker during the week, in US dollars. |
| `rows[].share_of_total_pct` | Percentage of the ticker's total reported off-exchange volume captured by this specific participant. |
| `rows[].tier` | Regulatory equity tier classification for the security, such as T1 for NMS Tier 1, T2, or OTCE. |

### Notes

- Dates passed to `week_start` are automatically normalized to the Monday of that week; if omitted, the API defaults to the newest published week with available data.
- Data publication follows a standard lag: Tier 1 NMS equities are published 2 weeks after week end, while Tier 2 and OTC equities are published 4 weeks after.
- Pagination is controlled using `limit` and `offset`, with `next_offset` indicating the offset value to request the next page.
- For daily off-exchange short selling metrics rather than weekly participant breakdown, use [finra/short-volume-daily](short-volume-daily.md).
- Data comes from FINRA bond, equity short and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finra/ats-weekly-volume.json`](../../../catalog/models/finra/ats-weekly-volume.json) · Store page: https://www.sandbase.ai/model/finra/ats-weekly-volume
