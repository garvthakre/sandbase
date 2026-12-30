# Bybit Derivatives Symbols API: pricing, parameters and code examples

`bybit/derivatives-symbols` · data API · Bybit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bybit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bybit%2Fderivatives-symbols#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A lightweight symbol universe for discovering derivatives symbol names (filter with `query`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fderivatives-symbols#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fderivatives-symbols#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bybit/derivatives-symbols"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bybit/derivatives-symbols', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bybit/derivatives-symbols", {});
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
	result, err := c.Run(ctx, "bybit/derivatives-symbols", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bybit/derivatives-symbols` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows to return (1-1000, default 100).  |
| `query` | string |  | Optional case-insensitive substring filter on the symbol (and name where the list has one). Omit for the whole list.  |

## Details

This API returns the list of all currently quoted Bybit derivatives symbols alongside their UTC-day open prices. It accepts optional parameters to filter symbols by name or ticker and to limit the number of returned records.

### Use cases

- Build an autocomplete or search dropdown for Bybit derivatives trading pairs.
- Enumerate the active Bybit contract universe for scheduled market-wide data ingestion.
- Calculate intraday performance by comparing real-time tickers against the daily open price.
- Filter for specific derivative markets like meme coins or stablecoin-margined contracts using substring search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bybit/derivatives-symbols" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum rows to return (1-1000, default 100). |
| `query` | string | No | Optional case-insensitive substring filter on the symbol (and name where the list has one). Omit for the whole list. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "observed_at_ms": 1798474645854,
  "source_url": "https://www.bybit.com/x-api/contract/v5/public/instrument/open-price?symbol=BTCUSDT",
  "symbols": [
    {
      "open_price": "0.0672",
      "symbol": "0GUSDT"
    }
  ],
  "time_now_ms": 1798474645627,
  "time_zone": "UTC",
  "total": 972
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of symbol records returned in the current response. |
| `observed_at_ms` | Unix millisecond timestamp when the underlying data snapshot was recorded. |
| `source_url` | Original upstream endpoint URL used to retrieve the underlying open price data. |
| `symbols[]` | List of active derivative symbols and their current session open prices. |
| `symbols[].open_price` | The opening price of the contract for the current UTC day, represented as a stringified decimal. |
| `symbols[].symbol` | The trading pair ticker symbol for the derivative contract. |
| `time_now_ms` | Unix millisecond timestamp when the response was generated. |
| `time_zone` | Reference timezone for the daily open price calculation, which is UTC. |
| `total` | Total count of active derivative symbols available across the entire universe. |

### Notes

- The `limit` parameter accepts integers from 1 to 1000 and defaults to 100.
- Use `query` to perform a case-insensitive substring match against contract symbols.
- For detailed contract specifications like tick size, leverage limits, and settlement details, query [bybit/instrument](instrument.md).
- Data comes from Bybit and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bybit/derivatives-symbols.json`](../../../catalog/models/bybit/derivatives-symbols.json) · Store page: https://www.sandbase.ai/model/bybit/derivatives-symbols
