# SUNAT Peru Tax & Customs List Uit Values API: pricing, parameters and code examples

`sunat-gob-pe/list-uit-values` · data API · SUNAT Peru Tax & Customs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sunat-peru-tax-customs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sunat-gob-pe%2Flist-uit-values#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up Peru's official annual UIT reference amount for tax brackets, fines, and statutory thresholds.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sunat-gob-pe%2Flist-uit-values#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sunat-gob-pe%2Flist-uit-values#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sunat-gob-pe/list-uit-values"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sunat-gob-pe/list-uit-values', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sunat-gob-pe/list-uit-values", {});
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
	result, err := c.Run(ctx, "sunat-gob-pe/list-uit-values", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sunat-gob-pe/list-uit-values` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Optional specific year to filter (e.g. 2026).  |
| `limit` | number |  | Maximum rows to return (default 25).  |

## Details

This API returns the official historical table of Peru's Unidad Impositiva Tributaria (UIT) values denominated in Peruvian soles (PEN), along with their enacting legal decrees. It accepts optional filter parameters for a specific year and a result count limit.

### Use cases

- Calculate Peruvian income tax brackets and statutory deduction thresholds for payroll processing.
- Determine municipal, labor, or tax fines that are pegged to multiples of the official UIT.
- Verify historical tax compliance and audit figures against the official UIT rate of past fiscal years.
- Compute legal entity registration and transaction thresholds defined by Peruvian statutory regulations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sunat-gob-pe/list-uit-values" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum rows to return (default 25). |
| `year` | number | No | Optional specific year to filter (e.g. 2026). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "legal_basis": "D.S. N° 301-2025-EF",
      "notes": null,
      "value_pen": 5500,
      "year": 2026
    }
  ],
  "returned": 25,
  "total": 35,
  "url": "https://www.sunat.gob.pe/indicestasas/uit.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of UIT values and their corresponding legal references by year. |
| `items[].legal_basis` | Official legal decree or standard (such as a Decreto Supremo) establishing the UIT value for that year. |
| `items[].notes` | Supplementary remarks or regulatory qualifications, or null if none apply. |
| `items[].value_pen` | Value of one UIT in Peruvian soles (PEN) as an integer. |
| `items[].year` | Four-digit calendar year to which the UIT value applies. |
| `returned` | Number of records returned in the current response. |
| `total` | Total count of historical UIT records available in the dataset. |
| `url` | Official SUNAT source URL where the table was published. |

### Notes

- The `limit` parameter caps the number of rows returned and defaults to 25 if omitted.
- Filter for a single tax year by passing a four-digit integer to the `year` parameter.
- To convert PEN tax thresholds into foreign currencies, pair these values with [sunat-gob-pe/get-daily-exchange-rate](get-daily-exchange-rate.md) or [sunat-gob-pe/list-monthly-exchange-rates](list-monthly-exchange-rates.md).
- Data comes from SUNAT Peru Tax & Customs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sunat-gob-pe/list-uit-values.json`](../../../catalog/models/sunat-gob-pe/list-uit-values.json) · Store page: https://www.sandbase.ai/model/sunat-gob-pe/list-uit-values
