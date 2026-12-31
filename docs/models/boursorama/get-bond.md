# Boursorama Bond Details API: pricing, parameters and code examples

`boursorama/get-bond` · data API · Boursorama · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/boursorama.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boursorama%2Fget-bond#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail for a symbol returned by list_bonds, search_instruments or suggest_instruments.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Fget-bond#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Fget-bond#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boursorama/get-bond", "symbol": "1rPFRCASA010886"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boursorama/get-bond', {'symbol': '1rPFRCASA010886'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boursorama/get-bond", {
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
	result, err := c.Run(ctx, "boursorama/get-bond", sandbase.Params{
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

Same call via the path form: `POST /v1/api/boursorama/get-bond` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbol` | string | yes | Boursorama instrument symbol, e.g. 1rPFRCASA010886 (bond), 1rPTTE (equity), 1rAIKRA (ETF), 0P0001L535 (fund). Get it from search_instruments, suggest_instruments or list_bonds, or from a boursorama.com quote URL.…  |

## Details

This API retrieves detailed market quotes, issue parameters, and order book data for a single bond on Boursorama. It requires a Boursorama instrument symbol, which can be retrieved from bond listing or search endpoints. The response includes price as a percentage of nominal value, maturity dates, yield metrics, and active bid/ask levels.

### Use cases

- Inspect current trading yields, duration, and sensitivity metrics for fixed-income risk analysis.
- Check executable pricing and market depth through the embedded bid/ask order book.
- Verify bond issue terms including maturity date, coupon structure, and minimum nominal denomination.
- Confirm trading thresholds, BoursoBank retail account eligibility, and primary exchange listing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boursorama/get-bond" \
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
  "accrued_coupon_pct": 0,
  "average_life": 9,
  "bond_type": "Classique",
  "boursobank_eligibility": "Non éligible Boursobank",
  "category": "BND",
  "characteristics": [
    {
      "label": "nature",
      "value": "0 coupon"
    }
  ],
  "coupon_frequency": "63",
  "currency": null,
  "duration": 9.28,
  "exchange_code": "PAR",
  "high": 92.63,
  "high_limit": 95.4,
  "isin": "FRCASA010886",
  "issue_date": "2026-03-12",
  "issue_price_pct": 0,
  "issuer": "CREDIT AGRICOLE SA",
  "last": 92.63,
  "low": 92.63,
  "low_limit": 89.86,
  "maturity_date": "2036-04-08",
  "name": "CREDIT AGRICOLE 0% 08/04/36 EUR",
  "nature": "0 coupon",
  "nominal": 100,
  "nominal_rate_pct": 0,
  "observed_at_ms": 1798474671200,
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
  "price_sensitivity": 8.87,
  "quote_currency": "EUR",
  "sector": "Banques et institutions de crédit",
  "symbol": "1rPFRCASA010886",
  "ticker": null,
  "trade_date": "2026-12-28 09:00:00",
  "url": "https://www.boursorama.com/bourse/obligations/cours/1rPFRCASA010886/",
  "variation_pct": 0.0432,
  "volume": 0,
  "yield_to_maturity_pct": 4.52
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | The unique Boursorama identifier for the bond instrument. |
| `isin` | The International Securities Identification Number identifying the bond issue. |
| `last` | Most recent traded price, expressed as a percentage of nominal value. |
| `nominal` | The face value denomination of the bond in the issue's base currency. |
| `maturity_date` | The scheduled redemption date of the bond formatted as YYYY-MM-DD. |
| `yield_to_maturity_pct` | Annualized rate of return earned if the bond is held until maturity, expressed as a percentage. |
| `order_book.best_ask` | The lowest executable selling price currently available in the order book, expressed as a percentage of nominal. |
| `order_book.lines[].bid_size` | The total volume or quantity demanded at the corresponding bid price level. |
| `duration` | Macaulay duration measuring the weighted average time until expected cash flows, expressed in years. |

### Notes

- Bond identifiers can be discovered by filtering instruments using [boursorama/list-bonds](list-bonds.md) or [boursorama/search-instruments](search-instruments.md).
- Prices (such as last, open, high, low, and order book quotes) are stated as a percentage of nominal value rather than raw currency amounts.
- Unpopulated fields, such as missing currency or empty order book levels, return as null.
- Data comes from Boursorama and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boursorama/get-bond.json`](../../../catalog/models/boursorama/get-bond.json) · Store page: https://www.sandbase.ai/model/boursorama/get-bond
