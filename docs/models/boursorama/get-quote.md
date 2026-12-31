# Boursorama Instrument Quote API: pricing, parameters and code examples

`boursorama/get-quote` · data API · Boursorama · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/boursorama.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boursorama%2Fget-quote#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Generic detail for a symbol from search_instruments or suggest_instruments; for bonds prefer get_bond, which maps the bond characteristics to fields.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Fget-quote#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Fget-quote#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boursorama/get-quote", "symbol": "1rPFRCASA010886"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boursorama/get-quote', {'symbol': '1rPFRCASA010886'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boursorama/get-quote", {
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
	result, err := c.Run(ctx, "boursorama/get-quote", sandbase.Params{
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

Same call via the path form: `POST /v1/api/boursorama/get-quote` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbol` | string | yes | Boursorama instrument symbol, e.g. 1rPFRCASA010886 (bond), 1rPTTE (equity), 1rAIKRA (ETF), 0P0001L535 (fund). Get it from search_instruments, suggest_instruments or list_bonds, or from a boursorama.com quote URL.…  |

## Details

This API retrieves quote and session trading data for any instrument on Boursorama, including equities, bonds, ETFs, funds, and indices. It returns core metrics such as last price, session highs and lows, raw quotation table rows, and the active order book when available. Requests require a valid Boursorama instrument symbol.

### Use cases

- Displaying live session metrics including open, high, low, and percentage variation for a portfolio holding.
- Inspecting multi-level bid and ask depth and order sizes through the embedded order book.
- Verifying security metadata such as ISIN, exchange code, and category classifications.
- Parsing exchange quotation parameters like upper and lower trading limits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boursorama/get-quote" \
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
  "category": "BND",
  "currency": null,
  "exchange_code": "PAR",
  "high": 92.63,
  "high_limit": 95.4,
  "info": [
    {
      "label": "ouverture",
      "value": "92,6300"
    }
  ],
  "isin": "FRCASA010886",
  "last": 92.63,
  "low": 92.63,
  "low_limit": 89.86,
  "market_cap": null,
  "name": "CREDIT AGRICOLE 0% 08/04/36 EUR",
  "observed_at_ms": 1798474675118,
  "open": 92.63,
  "order_book": {
    "best_ask": 93.74,
    "best_ask_size": 150000,
    "best_bid": 91.13,
    "lines": [
      {
        "ask": 93.74,
        "ask_orders": 1,
        "ask_size": 150000,
        "bid": 91.13,
        "bid_orders": 1,
        "bid_size": 5100000
      }
    ]
  },
  "previous_close": 92.59,
  "shares_outstanding": null,
  "symbol": "1rPFRCASA010886",
  "ticker": null,
  "trade_date": "2026-12-28 09:00:00",
  "url": "https://www.boursorama.com/bourse/obligations/cours/1rPFRCASA010886/",
  "variation_pct": 0.0432,
  "volume": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | Boursorama instrument identifier matching the requested query symbol. |
| `isin` | International Securities Identification Number for the financial instrument. |
| `last` | Most recently traded price or calculated quote value. |
| `variation_pct` | Percentage change between the current price and previous close. |
| `info[].label` | Label for an item in the quotation summary table, presented as displayed on the exchange page. |
| `info[].value` | String value corresponding to the quotation summary table label. |
| `observed_at_ms` | Unix timestamp in milliseconds when the quote was recorded. |
| `order_book.lines[].bid` | Price offered by buyers at this order book level, or null if no order is active. |
| `order_book.lines[].bid_size` | Total quantity of units or shares requested at the corresponding bid price. |

### Notes

- Valid symbols can be identified using [boursorama/search-instruments](search-instruments.md) or [boursorama/suggest-instruments](suggest-instruments.md).
- For dedicated bond characteristics such as coupon structure and maturity dates, use [boursorama/get-bond](get-bond.md).
- Fields such as `currency`, `ticker`, and `market_cap` will return `null` if the data is not applicable or not published for the instrument category.
- The `order_book` property contains active depth levels only for instruments traded on continuous order-driven markets.
- Data comes from Boursorama and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boursorama/get-quote.json`](../../../catalog/models/boursorama/get-quote.json) · Store page: https://www.sandbase.ai/model/boursorama/get-quote
