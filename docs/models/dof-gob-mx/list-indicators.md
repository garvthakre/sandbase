# Diario Oficial de la Federacion Economic Indicators API: pricing, parameters and code examples

`dof-gob-mx/list-indicators` · data API · Diario Oficial de la Federacion · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/diario-oficial-de-la-federacion.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dof-gob-mx%2Flist-indicators#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching official Mexican legal/tax exchange rates (DOLAR), inflation-indexed UDIS, and Banxico TIIE rates published in the DOF.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dof-gob-mx%2Flist-indicators#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dof-gob-mx%2Flist-indicators#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dof-gob-mx/list-indicators"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dof-gob-mx/list-indicators', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dof-gob-mx/list-indicators", {});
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
	result, err := c.Run(ctx, "dof-gob-mx/list-indicators", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dof-gob-mx/list-indicators` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive filter on indicator name (e.g. DOLAR, UDIS, TIIE).  |

## Details

This API returns official daily financial indicators published in Mexico's Diario Oficial de la Federación (DOF), such as the USD/MXN exchange rate, UDIS, and interest rates. It accepts an optional search query string to filter returned indicators by name. Sending an empty payload retrieves all active indicators.

### Use cases

- Computing tax and accounting conversions using official Mexican legal exchange rates (DOLAR).
- Adjusting loan balances and financial contracts linked to inflation-indexed UDIS values.
- Updating floating-rate corporate credit terms against published TIIE and CCP interest rates.
- Auditing financial reporting systems against legal figures gazetted in the DOF.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dof-gob-mx/list-indicators" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive filter on indicator name (e.g. DOLAR, UDIS, TIIE). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "name": "DOLAR",
      "published_at": "Mon, 28 Dec 2026 00:00:00 -0600",
      "value": "19.8510",
      "value_date": "28/12/26"
    }
  ],
  "total": 9
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of published financial indicator records. |
| `items[].name` | Indicator code or identifier, such as DOLAR, UDIS, or CCP. |
| `items[].published_at` | Publication date and time in the DOF formatted as an RFC 2822 timestamp with timezone offset. |
| `items[].value` | Published indicator figure represented as a string, formatted as a decimal number or percentage. |
| `items[].value_date` | Effective date of the rate or indicator value in DD/MM/YY format. |
| `total` | Total number of indicator items returned. |

### Notes

- The `query` parameter provides case-insensitive filtering against indicator names like DOLAR, UDIS, or TIIE.
- Values in `items[].value` are string-encoded and may include symbol suffixes such as `%` depending on the indicator type.
- To view full legal texts and non-financial gazette publications, refer to [dof-gob-mx/list-daily-summary](list-daily-summary.md).
- Data comes from Diario Oficial de la Federacion and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dof-gob-mx/list-indicators.json`](../../../catalog/models/dof-gob-mx/list-indicators.json) · Store page: https://www.sandbase.ai/model/dof-gob-mx/list-indicators
