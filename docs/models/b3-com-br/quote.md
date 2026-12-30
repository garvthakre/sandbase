# B3 listed companies and indices Quote API: pricing, parameters and code examples

`b3-com-br/quote` · data API · B3 listed companies and indices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/b3-listed-companies-and-indices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=b3-com-br%2Fquote#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For a ticker such as PETR4, VALE3, BOVA11.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fquote#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fquote#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "b3-com-br/quote", "symbol": "PETR4"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('b3-com-br/quote', {'symbol': 'PETR4'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("b3-com-br/quote", {
  "symbol": "PETR4"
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
	result, err := c.Run(ctx, "b3-com-br/quote", sandbase.Params{
		"symbol": "PETR4",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/b3-com-br/quote` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbol` | string | yes | Ticker, e.g. `PETR4`.  |

## Details

This endpoint returns delayed trading quotes for an instrument listed on the B3 Brazilian exchange, including the last price, high, low, open, average price, and traded volume in BRL. It requires a single ticker `symbol` such as PETR4, VALE3, or BOVA11.

### Use cases

- Displaying intraday pricing and percentage changes on Brazilian equity dashboards.
- Tracking daily trading ranges (open, high, low, average) and volume for specific B3 tickers.
- Updating portfolio valuations using delayed end-of-day or intraday market prices.
- Verifying whether a given ticker is actively included in an index composition.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/b3-com-br/quote" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "PETR4"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbol` | string | Yes | Ticker, e.g. `PETR4`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "average": 41.223,
  "change_pct": 0.5360624,
  "country": "BR",
  "currency": "BRL",
  "description": "PETROBRAS PN EDJ N2",
  "high": 41.37,
  "in_index_composition": true,
  "last": 41.26,
  "low": 40.91,
  "market": "Vista",
  "observed_at_ms": 1798474766841,
  "open": 41.04,
  "quoted_at": "2026-12-28 13:19:26",
  "source": "b3.com.br",
  "symbol": "PETR4",
  "total_quantity": 12568,
  "url": "https://cotacao.b3.com.br/mds/api/v1/instrumentQuotation/PETR4"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | The B3 ticker symbol requested, such as PETR4. |
| `last` | The most recent transaction price in BRL. |
| `change_pct` | The percentage change in price compared to the previous close. |
| `open` | The opening price for the trading session in BRL. |
| `high` | The highest price recorded during the trading session in BRL. |
| `low` | The lowest price recorded during the trading session in BRL. |
| `average` | The volume-weighted average price for the session in BRL. |
| `total_quantity` | The total number of units or shares traded during the session. |
| `quoted_at` | The local timestamp of the quotation in YYYY-MM-DD HH:MM:SS format. |
| `in_index_composition` | A boolean indicating whether the asset is currently part of an official B3 index. |

### Notes

- Quotes are subject to delays per B3 market data policy.
- Provide standard uppercase B3 ticker symbols, such as common/preferred shares or ETFs.
- To view broader constituent weights for related indices, reference [b3-com-br/index-portfolio](index-portfolio.md).
- For static corporate details and registration data, query [b3-com-br/company](company.md).
- Data comes from B3 listed companies and indices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/b3-com-br/quote.json`](../../../catalog/models/b3-com-br/quote.json) · Store page: https://www.sandbase.ai/model/b3-com-br/quote
