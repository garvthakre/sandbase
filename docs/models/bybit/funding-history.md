# Bybit Funding History API: pricing, parameters and code examples

`bybit/funding-history` · data API · Bybit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bybit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bybit%2Ffunding-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Funding rate history for a perpetual.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Ffunding-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Ffunding-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bybit/funding-history", "symbol": "SOXLUSDT"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bybit/funding-history', {'symbol': 'SOXLUSDT'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bybit/funding-history", {
  "symbol": "SOXLUSDT"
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
	result, err := c.Run(ctx, "bybit/funding-history", sandbase.Params{
		"symbol": "SOXLUSDT",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bybit/funding-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `symbol` | string | yes | Bybit derivatives symbol name as the site states it, e.g. KORUUSDT, SOXLUSDT, BTCUSDT (USDT perpetual), BTCPERP (USDC perpetual), BTCUSD (inverse). Pattern: ^[A-Z0-9]{2,30}$.  |

## Details

Returns historical settled funding rates for Bybit perpetual and inverse derivative contracts, ordered from newest to oldest. It requires a contract symbol and supports an optional page number for pagination. Responses deliver 20 records per page alongside pagination metadata.

### Use cases

- Calculate historical carrying costs and funding yields for perpetual swap positions.
- Backtest delta-neutral funding rate arbitrage strategies between spot and derivative markets.
- Analyze market sentiment shifts indicated by transitions between positive and negative funding rates.
- Audit and reconcile historical funding fee settlements across trading accounts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bybit/funding-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "SOXLUSDT"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `symbol` | string | Yes | Bybit derivatives symbol name as the site states it, e.g. KORUUSDT, SOXLUSDT, BTCUSDT (USDT perpetual), BTCPERP (USDC perpetual), BTCUSD (inverse). Pattern: ^[A-Z0-9]{2,30}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "last_page": 34,
  "next_page": 2,
  "observed_at_ms": 1798474645859,
  "page": 1,
  "rows": [
    {
      "funding_rate": "0",
      "id": "3376964",
      "time": "2026-12-28 16:00:00"
    }
  ],
  "source_url": "https://www.bybit.com/x-api/contract/v5/support/query-funding-rate-list?symbol=SOXLUSDT&date=&page=1",
  "symbol": "SOXLUSDT",
  "time_now_ms": 1798474645731
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | The Bybit derivatives symbol that was queried. |
| `page` | The current page number of the returned dataset. |
| `next_page` | The page number for the subsequent batch of records. |
| `last_page` | The final page number available for this symbol's history. |
| `count` | The number of funding rate records returned in the current page. |
| `rows[].id` | Unique numeric string identifier for the funding rate settlement event. |
| `rows[].time` | Timestamp of the funding settlement in YYYY-MM-DD HH:MM:SS format. |
| `rows[].funding_rate` | The settled funding rate expressed as a signed decimal string. |
| `observed_at_ms` | Unix timestamp in milliseconds when the funding data was recorded. |

### Notes

- Symbols must match Bybit uppercase naming conventions (such as USDT perpetuals like SOXLUSDT, USDC perpetuals like BTCPERP, or inverse contracts like BTCUSD); valid symbols can be retrieved via [bybit/derivatives-symbols](derivatives-symbols.md).
- Results return up to 20 rows per page, sorted newest first; advance through older data by incrementing the page parameter up to last_page.
- Querying an invalid or unrecognized symbol returns a not_found error response.
- Funding history can be evaluated alongside open market activity using [bybit/open-interest](open-interest.md).
- Data comes from Bybit and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bybit/funding-history.json`](../../../catalog/models/bybit/funding-history.json) · Store page: https://www.sandbase.ai/model/bybit/funding-history
