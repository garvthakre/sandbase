# Central Bank of Argentina Get Exchange Rates API: pricing, parameters and code examples

`bcra-gob-ar/get-exchange-rates` · data API · Central Bank of Argentina · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/central-bank-of-argentina.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcra-gob-ar%2Fget-exchange-rates#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking official Argentine Peso (ARS) exchange rates and cross rates published by BCRA for one or all currencies on a given date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcra-gob-ar%2Fget-exchange-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcra-gob-ar%2Fget-exchange-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcra-gob-ar/get-exchange-rates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcra-gob-ar/get-exchange-rates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcra-gob-ar/get-exchange-rates", {});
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
	result, err := c.Run(ctx, "bcra-gob-ar/get-exchange-rates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcra-gob-ar/get-exchange-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Optional date (YYYY-MM-DD). Omit for the latest available trading day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `currency` | string |  | Optional ISO currency code filter (case-insensitive, e.g. USD, EUR, BRL).  |

## Details

This API returns official daily foreign exchange rates and cross rates published by the Central Bank of Argentina (BCRA). It accepts an optional date in YYYY-MM-DD format and an optional ISO currency code filter. If no parameters are provided, it returns all currency rates for the latest available trading day.

### Use cases

- Convert foreign currency transactions into Argentine Pesos (ARS) using official BCRA closing rates.
- Track historical exchange rate records for specific trading dates.
- Retrieve official cross rates relative to reference currencies for multi-currency accounting.
- Audit financial reporting and tax filings against official Argentine foreign exchange fixings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcra-gob-ar/get-exchange-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | Optional ISO currency code filter (case-insensitive, e.g. USD, EUR, BRL). |
| `date` | string | No | Optional date (YYYY-MM-DD). Omit for the latest available trading day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "2026-12-24",
  "item_count": 39,
  "rates": [
    {
      "ars_rate": 0,
      "cross_rate": 0.000613,
      "currency_code": "ARS",
      "description": "PESO"
    }
  ],
  "source_url": "https://api.bcra.gob.ar/estadisticascambiarias/v1.0/Cotizaciones"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date` | The publication date for the exchange rates in YYYY-MM-DD format. |
| `item_count` | The total number of currency rate objects included in the response. |
| `rates` | List of currency rate records for the specified date. |
| `rates[].ars_rate` | The exchange rate of the foreign currency expressed in Argentine Pesos (ARS). |
| `rates[].cross_rate` | The cross rate of the currency relative to the reference base currency. |
| `rates[].currency_code` | The three-letter ISO currency code (such as ARS, AUD, or USD). |
| `rates[].description` | The official Spanish-language name or description of the currency. |
| `source_url` | The originating publication URL for the exchange rate dataset. |

### Notes

- The date parameter requires the YYYY-MM-DD format; non-trading days such as weekends and holidays will not have published rates.
- The currency parameter accepts case-insensitive 3-letter ISO codes (e.g., USD, EUR, BRL) to filter the results to a single currency.
- For broader macroeconomic indicators and time series, query [bcra-gob-ar/get-variable-series](get-variable-series.md).
- Data comes from Central Bank of Argentina and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcra-gob-ar/get-exchange-rates.json`](../../../catalog/models/bcra-gob-ar/get-exchange-rates.json) · Store page: https://www.sandbase.ai/model/bcra-gob-ar/get-exchange-rates
