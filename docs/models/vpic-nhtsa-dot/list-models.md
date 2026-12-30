# NHTSA vPIC vehicle decoder List Models API: pricing, parameters and code examples

`vpic-nhtsa-dot/list-models` · data API · NHTSA vPIC vehicle decoder · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa-vpic-vehicle-decoder.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vpic-nhtsa-dot%2Flist-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate what a make sold in a model year (1981+), or resolve a model ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vpic-nhtsa-dot/list-models", "make": "HONDA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vpic-nhtsa-dot/list-models', {'make': 'HONDA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vpic-nhtsa-dot/list-models", {
  "make": "HONDA"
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
	result, err := c.Run(ctx, "vpic-nhtsa-dot/list-models", sandbase.Params{
		"make": "HONDA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vpic-nhtsa-dot/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string | yes | Make name exactly as vPIC spells it (`honda`, case-insensitive) or numeric make ID (`474`).  |
| `model_year` | number |  | Model year.  |
| `vehicle_type` | string |  | Vehicle type name as vPIC accepts it: `car`, `truck`, `motorcycle`, `mpv`, `bus`, `trailer`, ...  |

## Details

This API returns the vehicle models cataloged by NHTSA for a specified vehicle make. Requests require a make name or numeric make ID, and can optionally be filtered by model year and vehicle type. An unknown make returns a not found response, while a valid make with no models for the selected year returns an empty models array.

### Use cases

- Populating dynamic model dropdown menus after a user selects a vehicle make.
- Resolving an internal NHTSA model ID to its canonical model name.
- Auditing the full lineup of vehicle models offered by a manufacturer for a specific model year.
- Filtering a manufacturer's model lineup to a specific vehicle category such as trucks or motorcycles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vpic-nhtsa-dot/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "HONDA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | Yes | Make name exactly as vPIC spells it (`honda`, case-insensitive) or numeric make ID (`474`). |
| `model_year` | number | No | Model year. |
| `vehicle_type` | string | No | Vehicle type name as vPIC accepts it: `car`, `truck`, `motorcycle`, `mpv`, `bus`, `trailer`, ... |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://vpic.nhtsa.dot.gov/api/vehicles/GetModelsForMake/HONDA?format=json",
  "count": 362,
  "make": "HONDA",
  "make_id": 474,
  "make_name": "Honda",
  "model_year": null,
  "models": [
    {
      "make_id": 474,
      "make_name": "Honda",
      "model_id": 1861,
      "model_name": "Accord",
      "vehicle_type": null,
      "vehicle_type_id": null
    }
  ],
  "observed_at_ms": 1798476174656,
  "vehicle_type": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of vehicle model records returned in the response. |
| `make_id` | The unique numeric identifier for the queried vehicle make. |
| `make_name` | The canonical name of the vehicle make. |
| `model_year` | The model year filter applied to the query, or null if no year filter was provided. |
| `models[].model_id` | The unique numeric identifier for the vehicle model. |
| `models[].model_name` | The commercial name of the vehicle model. |
| `models[].vehicle_type` | The vehicle type classification (such as car or truck), or null if unassigned. |
| `observed_at_ms` | The timestamp indicating when the data was retrieved, formatted as milliseconds since the Unix epoch. |

### Notes

- The `make` parameter accepts either a case-insensitive name (e.g., `HONDA`) or a numeric make ID, which can be looked up via [vpic-nhtsa-dot/list-makes](list-makes.md).
- Model year filtering is intended for vehicles from model year 1981 to the present.
- Optional `vehicle_type` filters accept standard categories including `car`, `truck`, `motorcycle`, `mpv`, `bus`, and `trailer`.
- Data comes from NHTSA vPIC vehicle decoder and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vpic-nhtsa-dot/list-models.json`](../../../catalog/models/vpic-nhtsa-dot/list-models.json) · Store page: https://www.sandbase.ai/model/vpic-nhtsa-dot/list-models
