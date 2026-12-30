# Bybit Tradfi Tickers API: pricing, parameters and code examples

`bybit/tradfi-tickers` · data API · Bybit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bybit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bybit%2Ftradfi-tickers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover TradFi symbols (XAUUSD, EURUSD, SOXL.s) and read their last price; filter with `query`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Ftradfi-tickers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Ftradfi-tickers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bybit/tradfi-tickers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bybit/tradfi-tickers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bybit/tradfi-tickers", {});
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
	result, err := c.Run(ctx, "bybit/tradfi-tickers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bybit/tradfi-tickers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows to return (1-2000, default 100).  |
| `query` | string |  | Optional case-insensitive substring filter on the symbol (and name where the list has one). Omit for the whole list.  |

## Details

This API returns ticker data for Bybit TradFi (MT5) instruments, including forex pairs, commodities, indices, metals, and stock CFDs. Each entry provides the symbol, latest price, and 24-hour price change. Requests accept an optional substring filter via `query` and an optional `limit` to control the number of returned rows.

### Use cases

- Check current prices and 24-hour price movements for forex pairs and precious metals such as EURUSD or XAUUSD.
- Search for specific stock CFDs and indices available on Bybit TradFi using symbol substrings.
- Enumerate the complete list of TradFi MT5 instruments to maintain an active symbol catalog.
- Identify top daily market movers across traditional financial asset classes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bybit/tradfi-tickers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum rows to return (1-2000, default 100). |
| `query` | string | No | Optional case-insensitive substring filter on the symbol (and name where the list has one). Omit for the whole list. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "observed_at_ms": 1798474652591,
  "source_url": "https://www.bybit.com/x-api/fapi/copymt5/tickers",
  "tickers": [
    {
      "change_24h": "0.0034",
      "price": "185.42",
      "symbol": "A"
    }
  ],
  "time_now_ms": 1798474652241,
  "total": 1266
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of ticker records returned in the current response. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was observed. |
| `source_url` | The upstream URL from which the ticker data was gathered. |
| `tickers[]` | Array of TradFi market ticker entries. |
| `tickers[].change_24h` | The 24-hour price change as a decimal ratio formatted as a string. |
| `tickers[].price` | The last traded price of the instrument formatted as a numeric string. |
| `tickers[].symbol` | The TradFi instrument symbol, such as a stock ticker, forex pair, or commodity. |
| `time_now_ms` | Unix timestamp in milliseconds at the time of request processing. |
| `total` | Total number of available TradFi symbols matching the query. |

### Notes

- The `limit` parameter accepts values from 1 to 2000 and defaults to 100.
- The `query` parameter performs a case-insensitive substring search across symbol names; omit it to retrieve the unfiltered list.
- For standard cryptocurrency prices and tokens, see [bybit/prices](prices.md) or [bybit/tokenized-stocks](tokenized-stocks.md).
- Data comes from Bybit and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bybit/tradfi-tickers.json`](../../../catalog/models/bybit/tradfi-tickers.json) · Store page: https://www.sandbase.ai/model/bybit/tradfi-tickers
