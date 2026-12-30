# bid.cars Makes Models API: pricing, parameters and code examples

`bid-cars/makes-models` · data API · bid.cars · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bid-cars.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bid-cars%2Fmakes-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover valid `make` / `model` / `vehicle_type` values for `search_lots`, or count active lots per model.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bid-cars%2Fmakes-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bid-cars%2Fmakes-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bid-cars/makes-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bid-cars/makes-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bid-cars/makes-models", {});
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
	result, err := c.Run(ctx, "bid-cars/makes-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bid-cars/makes-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string |  | Make to restrict to, e.g. `Ferrari`.  |
| `vehicle_type` | string |  | Vehicle type as the taxonomy spells it (Automobile, Motorcycle, ATV, Personal Watercraft, Snowmobile, ...).  |

## Details

This API returns the vehicle taxonomy used by bid.cars, providing valid vehicle types, makes, and models alongside their current active auction lot counts. It accepts optional filter parameters for specific vehicle types and makes, or returns the entire catalog when passed an empty request body.

### Use cases

- Populate dynamic make and model selection dropdowns in vehicle search interfaces.
- Validate taxonomy values before constructing filter queries for the search API.
- Track active auction inventory volume across specific vehicle makes and models.
- Discover all supported models within specialized vehicle types such as motorcycles or ATVs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bid-cars/makes-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | No | Make to restrict to, e.g. `Ferrari`. |
| `vehicle_type` | string | No | Vehicle type as the taxonomy spells it (Automobile, Motorcycle, ATV, Personal Watercraft, Snowmobile, ...). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1443,
  "country": "US",
  "entries": [
    {
      "active_lots": 6,
      "make": "Acura",
      "model": "CL",
      "name": "Acura CL",
      "vehicle_type": "Automobile"
    }
  ],
  "make": null,
  "observed_at_ms": 1798476069926,
  "vehicle_type": null,
  "vehicle_types": [
    "Automobile"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of make and model combinations returned in the response. |
| `country` | Two-letter country code for the auction inventory region, such as US. |
| `entries[].active_lots` | Count of auction lots currently active for this specific make and model. |
| `entries[].make` | Manufacturer or brand name of the vehicle. |
| `entries[].model` | Specific model designation of the vehicle. |
| `entries[].name` | Combined make and model label for display purposes. |
| `entries[].vehicle_type` | Broad category classification for the entry, such as Automobile, Motorcycle, or ATV. |
| `observed_at_ms` | Timestamp when the active lot counts were recorded, represented in milliseconds since Unix epoch. |
| `vehicle_types[]` | List of all distinct top-level vehicle type categories present in the taxonomy. |

### Notes

- Filters for make and vehicle_type are case-insensitive; requesting a value not present in the catalog returns a not_found state.
- Active lot counts and taxonomy entries are edge-cached for up to one hour.
- Taxonomy values retrieved from this endpoint can be passed directly as search filters in [bid-cars/search-lots](search-lots.md).
- Data comes from bid.cars and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bid-cars/makes-models.json`](../../../catalog/models/bid-cars/makes-models.json) · Store page: https://www.sandbase.ai/model/bid-cars/makes-models
