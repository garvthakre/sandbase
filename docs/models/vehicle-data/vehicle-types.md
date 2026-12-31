# Vehicle Data Types by Make API: pricing, parameters and code examples

`vehicle-data/vehicle-types` · data API · Vehicle Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vehicle-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vehicle-data%2Fvehicle-types#inspect)

**Price:** $0.0045 per run in this example (actual price may vary) · **Modes:** sync

List all registered vehicle classifications associated with a specified make name. Provide a manufacturer make to view categories such as passenger cars, trucks, and motorcycles.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.0045 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.0045)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vehicle-data%2Fvehicle-types#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vehicle-data%2Fvehicle-types#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vehicle-data/vehicle-types", "make": "honda"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vehicle-data/vehicle-types', {'make': 'honda'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vehicle-data/vehicle-types", {
  "make": "honda"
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
	result, err := c.Run(ctx, "vehicle-data/vehicle-types", sandbase.Params{
		"make": "honda",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vehicle-data/vehicle-types` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string | yes | Make name such as toyota, FORD or Harley-Davidson, in upper or lower case. Names come from makes.  |
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |

## Details

This endpoint returns all registered vehicle classifications linked to a specified vehicle make in the United States. It requires a make name in any case format, with an optional limit parameter to cap the number of records returned. A make name shared across multiple manufacturers returns rows for each corresponding entity.

### Use cases

- Populate category filter dropdowns based on a selected vehicle brand.
- Verify whether an automotive manufacturer produces commercial trucks, passenger cars, or motorcycles.
- Validate vehicle registration categories against standardized classification identifiers.
- Map manufacturer make IDs to their authorized body types for cataloging.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vehicle-data/vehicle-types" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "honda"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | Yes | Make name such as toyota, FORD or Harley-Davidson, in upper or lower case. Names come from makes. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "vehicle_types",
  "count": 5,
  "platform": "vehicle_data",
  "results": [
    {
      "attribution": "Public vehicle information from U.S. DOT NHTSA vPIC API (https://vpic.nhtsa.dot.gov/api/). Covers vehicles registered/sold in the U.S.",
      "collected_at": "2026-12-27T14:58:54+00:00",
      "license": "US-Public-Domain",
      "make_id": "474",
      "make_name": "HONDA",
      "platform": "vehicle_data",
      "rank": 1,
      "source": "nhtsa_vpic",
      "vehicle_type_id": "1",
      "vehicle_type_name": "Motorcycle"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of vehicle type records returned in the response. |
| `results[].make_id` | Standard numerical identifier for the vehicle make. |
| `results[].make_name` | Name of the vehicle manufacturer make in uppercase text. |
| `results[].vehicle_type_id` | Standard numerical identifier for the vehicle category. |
| `results[].vehicle_type_name` | Descriptive name of the vehicle classification, such as Passenger Car or Truck. |
| `results[].rank` | Position index of the record within the returned collection. |
| `results[].collected_at` | Timestamp indicating when the classification record was retrieved. |

### Notes

- The make parameter accepts case-insensitive strings such as 'toyota', 'FORD', or 'Harley-Davidson'.
- The limit parameter must be an integer of 1 or greater to restrict the number of returned records.
- Omission of the limit parameter returns every registered vehicle type for the requested make.

### Pricing

$0.0045 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vehicle-data/vehicle-types.json`](../../../catalog/models/vehicle-data/vehicle-types.json) · Store page: https://www.sandbase.ai/model/vehicle-data/vehicle-types
