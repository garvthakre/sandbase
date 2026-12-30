# Twelve Data Prices Latest API: pricing, parameters and code examples

`twelvedata/prices-latest` · data API · Twelve Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twelve-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twelvedata%2Fprices-latest#inspect)

**Price:** variable (reference: $0.2) · **Modes:** sync

Read one number, the latest trade or the most recent available price, for one symbol.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.2)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twelvedata%2Fprices-latest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twelvedata%2Fprices-latest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twelvedata/prices-latest", "symbol": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twelvedata/prices-latest', {'symbol': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twelvedata/prices-latest", {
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
	result, err := c.Run(ctx, "twelvedata/prices-latest", sandbase.Params{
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

Same call via the path form: `POST /v1/api/twelvedata/prices-latest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dp` | number |  | Decimal places from 0 to 11. Default 5.  |
| `figi` | string |  | FIGI for one instrument. Twelve Data limits this parameter to Ultra and Enterprise plans.  |
| `isin` | string |  | ISIN for one instrument. Returning ISIN values in the body needs the ISIN add-on.  |
| `type` | string |  | Asset class, used to disambiguate a ticker.  |
| `cusip` | string |  | CUSIP for one instrument. Returning CUSIP values in the body needs the CUSIP add-on.  |
| `symbol` | string |  | Ticker. One instrument, such as AAPL, EUR/USD, or BTC/USD. A comma-separated list is not accepted.  |
| `country` | string |  | Country name or ISO code, such as United States or US.  |
| `prepost` | boolean |  | Include US equity pre-market and post-market data. Twelve Data limits this to Pro and Venture plans and above, at 1min, 5min, 15min, and 30min. Default false.  |
| `exchange` | string |  | Exchange name, such as NASDAQ.  |
| `mic_code` | string |  | ISO 10383 MIC, such as XNAS.  |

## Details

This API returns the latest trade price or most recent available price for a single financial instrument as a decimal string. It requires a single ticker symbol, such as an equity, forex pair, or cryptocurrency, and accepts optional filters like exchange, country, and MIC code. Users can also configure the number of decimal places and optionally include US equity extended-hours trading data.

### Use cases

- Display current asset prices on an investment tracking dashboard.
- Fetch real-time foreign exchange rates for live currency conversion.
- Trigger alert notifications when a stock or cryptocurrency reaches a target price.
- Calculate current total valuations across holdings in a portfolio management tool.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twelvedata/prices-latest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbol` | string | No | Ticker. One instrument, such as AAPL, EUR/USD, or BTC/USD. A comma-separated list is not accepted. |
| `figi` | string | No | FIGI for one instrument. Twelve Data limits this parameter to Ultra and Enterprise plans. |
| `isin` | string | No | ISIN for one instrument. Returning ISIN values in the body needs the ISIN add-on. |
| `cusip` | string | No | CUSIP for one instrument. Returning CUSIP values in the body needs the CUSIP add-on. |
| `exchange` | string | No | Exchange name, such as NASDAQ. |
| `mic_code` | string | No | ISO 10383 MIC, such as XNAS. |
| `country` | string | No | Country name or ISO code, such as United States or US. |
| `type` | string | No | Asset class, used to disambiguate a ticker. |
| `prepost` | boolean | No | Include US equity pre-market and post-market data. Twelve Data limits this to Pro and Venture plans and above, at 1min, 5min, 15min, and 30min. Default false. |
| `dp` | number | No | Decimal places from 0 to 11. Default 5. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "price": "344.13"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price` | The latest trade price or most recent available price for the requested instrument, formatted as a decimal string. |

### Notes

- The symbol parameter accepts only one instrument ticker; comma-separated lists are not supported.
- The dp parameter adjusts decimal precision from 0 to 11 places, defaulting to 5.
- Extended-hours US equity pricing can be included by setting the prepost parameter to true.
- Use [twelvedata/prices-quote](prices-quote.md) when full session metrics like open, high, low, close, and volume are required.
- Data comes from Twelve Data and is returned as the source publishes it.

### Pricing

$0.2 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twelvedata/prices-latest.json`](../../../catalog/models/twelvedata/prices-latest.json) · Store page: https://www.sandbase.ai/model/twelvedata/prices-latest
