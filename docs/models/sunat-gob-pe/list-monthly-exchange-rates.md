# SUNAT Peru Tax & Customs List Monthly Exchange Rates API: pricing, parameters and code examples

`sunat-gob-pe/list-monthly-exchange-rates` · data API · SUNAT Peru Tax & Customs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sunat-peru-tax-customs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sunat-gob-pe%2Flist-monthly-exchange-rates#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving historical monthly SUNAT exchange rate tables for Peruvian tax reconciliation and financial reporting.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sunat-gob-pe%2Flist-monthly-exchange-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sunat-gob-pe%2Flist-monthly-exchange-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sunat-gob-pe/list-monthly-exchange-rates", "month": 10, "year": 2000}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sunat-gob-pe/list-monthly-exchange-rates', {'month': 10, 'year': 2000})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sunat-gob-pe/list-monthly-exchange-rates", {
  "month": 10,
  "year": 2000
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
	result, err := c.Run(ctx, "sunat-gob-pe/list-monthly-exchange-rates", sandbase.Params{
		"month": 10,
		"year": 2000,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sunat-gob-pe/list-monthly-exchange-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number | yes | Four-digit calendar year (e.g. 2026).  |
| `month` | number | yes | Calendar month from 1 (January) to 12 (December).  |

## Details

This API retrieves official daily USD to PEN buy and sell exchange rates published by SUNAT for a specified month and year. It accepts a numerical month (1 through 12) and a four-digit year to return the full monthly table. Use this endpoint to access historical currency conversion data used for Peruvian tax and accounting calculations.

### Use cases

- Reconcile monthly foreign currency transactions against official SUNAT rates for corporate tax filings.
- Convert historical USD revenue and expenses into Peruvian Soles for monthly financial reporting.
- Audit prior-period VAT and income tax declarations using official historical exchange tables.
- Populate accounting software with official daily exchange rates across an entire calendar month.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sunat-gob-pe/list-monthly-exchange-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"month": 10, "year": 2000}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `month` | number | Yes | Calendar month from 1 (January) to 12 (December). |
| `year` | number | Yes | Four-digit calendar year (e.g. 2026). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "month": 10,
  "rates": [
    {
      "buy": 3.507,
      "date": "02/10/2000",
      "sell": 3.51
    }
  ],
  "total": 22,
  "url": "https://e-consulta.sunat.gob.pe/cl-at-ittipcam/tcS01Alias/listarTipoCambio",
  "year": 2000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `month` | The calendar month of the retrieved rates as an integer from 1 to 12. |
| `year` | The four-digit calendar year corresponding to the requested exchange rates. |
| `total` | The total number of published daily exchange rate records returned for the month. |
| `url` | The official SUNAT query URL where the source exchange rate table was published. |
| `rates[]` | Array containing the daily exchange rate entries for each recorded day in the month. |
| `rates[].date` | The date of the published rate formatted as DD/MM/YYYY. |
| `rates[].buy` | The official purchase (buy) exchange rate of USD in Peruvian Soles (PEN). |
| `rates[].sell` | The official sale (sell) exchange rate of USD in Peruvian Soles (PEN). |

### Notes

- The `month` parameter must be an integer between 1 and 12, and `year` must be a four-digit number.
- The total count reflects the number of business days SUNAT published rates for that month, excluding weekends and official holidays.
- For individual date lookups rather than full monthly tables, use [sunat-gob-pe/get-daily-exchange-rate](get-daily-exchange-rate.md).
- Data comes from SUNAT Peru Tax & Customs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sunat-gob-pe/list-monthly-exchange-rates.json`](../../../catalog/models/sunat-gob-pe/list-monthly-exchange-rates.json) · Store page: https://www.sandbase.ai/model/sunat-gob-pe/list-monthly-exchange-rates
