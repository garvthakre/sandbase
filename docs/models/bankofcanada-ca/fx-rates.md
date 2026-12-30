# Bank of Canada Fx Rates API: pricing, parameters and code examples

`bankofcanada-ca/fx-rates` · data API · Bank of Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bank-of-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bankofcanada-ca%2Ffx-rates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get daily average foreign exchange rates relative to the Canadian dollar. Query by currency codes, single date, date range, or recent observations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Ffx-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Ffx-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bankofcanada-ca/fx-rates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bankofcanada-ca/fx-rates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bankofcanada-ca/fx-rates", {});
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
	result, err := c.Run(ctx, "bankofcanada-ca/fx-rates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bankofcanada-ca/fx-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | One day, YYYY-MM-DD. Weekends and Bank holidays have no rates (not_found). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `recent` | number |  | The latest N observations per series instead of a date or range.  |
| `end_date` | string |  | Range end, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `currencies` | array |  | ISO 4217 codes, e.g. ["USD", "EUR"]. Case-insensitive; CAD is not a series. Default: every currently published rate.  |
| `start_date` | string |  | Range start, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns Bank of Canada daily average foreign exchange rates, providing the value of foreign currencies relative to the Canadian dollar as well as their inverse values. By default, it returns the latest business day's rates for all published currencies, but requests can be filtered by specific currency codes, a single date, a date range, or the latest N observations.

### Use cases

- Converting foreign transaction totals into Canadian dollars for corporate tax and accounting records.
- Updating daily reference exchange rates in billing and financial software.
- Analyzing historical USD/CAD or EUR/CAD currency movement over a designated date range.
- Retrieving the latest business day closing rates across all supported currencies for portfolio valuation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bankofcanada-ca/fx-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currencies` | array<string> | No | ISO 4217 codes, e.g. ["USD", "EUR"]. Case-insensitive; CAD is not a series. Default: every currently published rate. |
| `date` | string | No | One day, YYYY-MM-DD. Weekends and Bank holidays have no rates (not_found). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `end_date` | string | No | Range end, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `recent` | number | No | The latest N observations per series instead of a date or range. |
| `start_date` | string | No | Range start, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: Bank of Canada",
  "currencies": [
    "AUD"
  ],
  "latest_date": "2026-12-24",
  "note": "Bank of Canada daily exchange rates are indicative averages of aggregated quotes, published once each business day by 16:30 ET as Canadian dollars per unit o...",
  "observed_at_ms": 1798474914792,
  "rate_count": 27,
  "rates": [
    {
      "cad_per_unit": 0.9354,
      "currency": "AUD",
      "date": "2026-12-24",
      "label": "AUD/CAD",
      "series": "FXAUDCAD",
      "units_per_cad": 1.0690614
    }
  ],
  "source_url": "https://www.bankofcanada.ca/valet/observations/group/FX_RATES_DAILY/json?recent=1",
  "terms_url": "https://www.bankofcanada.ca/terms/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `latest_date` | The most recent observation date included in the response, formatted as YYYY-MM-DD. |
| `rate_count` | The total number of rate observation objects returned in the rates array. |
| `currencies[]` | An ISO 4217 three-letter currency code included in the query results. |
| `rates[].currency` | The ISO 4217 currency code of the foreign currency being quoted. |
| `rates[].date` | The date of the rate observation, formatted as YYYY-MM-DD. |
| `rates[].cad_per_unit` | The exchange rate expressed as Canadian dollars per one unit of the foreign currency. |
| `rates[].units_per_cad` | The inverse exchange rate expressed as units of foreign currency per one Canadian dollar. |
| `rates[].series` | The Bank of Canada series identifier for the currency pair (e.g., FXAUDCAD). |

### Notes

- All date parameters (date, start_date, end_date) require YYYY-MM-DD format; requests targeting weekends or official bank holidays will return no data.
- The currencies array accepts case-insensitive ISO 4217 codes (e.g., ["USD", "EUR"]); CAD serves as the base currency and is not a valid series code.
- Rates are published once each business day by 16:30 Eastern Time.
- To access broader non-FX data series published by the central bank, see [bankofcanada-ca/observations](observations.md).
- Data comes from Bank of Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bankofcanada-ca/fx-rates.json`](../../../catalog/models/bankofcanada-ca/fx-rates.json) · Store page: https://www.sandbase.ai/model/bankofcanada-ca/fx-rates
