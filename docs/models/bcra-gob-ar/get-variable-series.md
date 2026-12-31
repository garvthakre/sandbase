# Central Bank of Argentina Variable Time Series API: pricing, parameters and code examples

`bcra-gob-ar/get-variable-series` · data API · Central Bank of Argentina · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/central-bank-of-argentina.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcra-gob-ar%2Fget-variable-series#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get historical time-series data for Central Bank of Argentina monetary indicators by variable ID, with optional date range filters and pagination.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcra-gob-ar%2Fget-variable-series#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcra-gob-ar%2Fget-variable-series#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcra-gob-ar/get-variable-series", "id_variable": 1}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcra-gob-ar/get-variable-series', {'id_variable': 1})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcra-gob-ar/get-variable-series", {
  "id_variable": 1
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
	result, err := c.Run(ctx, "bcra-gob-ar/get-variable-series", sandbase.Params{
		"id_variable": 1,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcra-gob-ar/get-variable-series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `desde` | string |  | Optional start date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `hasta` | string |  | Optional end date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `limit` | number |  | Maximum observations to return (default 30, max 1000).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |
| `id_variable` | number | yes | Numeric BCRA variable ID (from list_variables, e.g. 1 for Reservas internacionales).  |

## Details

This API returns historical time-series data for monetary indicators published by the Central Bank of Argentina (BCRA). It requires a numeric variable identifier and optionally accepts date filters and pagination controls. Responses provide a list of historical observations consisting of dates and their corresponding numeric values.

### Use cases

- Track daily fluctuations in international reserves over a custom date window.
- Monitor historical trends in official wholesale USD to ARS exchange rates.
- Extract historical daily series for benchmark deposit interest rates such as BADLAR.
- Feed macroeconomic time-series data into quantitative forecasting or risk models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcra-gob-ar/get-variable-series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"desde": "2026-12-01", "hasta": "2026-12-18", "id_variable": 1}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `desde` | string | No | Optional start date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `hasta` | string | No | Optional end date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `id_variable` | number | Yes | Numeric BCRA variable ID (from list_variables, e.g. 1 for Reservas internacionales). |
| `limit` | number | No | Maximum observations to return (default 30, max 1000). |
| `offset` | number | No | Zero-based pagination offset (default 0). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "id_variable": 1,
  "item_count": 12,
  "limit": 30,
  "observations": [
    {
      "date": "2026-12-18",
      "value": 51833
    }
  ],
  "offset": 0,
  "source_url": "https://api.bcra.gob.ar/estadisticas/v4.0/monetarias/1?desde=2026-12-01&hasta=2026-12-18&limit=30&offset=0",
  "total": 12
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id_variable` | The numeric identifier of the queried BCRA variable. |
| `item_count` | The number of observation items included in the current response page. |
| `limit` | The maximum number of observation records requested per page. |
| `offset` | The zero-based starting position offset used for pagination. |
| `total` | The total number of observations available for the variable and specified date range. |
| `source_url` | The upstream BCRA URL representing the executed query with its applied parameters. |
| `observations[]` | Array of historical observation records sorted by date. |
| `observations[].date` | The observation date in ISO YYYY-MM-DD format. |
| `observations[].value` | The numeric value of the variable recorded on the given date. |

### Notes

- Dates must be formatted as YYYY-MM-DD for both the `desde` (start date) and `hasta` (end date) parameters.
- Pagination is configured using `limit` (default 30, maximum 1000) and zero-based `offset` (default 0).
- To look up valid variable IDs (such as 1 for international reserves or 5 for wholesale USD/ARS), use the [bcra-gob-ar/list-variables](list-variables.md) API.
- Data comes from Central Bank of Argentina and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcra-gob-ar/get-variable-series.json`](../../../catalog/models/bcra-gob-ar/get-variable-series.json) · Store page: https://www.sandbase.ai/model/bcra-gob-ar/get-variable-series
