# Bybit Premium Index API: pricing, parameters and code examples

`bybit/premium-index` · data API · Bybit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bybit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bybit%2Fpremium-index#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see the recent premium of a perpetual over its index.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fpremium-index#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fpremium-index#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bybit/premium-index", "symbol": "SOXLUSDT"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bybit/premium-index', {'symbol': 'SOXLUSDT'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bybit/premium-index", {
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
	result, err := c.Run(ctx, "bybit/premium-index", sandbase.Params{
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

Same call via the path form: `POST /v1/api/bybit/premium-index` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbol` | string | yes | Bybit derivatives symbol name as the site states it, e.g. KORUUSDT, SOXLUSDT, BTCUSDT (USDT perpetual), BTCPERP (USDC perpetual), BTCUSD (inverse). Pattern: ^[A-Z0-9]{2,30}$.  |

## Details

This API returns the recent premium index series for a specified Bybit derivatives contract, reflecting the price difference between the mark price and the underlying index. It outputs approximately 100 one-minute data points sorted in descending chronological order. The endpoint requires a single derivative symbol parameter.

### Use cases

- Predicting upcoming funding rates by analyzing short-term mark-to-index divergences.
- Tracking real-time basis expansion or contraction between perpetual contracts and their spot index.
- Detecting anomalous premium spikes to trigger automated basis arbitrage alerts.
- Evaluating short-term market sentiment and directional leverage pressure on a contract.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bybit/premium-index" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "SOXLUSDT"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbol` | string | Yes | Bybit derivatives symbol name as the site states it, e.g. KORUUSDT, SOXLUSDT, BTCUSDT (USDT perpetual), BTCPERP (USDC perpetual), BTCUSD (inverse). Pattern: ^[A-Z0-9]{2,30}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "observed_at_ms": 1798474647428,
  "rows": [
    {
      "time": "2026-12-28 16:17:00",
      "value": "0.00000000"
    }
  ],
  "source_url": "https://www.bybit.com/x-api/contract/v5/public/support/premium-index-price?symbol=SOXLUSDT&interval=1h",
  "symbol": "SOXLUSDT",
  "time_now_ms": 1798474647296
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of premium index data points included in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the dataset snapshot was captured. |
| `rows[]` | List of one-minute premium index records ordered from newest to oldest. |
| `rows[].time` | Timestamp of the one-minute observation formatted as YYYY-MM-DD HH:MM:SS. |
| `rows[].value` | The premium index value for the minute interval, represented as a decimal string. |
| `symbol` | The queried Bybit derivative symbol, such as SOXLUSDT or BTCUSDT. |
| `time_now_ms` | Current server timestamp in milliseconds at the time of response generation. |

### Notes

- The `symbol` parameter must be an uppercase alphanumeric string (2 to 30 characters) representing a USDT perpetual, USDC perpetual, or inverse contract.
- Querying an unsupported or non-existent contract symbol results in a not_found response.
- To find available contract tickers, use [bybit/derivatives-symbols](derivatives-symbols.md), or review settled rates with [bybit/funding-history](funding-history.md).
- Data comes from Bybit and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bybit/premium-index.json`](../../../catalog/models/bybit/premium-index.json) · Store page: https://www.sandbase.ai/model/bybit/premium-index
