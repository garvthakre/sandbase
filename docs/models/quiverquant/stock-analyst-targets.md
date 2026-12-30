# Quiver Quantitative Stock Analyst Targets API: pricing, parameters and code examples

`quiverquant/stock-analyst-targets` · data API · Quiver Quantitative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quiver-quantitative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quiverquant%2Fstock-analyst-targets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Street expectations for a stock.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-analyst-targets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-analyst-targets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quiverquant/stock-analyst-targets", "ticker": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quiverquant/stock-analyst-targets', {'ticker': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quiverquant/stock-analyst-targets", {
  "ticker": "AAPL"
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
	result, err := c.Run(ctx, "quiverquant/stock-analyst-targets", sandbase.Params{
		"ticker": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quiverquant/stock-analyst-targets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ticker` | string | yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$.  |

## Details

This API returns Wall Street analyst price targets, consensus metrics, and rating changes for a specific stock. It requires a single stock ticker as input.

### Use cases

- Track upward or downward revisions in a stock's consensus price target over time.
- Monitor individual broker rating changes such as upgrades or downgrades.
- Display high, low, and median analyst price projections alongside current trading data.
- Assess institutional sentiment by tracking target changes from specific research firms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quiverquant/stock-analyst-targets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ticker": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ticker` | string | Yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "analyst_count": 95,
  "analysts": [
    {
      "analyst_name": "Atif Malik",
      "firm": "Citigroup",
      "new_grade": null,
      "previous_grade": null,
      "price_target": 400,
      "price_when_posted": null,
      "prior_price_target": 365,
      "published_date": "2026-12-14"
    }
  ],
  "currency": "USD",
  "observed_at_ms": 1798474619908,
  "price_targets": {
    "high": 425,
    "low": 245,
    "median": 355,
    "total": 46
  },
  "source_url": "https://www.quiverquant.com/stock/AAPL/",
  "ticker": "AAPL"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `analyst_count` | The total number of analysts tracking the ticker. |
| `price_targets.high` | The highest price target currently issued for the stock, expressed in the currency specified by currency. |
| `price_targets.low` | The lowest price target currently issued for the stock, expressed in the currency specified by currency. |
| `price_targets.median` | The median price target across all tracked analyst estimates. |
| `price_targets.total` | The count of analysts who have provided an active numerical price target. |
| `analysts[].analyst_name` | The full name of the analyst who published the target or rating. |
| `analysts[].firm` | The financial institution or research firm employing the analyst. |
| `analysts[].price_target` | The current price target set by the analyst, or null if the action was strictly a rating update. |
| `analysts[].prior_price_target` | The analyst's previous price target prior to this revision, or null if unrecorded. |
| `analysts[].published_date` | The publication date of the target or rating change in YYYY-MM-DD format. |

### Notes

- The ticker parameter is case-insensitive and accepts 1 to 12 alphanumeric characters, dots, and hyphens (such as AAPL or BRK.B).
- Individual records in the analysts list may contain null for price targets if an entry only represents a grade change, or null for grades if it is purely a target adjustment.
- Compare analyst expectations with current market pricing using [quiverquant/stock-quote](stock-quote.md) or [quiverquant/stock-price-history](stock-price-history.md).
- Data comes from Quiver Quantitative and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quiverquant/stock-analyst-targets.json`](../../../catalog/models/quiverquant/stock-analyst-targets.json) · Store page: https://www.sandbase.ai/model/quiverquant/stock-analyst-targets
