# Bybit Prices API: pricing, parameters and code examples

`bybit/prices` · data API · Bybit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bybit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bybit%2Fprices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The quickest read of mark price and index price for a known derivatives symbol such as KORUUSDT or SOXLUSDT.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fprices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fprices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bybit/prices", "symbols": ["KORUUSDT", "SOXLUSDT"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bybit/prices', {'symbols': ['KORUUSDT', 'SOXLUSDT']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bybit/prices", {
  "symbols": [
    "KORUUSDT",
    "SOXLUSDT"
  ]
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
	result, err := c.Run(ctx, "bybit/prices", sandbase.Params{
		"symbols": []any{"KORUUSDT", "SOXLUSDT"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bybit/prices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbols` | array | yes | Derivatives symbol names to price.  |

## Details

Returns current last, mark, and index prices for specified Bybit derivatives symbols, including USDT perpetuals, USDC perpetuals, and inverse contracts. Requests require an array of derivatives symbol names. The response provides pricing for valid symbols along with a list of any unrecognized tickers.

### Use cases

- Track the live mark price of active derivative positions to monitor liquidation risk.
- Calculate price basis and premium by comparing the index price against the last traded price.
- Batch-poll current price snapshots for up to 50 derivatives contracts in a single request.
- Verify whether specific contract symbols are currently active or unlisted via the missing list.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bybit/prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbols": ["KORUUSDT", "SOXLUSDT"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbols` | array<string> | Yes | Derivatives symbol names to price. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "missing": [],
  "observed_at_ms": 1798477644187,
  "prices": [
    {
      "index_price": "6.19",
      "last_price": "6.03",
      "mark_price": "6.03",
      "symbol": "KORUUSDT",
      "url": "https://www.bybit.com/trade/usdt/KORUUSDT"
    }
  ],
  "source_url": "https://www.bybit.com/x-api/contract/v5/public/support/symbol-price?symbol=KORUUSDT%2CSOXLUSDT",
  "time_now_ms": 1798477644048
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of priced symbols returned in the prices array. |
| `missing` | Array of requested symbol strings that are not listed or could not be found. |
| `observed_at_ms` | Unix timestamp in milliseconds when the prices were recorded. |
| `prices[].symbol` | Bybit derivatives contract symbol name, such as KORUUSDT. |
| `prices[].last_price` | Most recent executed trade price of the contract, expressed as a string. |
| `prices[].mark_price` | Current mark price used for margin and liquidation rules, expressed as a string. |
| `prices[].index_price` | Underlying index price of the asset, expressed as a string. |
| `prices[].url` | Direct URL to the web trading page for the derivative contract. |
| `time_now_ms` | Unix timestamp in milliseconds reported by the source server at response time. |

### Notes

- A single request accepts up to 50 symbol strings in the symbols array.
- Requested tickers that do not exist on Bybit are omitted from prices and returned in the missing array.
- To look up valid contract names before requesting prices, use [bybit/derivatives-symbols](derivatives-symbols.md) or [bybit/search](search.md).
- Data comes from Bybit and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bybit/prices.json`](../../../catalog/models/bybit/prices.json) · Store page: https://www.sandbase.ai/model/bybit/prices
