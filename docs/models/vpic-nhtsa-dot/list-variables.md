# NHTSA vPIC vehicle decoder List Variables API: pricing, parameters and code examples

`vpic-nhtsa-dot/list-variables` · data API · NHTSA vPIC vehicle decoder · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa-vpic-vehicle-decoder.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vpic-nhtsa-dot%2Flist-variables#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Interpret decode_vin attributes and error codes, or enumerate the allowed values of a lookup variable.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Flist-variables#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Flist-variables#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vpic-nhtsa-dot/list-variables"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vpic-nhtsa-dot/list-variables', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vpic-nhtsa-dot/list-variables", {});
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
	result, err := c.Run(ctx, "vpic-nhtsa-dot/list-variables", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vpic-nhtsa-dot/list-variables` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `variable` | string |  | Variable ID (`143`) or exact name (`Error Code`). Omit for the full dictionary.  |

## Details

This API returns the reference dictionary of vehicle variables that can be returned when decoding VINs, or the valid lookup values for a specific attribute. When called with an empty request, it provides all available variable definitions, data types, and categories; when supplied with a variable ID or name, it returns the permitted values for that field.

### Use cases

- Map variable identifiers and attribute codes returned by VIN decoders to human-readable names and descriptions.
- Retrieve all allowed lookup options for standardized fields such as battery type, drive type, or body class.
- Build vehicle specification form dropdowns validated against official NHTSA categories.
- Inspect the expected data type and functional grouping for individual automotive data attributes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vpic-nhtsa-dot/list-variables" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `variable` | string | No | Variable ID (`143`) or exact name (`Error Code`). Omit for the full dictionary. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://vpic.nhtsa.dot.gov/api/vehicles/GetVehicleVariableList?format=json",
  "count": 145,
  "observed_at_ms": 1798476177480,
  "values": null,
  "variable": null,
  "variables": [
    {
      "data_type": "string",
      "description": "This field stores any other battery information that does not belong to any of the other battery related fields.",
      "group_name": "Mechanical/Battery",
      "id": 1,
      "name": "Other Battery Info"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of variable records returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds when the response data was captured. |
| `values` | Array of allowed lookup values when a single variable is queried, or null when requesting the full dictionary. |
| `variable` | Information about the selected variable when filtered, or null for general dictionary requests. |
| `variables[].id` | Unique integer identifier for the vehicle variable. |
| `variables[].name` | Standard name of the variable. |
| `variables[].group_name` | Classification category for the variable, such as Mechanical/Battery or Exterior/Truck. |
| `variables[].data_type` | Expected data format for the variable, such as string or lookup. |
| `variables[].description` | Text explanation describing what vehicle specification or metric the variable represents. |

### Notes

- Leave the request body empty to return the full list of all available decode variables.
- Pass either an integer ID (such as `143`) or the exact name string (such as `Error Code`) in the `variable` parameter to retrieve allowed lookup values.
- Use this dictionary to interpret attribute fields and status codes produced by [vpic-nhtsa-dot/decode-vin](decode-vin.md).
- Data comes from NHTSA vPIC vehicle decoder and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vpic-nhtsa-dot/list-variables.json`](../../../catalog/models/vpic-nhtsa-dot/list-variables.json) · Store page: https://www.sandbase.ai/model/vpic-nhtsa-dot/list-variables
