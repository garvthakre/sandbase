# FAA public records Make Model Lookup API: pricing, parameters and code examples

`faa/make-model-lookup` · data API · FAA public records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/faa-public-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=faa%2Fmake-model-lookup#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Fleet-size questions (`how many SR22s are registered in Florida?`), or to find the canonical registry manufacturer/model spelling and MMS code before other lookups.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=faa%2Fmake-model-lookup#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=faa%2Fmake-model-lookup#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "faa/make-model-lookup", "manufacturer": "AIRBUS"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('faa/make-model-lookup', {'manufacturer': 'AIRBUS'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("faa/make-model-lookup", {
  "manufacturer": "AIRBUS"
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
	result, err := c.Run(ctx, "faa/make-model-lookup", sandbase.Params{
		"manufacturer": "AIRBUS",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/faa/make-model-lookup` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `model_param` | string |  | Model name or prefix, e.g. SR22. Omit to list every model of the manufacturer.  |
| `manufacturer` | string | yes | Manufacturer name or prefix, e.g. CIRRUS.  |

## Details

This API resolves aircraft manufacturer and model queries to official FAA registry make/model codes, specifications, and registration counts. It takes a manufacturer name prefix and an optional model prefix, returning matching aircraft classifications, engine configurations, seating capacity, and regional registry counts.

### Use cases

- Look up canonical FAA make/model codes before running queries against airframe search endpoints.
- Determine how many aircraft of a specific model are currently registered across different US states and regions.
- Verify official FAA technical specifications such as engine count, engine type, weight class, and seating capacity for a given model.
- List all registered aircraft models produced by a specific manufacturer.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/faa/make-model-lookup" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"manufacturer": "AIRBUS"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `manufacturer` | string | Yes | Manufacturer name or prefix, e.g. CIRRUS. |
| `model_param` | string | No | Model name or prefix, e.g. SR22. Omit to list every model of the manufacturer. |
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "codes": [
    {
      "aircraft_type": "Fixed Wing Multi-Engine",
      "assigned_by_region": [],
      "category": "Land",
      "certification": "Amateur",
      "code": "3940336",
      "engine_type": "Turbo-fan",
      "engines": 2,
      "kit_code": null,
      "manufacturer": "AIRBUS",
      "model": "A220-300",
      "seats": 160,
      "total_assigned": 0,
      "weight_class": "20,000 and over"
    }
  ],
  "count": 50,
  "manufacturer": "AIRBUS",
  "model": null,
  "observed_at_ms": 1798441144795,
  "page": 1,
  "pages": 4,
  "showing_from": 1,
  "showing_to": 50,
  "source_url": "https://registry.faa.gov/AircraftInquiry/Search/MakeModelResult?Mfrtxt=AIRBUS&Modeltxt=&Page=1",
  "total": 198
}
```

### Response fields

| Field | Meaning |
|---|---|
| `codes[].code` | The unique FAA make/model identifier code as a string. |
| `codes[].model` | The official aircraft model designation. |
| `codes[].aircraft_type` | The airframe type, such as 'Fixed Wing Multi-Engine'. |
| `codes[].engine_type` | The engine propulsion type, such as 'Turbo-fan' or 'Turbo-jet'. |
| `codes[].engines` | The total number of engines on the aircraft. |
| `codes[].seats` | The seating capacity defined for the aircraft record. |
| `codes[].weight_class` | The FAA weight classification category for the aircraft. |
| `codes[].total_assigned` | The total count of active aircraft currently registered under this make/model code. |
| `total` | The total number of matching make/model records found across all pages. |
| `pages` | The total number of available pagination pages for the query. |

### Notes

- The manufacturer and model_param input parameters match as prefixes, allowing searches using partial names.
- Responses are paginated, showing 50 records per page as reflected in count, showing_from, and showing_to.
- The returned code values can be used directly to filter specific models when searching aircraft in [faa/aircraft-search](aircraft-search.md).
- Data comes from FAA public records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/faa/make-model-lookup.json`](../../../catalog/models/faa/make-model-lookup.json) · Store page: https://www.sandbase.ai/model/faa/make-model-lookup
