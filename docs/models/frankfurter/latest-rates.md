# Frankfurter ECB Exchange Rates Latest Quotes API: pricing, parameters and code examples

`frankfurter/latest-rates` · data API · Frankfurter ECB Exchange Rates · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/frankfurter-ecb-exchange-rates.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=frankfurter%2Flatest-rates#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use to get current ECB FX rates or convert an amount from a base currency into one or more target currencies.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=frankfurter%2Flatest-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=frankfurter%2Flatest-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "frankfurter/latest-rates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('frankfurter/latest-rates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("frankfurter/latest-rates", {});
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
	result, err := c.Run(ctx, "frankfurter/latest-rates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/frankfurter/latest-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `base` | string |  | 3-letter ISO 4217 base currency code (default 'EUR'). Pattern: ^[A-Za-z]{3}$.  |
| `amount` | number |  | Optional amount to convert (default 1.0).  |
| `symbols` | array |  | Optional target 3-letter ISO 4217 currency codes.  |

## Details

This API returns the latest European Central Bank (ECB) foreign exchange reference rates for a designated base currency. It accepts an optional base currency code, an array of target currency symbols, and an optional conversion amount. By default, it returns rates for 1.0 EUR against all supported currencies.

### Use cases

- Convert store product prices from EUR to customer local currencies at checkout.
- Display current daily foreign exchange reference rates on a financial dashboard.
- Calculate converted totals for multi-currency expense reports.
- Track the latest daily conversion rates between specific currency pairs such as EUR and USD.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/frankfurter/latest-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `amount` | number | No | Optional amount to convert (default 1.0). |
| `base` | string | No | 3-letter ISO 4217 base currency code (default 'EUR'). Pattern: ^[A-Za-z]{3}$. |
| `symbols` | array<string> | No | Optional target 3-letter ISO 4217 currency codes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "amount": 1,
  "base": "EUR",
  "date": "2026-12-28",
  "rates": [
    {
      "currency": "AUD",
      "rate": 1.6424
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `amount` | The numeric value converted from the base currency. |
| `base` | The 3-letter ISO 4217 code for the base currency. |
| `date` | The reference date for the published exchange rates in YYYY-MM-DD format. |
| `rates` | The list of target currencies and their corresponding exchange rates. |
| `rates[].currency` | The 3-letter ISO 4217 code for the target currency. |
| `rates[].rate` | The exchange rate representing the value of the target currency relative to the specified amount and base. |

### Notes

- Currency codes must be 3-letter ISO 4217 codes matching the regex pattern ^[A-Za-z]{3}$.
- Parameters are optional; omitting them defaults to an amount of 1.0, a base of EUR, and all available symbols.
- You can discover all available currency symbols using [frankfurter/currencies](currencies.md).
- To query rates for dates prior to the latest ECB publication, use [frankfurter/historical-rates](historical-rates.md).
- Data comes from Frankfurter ECB Exchange Rates and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/frankfurter/latest-rates.json`](../../../catalog/models/frankfurter/latest-rates.json) · Store page: https://www.sandbase.ai/model/frankfurter/latest-rates
