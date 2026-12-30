# Quiver Quantitative Congress Trades API: pricing, parameters and code examples

`quiverquant/congress-trades` · data API · Quiver Quantitative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quiver-quantitative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quiverquant%2Fcongress-trades#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for 'what did Congress buy or sell recently'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fcongress-trades#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fcongress-trades#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quiverquant/congress-trades"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quiverquant/congress-trades', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quiverquant/congress-trades", {});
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
	result, err := c.Run(ctx, "quiverquant/congress-trades", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quiverquant/congress-trades` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of trades to return (default 100).  |
| `ticker` | string |  | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$.  |
| `bioguide_id` | string |  | Congress bioguide id (P000197), from politician_search or the bioguide_id of a trade. Case-insensitive. Pattern: ^[A-Za-z][0-9]{6}$.  |
| `transaction` | string |  | Filter: `buy` or `Sale` (Sale also matches Sale (Full) and Sale (Partial)).  |

## Details

This API returns the most recent stock trade disclosures filed by members of the US Congress under the STOCK Act. It reports on a rolling window of approximately 300 recent disclosures, including transaction details, filing dates, dollar brackets, and politician identifiers. Requests accept optional filter parameters for specific stock tickers, transaction types, and congressional member IDs.

### Use cases

- Monitor recent stock purchases and sales disclosed by US representatives and senators.
- Track congressional trading activity for a specific ticker like NVDA or AAPL.
- Identify politician Bioguide IDs to look up their extended trading records.
- Detect time delays between the trade execution date and the formal disclosure filing date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quiverquant/congress-trades" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bioguide_id` | string | No | Congress bioguide id (P000197), from politician_search or the bioguide_id of a trade. Case-insensitive. Pattern: ^[A-Za-z][0-9]{6}$. |
| `limit` | number | No | Maximum number of trades to return (default 100). |
| `ticker` | string | No | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$. |
| `transaction` | string | No | Filter: `buy` or `Sale` (Sale also matches Sale (Full) and Sale (Partial)). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "filters": {
    "bioguide_id": null,
    "ticker": null,
    "transaction": null
  },
  "matched": 300,
  "observed_at_ms": 1798474617936,
  "returned": 100,
  "source_url": "https://www.quiverquant.com/congresstrading/",
  "total_recent": 300,
  "trades": [
    {
      "amount_range": "$1,001 - $15,000",
      "asset_name": "NVIDIA CORPORATION - COMMON STOCK",
      "asset_type": "ST",
      "bioguide_id": "E000296",
      "chamber": "House",
      "description": null,
      "excess_return_pct": 6.239496408977056,
      "filed_date": "2026-12-23",
      "party": "D",
      "politician": "Dwight Evans",
      "politician_full_name": "Dwight Evans",
      "politician_url": "https://www.quiverquant.com/congresstrading/politician/Dwight%20Evans-E000296",
      "ticker": "NVDA",
      "trade_id": "House-E000296-184",
      "trade_url": "https://www.quiverquant.com/congresstrading/trade/House-E000296-184",
      "traded_date": "2026-12-11",
      "transaction": "Sale"
    }
  ],
  "window": "300 most recent congressional trade disclosures shown on the page"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matched` | The total number of trades within the current dashboard window that match the request filters. |
| `returned` | The number of trade records returned in the current response payload. |
| `trades[].ticker` | The stock ticker symbol of the traded asset, such as NVDA or A. |
| `trades[].transaction` | The action performed in the trade, such as Purchase or Sale. |
| `trades[].bioguide_id` | The unique biographical directory identifier assigned to the member of Congress, formatted as an initial letter followed by six digits. |
| `trades[].traded_date` | The calendar date when the transaction occurred, in YYYY-MM-DD format. |
| `trades[].filed_date` | The calendar date when the trade disclosure was officially filed, in YYYY-MM-DD format. |
| `trades[].excess_return_pct` | The calculated percentage excess return relative to a benchmark index. |
| `trades[].chamber` | The congressional chamber of the politician, specified as House or Senate. |

### Notes

- The dataset reflects a fixed rolling window of approximately 300 recent disclosures rather than full historical records.
- To retrieve a specific politician's full historical record using their `bioguide_id`, use [quiverquant/politician-trades](politician-trades.md).
- If you do not know a member's ID, search for it by name using [quiverquant/politician-search](politician-search.md).
- The `transaction` parameter accepts values like `buy` or `Sale` (which matches both full and partial sales).
- Data comes from Quiver Quantitative and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quiverquant/congress-trades.json`](../../../catalog/models/quiverquant/congress-trades.json) · Store page: https://www.sandbase.ai/model/quiverquant/congress-trades
