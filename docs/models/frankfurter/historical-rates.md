# Frankfurter ECB Exchange Rates Historical Quotes API: pricing, parameters and code examples

`frankfurter/historical-rates` · data API · Frankfurter ECB Exchange Rates · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/frankfurter-ecb-exchange-rates.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=frankfurter%2Fhistorical-rates#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use to look up historical ECB FX rates on a specific date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=frankfurter%2Fhistorical-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=frankfurter%2Fhistorical-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "frankfurter/historical-rates", "date": "2024-01-02"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('frankfurter/historical-rates', {'date': '2024-01-02'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("frankfurter/historical-rates", {
  "date": "2024-01-02"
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
	result, err := c.Run(ctx, "frankfurter/historical-rates", sandbase.Params{
		"date": "2024-01-02",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/frankfurter/historical-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `base` | string |  | 3-letter ISO 4217 base currency code (default 'EUR'). Pattern: ^[A-Za-z]{3}$.  |
| `date` | string | yes | ISO date (YYYY-MM-DD, on or after 1999-01-04). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `amount` | number |  | Optional amount to convert (default 1.0).  |
| `symbols` | array |  | Optional target 3-letter ISO 4217 currency codes.  |

## Details

This API returns historical European Central Bank (ECB) reference foreign exchange rates for a single specified date. It requires a `date` parameter in YYYY-MM-DD format for dates on or after 1999-01-04. You can optionally specify a base currency, a target conversion amount, and a subset of target currency symbols.

### Use cases

- Converting cross-border invoices into a reporting currency using the exchange rate on the date of transaction.
- Auditing past financial statements against official ECB reference rates for a specific day.
- Calculating tax liabilities for foreign income received on a particular historical date.
- Backtesting trading and portfolio strategies with exact historical daily exchange rates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/frankfurter/historical-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2024-01-02"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `amount` | number | No | Optional amount to convert (default 1.0). |
| `base` | string | No | 3-letter ISO 4217 base currency code (default 'EUR'). Pattern: ^[A-Za-z]{3}$. |
| `date` | string | Yes | ISO date (YYYY-MM-DD, on or after 1999-01-04). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `symbols` | array<string> | No | Optional target 3-letter ISO 4217 currency codes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "amount": 1,
  "base": "EUR",
  "date": "2024-01-02",
  "rates": [
    {
      "currency": "AUD",
      "rate": 1.6147
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `amount` | The numeric quantity of the base currency used for the conversion calculation. |
| `base` | The 3-letter ISO 4217 code for the base currency, defaulting to EUR. |
| `date` | The reference date for the exchange rates in YYYY-MM-DD format. |
| `rates[]` | An array of exchange rate quote objects for target currencies. |
| `rates[].currency` | The 3-letter ISO 4217 currency code of the target quote currency. |
| `rates[].rate` | The conversion rate value relative to the specified base currency and amount. |

### Notes

- The `date` parameter requires a YYYY-MM-DD format and must be set to 1999-01-04 or later.
- If no `symbols` are supplied in the request, the API returns all available currency pairs for that date.
- To obtain the current day's ECB reference rates, use [frankfurter/latest-rates](latest-rates.md).
- A full list of supported 3-letter currency codes can be retrieved via [frankfurter/currencies](currencies.md).
- Data comes from Frankfurter ECB Exchange Rates and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/frankfurter/historical-rates.json`](../../../catalog/models/frankfurter/historical-rates.json) · Store page: https://www.sandbase.ai/model/frankfurter/historical-rates
