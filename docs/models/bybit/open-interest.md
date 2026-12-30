# Bybit Open Interest API: pricing, parameters and code examples

`bybit/open-interest` · data API · Bybit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bybit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bybit%2Fopen-interest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Open interest trend for a perpetual.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fopen-interest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fopen-interest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bybit/open-interest", "symbol": "SOXLUSDT"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bybit/open-interest', {'symbol': 'SOXLUSDT'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bybit/open-interest", {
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
	result, err := c.Run(ctx, "bybit/open-interest", sandbase.Params{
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

Same call via the path form: `POST /v1/api/bybit/open-interest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows to return (1-200, default 50).  |
| `period` | string |  | Period.  |
| `symbol` | string | yes | Bybit derivatives symbol name as the site states it, e.g. KORUUSDT, SOXLUSDT, BTCUSDT (USDT perpetual), BTCPERP (USDC perpetual), BTCUSD (inverse). Pattern: ^[A-Z0-9]{2,30}$.  |

## Details

This API returns historical open interest for a specific Bybit derivatives symbol over a selected time interval, ordered newest first. It requires a valid contract symbol, with optional parameters for the aggregation period and row limit.

### Use cases

- Track position buildup or liquidation across time for a perpetual contract.
- Detect divergence between price movement and derivative contract participation.
- Analyze institutional positioning changes ahead of major market events.
- Feed historical open interest series into algorithmic trading models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bybit/open-interest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "SOXLUSDT"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum rows to return (1-200, default 50). |
| `period` | string | No | Period. |
| `symbol` | string | Yes | Bybit derivatives symbol name as the site states it, e.g. KORUUSDT, SOXLUSDT, BTCUSDT (USDT perpetual), BTCPERP (USDC perpetual), BTCUSD (inverse). Pattern: ^[A-Z0-9]{2,30}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "observed_at_ms": 1798474648523,
  "period": "5min",
  "rows": [
    {
      "open_interest": "1642578.71",
      "timestamp_s": 1798474500
    }
  ],
  "source_url": "https://www.bybit.com/x-api/contract/v5/public/support/open-interest?symbol=SOXLUSDT&period=5min&limit=50",
  "symbol": "SOXLUSDT",
  "time_now_ms": 1798474648382
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of data points returned in the rows array. |
| `observed_at_ms` | Unix millisecond timestamp when the response was generated. |
| `period` | Time aggregation interval used for the open interest buckets, such as 5min. |
| `rows[].open_interest` | Total open interest value for the symbol at the snapshot time, represented as a decimal string. |
| `rows[].timestamp_s` | Unix timestamp in seconds for the start of the open interest interval. |
| `source_url` | Upstream URL query used to fetch the open interest data. |
| `symbol` | Bybit derivatives contract symbol name that was queried. |
| `time_now_ms` | Current server Unix millisecond timestamp. |

### Notes

- The 'symbol' parameter accepts standard Bybit derivatives names matching '^[A-Z0-9]{2,30}$', returning a not_found error for unknown tickers.
- The 'limit' parameter controls the number of returned records and accepts values between 1 and 200, defaulting to 50.
- To discover valid symbols for this endpoint, query [bybit/derivatives-symbols](derivatives-symbols.md).
- Data comes from Bybit and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bybit/open-interest.json`](../../../catalog/models/bybit/open-interest.json) · Store page: https://www.sandbase.ai/model/bybit/open-interest
