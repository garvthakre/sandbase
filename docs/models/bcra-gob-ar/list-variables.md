# Central Bank of Argentina Monetary Variables API: pricing, parameters and code examples

`bcra-gob-ar/list-variables` · data API · Central Bank of Argentina · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/central-bank-of-argentina.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcra-gob-ar%2Flist-variables#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding BCRA variable IDs (such as 1 for international reserves, 4 for retail USD/ARS, 5 for wholesale USD/ARS, 7 for BADLAR) and checking their latest reported values.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcra-gob-ar%2Flist-variables#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcra-gob-ar%2Flist-variables#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcra-gob-ar/list-variables"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcra-gob-ar/list-variables', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcra-gob-ar/list-variables", {});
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
	result, err := c.Run(ctx, "bcra-gob-ar/list-variables", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcra-gob-ar/list-variables` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum variables to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive filter matched against variable description, category, or unit (e.g. Reservas internacionales, BADLAR, Tipo de cambio).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |
| `category` | string |  | Optional case-insensitive category filter (e.g. Principales Variables).  |

## Details

This API returns a list of Central Bank of Argentina (BCRA) monetary and macroeconomic variables, including their unique IDs, reporting units, measurement frequencies, coverage dates, and latest recorded values. It accepts optional search filters for category and text matching, alongside standard pagination parameters.

### Use cases

- Look up variable IDs needed to query historical data points for indicators such as reserves, inflation, or interest rates.
- Retrieve the most recent value and reported date for key foreign exchange benchmarks like retail and wholesale USD/ARS.
- Search the central bank catalog using keywords to find relevant series across descriptions, units, and categories.
- Filter available indicators by category to catalog all variables grouped under 'Principales Variables'.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcra-gob-ar/list-variables" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional case-insensitive category filter (e.g. Principales Variables). |
| `limit` | number | No | Maximum variables to return (default 25, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive filter matched against variable description, category, or unit (e.g. Reservas internacionales, BADLAR, Tipo de cambio). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 25,
  "items": [
    {
      "category": "Principales Variables",
      "currency": "ME",
      "description": "Reservas internacionales",
      "first_date": "1996-01-03",
      "id_variable": 1,
      "last_date": "2026-12-22",
      "last_value": 52115,
      "periodicity": "D",
      "series_type": "Saldos",
      "unit": "En millones de USD"
    }
  ],
  "limit": 25,
  "offset": 0,
  "source_url": "https://api.bcra.gob.ar/estadisticas/v4.0/monetarias?limit=25&offset=0",
  "total": 4037
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total count of variables matching the current query criteria across all pages. |
| `items[].id_variable` | The unique integer identifier assigned to the variable by the central bank. |
| `items[].description` | A text description naming the specific macroeconomic or monetary metric. |
| `items[].category` | The classification grouping assigned to the indicator, such as 'Principales Variables'. |
| `items[].last_value` | The latest reported numeric value for the variable. |
| `items[].last_date` | The date of the most recent data point in YYYY-MM-DD format. |
| `items[].first_date` | The earliest date available for the time series in YYYY-MM-DD format. |
| `items[].unit` | The unit of measurement for the series values, such as millions of USD or pesos per US dollar. |
| `items[].periodicity` | The reporting frequency code of the indicator, such as 'D' for daily. |

### Notes

- Pagination is configured via `limit` (defaults to 25, capped at 100) and zero-based `offset`.
- The `query` and `category` parameters are optional and perform case-insensitive substring matching.
- Use the `id_variable` from this endpoint to retrieve historical time series using [bcra-gob-ar/get-variable-series](get-variable-series.md).
- Data comes from Central Bank of Argentina and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcra-gob-ar/list-variables.json`](../../../catalog/models/bcra-gob-ar/list-variables.json) · Store page: https://www.sandbase.ai/model/bcra-gob-ar/list-variables
