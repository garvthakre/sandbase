# Boursorama Get Last Trades API: pricing, parameters and code examples

`boursorama/get-last-trades` · data API · Boursorama · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/boursorama.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boursorama%2Fget-last-trades#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent prints for a symbol; an empty list means no trade today.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Fget-last-trades#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Fget-last-trades#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boursorama/get-last-trades", "symbol": "1rPFRCASA010886"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boursorama/get-last-trades', {'symbol': '1rPFRCASA010886'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boursorama/get-last-trades", {
  "symbol": "1rPFRCASA010886"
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
	result, err := c.Run(ctx, "boursorama/get-last-trades", sandbase.Params{
		"symbol": "1rPFRCASA010886",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boursorama/get-last-trades` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbol` | string | yes | Boursorama instrument symbol, e.g. 1rPFRCASA010886 (bond), 1rPTTE (equity), 1rAIKRA (ETF), 0P0001L535 (fund). Get it from search_instruments, suggest_instruments or list_bonds, or from a boursorama.com quote URL.…  |

## Details

This API retrieves the list of recent trade executions for a specified financial instrument during the current trading session. It accepts a single Boursorama instrument symbol to return execution timestamps, prices, and quantities. If no trades have occurred during the current session, the API returns an empty trades list.

### Use cases

- Monitor the most recent intraday trade executions for equities, bonds, or ETFs.
- Check whether a specific instrument has recorded any trading activity during the current session.
- Audit execution prices and volumes against live order book movements.
- Display recent time-and-sales data widgets within financial tracking dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boursorama/get-last-trades" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "1rPFRCASA010886"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbol` | string | Yes | Boursorama instrument symbol, e.g. 1rPFRCASA010886 (bond), 1rPTTE (equity), 1rAIKRA (ETF), 0P0001L535 (fund). Get it from search_instruments, suggest_instruments or list_bonds, or from a boursorama.com quote URL. Pattern: ^[A-Za-z0-9._$-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "observed_at_ms": 1798474679168,
  "real_time": true,
  "source_url": "https://www.boursorama.com/cours/1rPFRCASA010886/_dernieres-transactions",
  "symbol": "1rPFRCASA010886",
  "trades": [
    {
      "price": 92.63,
      "quantity": 0,
      "time": "09:00:00"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of trade records returned in the current response. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the trade data was recorded. |
| `real_time` | A boolean flag indicating whether the reported trade data is real-time. |
| `source_url` | The web URL on Boursorama where the trade transactions are displayed. |
| `symbol` | The Boursorama instrument identifier matching the request. |
| `trades[].price` | The execution price of the trade as a floating-point number. |
| `trades[].quantity` | The number of units or shares transacted in the trade execution. |
| `trades[].time` | The time of day the trade was executed, formatted as HH:mm:ss. |

### Notes

- The required `symbol` parameter must match the pattern `^[A-Za-z0-9._$-]+$` and can be retrieved using [boursorama/search-instruments](search-instruments.md) or [boursorama/suggest-instruments](suggest-instruments.md).
- An empty `trades` array indicates that no transactions have taken place for the instrument during the current trading session.
- For general pricing summaries or daily open/high/low/close data, refer to [boursorama/get-quote](get-quote.md).
- Data comes from Boursorama and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boursorama/get-last-trades.json`](../../../catalog/models/boursorama/get-last-trades.json) · Store page: https://www.sandbase.ai/model/boursorama/get-last-trades
