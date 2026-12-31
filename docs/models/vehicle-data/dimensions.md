# Vehicle Data Dimensions API: pricing, parameters and code examples

`vehicle-data/dimensions` · data API · Vehicle Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vehicle-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vehicle-data%2Fdimensions#inspect)

**Price:** $0.045 per run in this example (actual price may vary) · **Modes:** sync

Look up physical body dimensions and curb weights for vehicles by make and model year. Returns measurements such as length, width, height, and wheelbase across matching vehicle versions.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.045 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.045)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vehicle-data%2Fdimensions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vehicle-data%2Fdimensions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vehicle-data/dimensions", "make": "Honda", "model_year": 2023}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vehicle-data/dimensions', {'make': 'Honda', 'model_year': 2023})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vehicle-data/dimensions", {
  "make": "Honda",
  "model_year": 2023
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
	result, err := c.Run(ctx, "vehicle-data/dimensions", sandbase.Params{
		"make": "Honda",
		"model_year": 2023,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vehicle-data/dimensions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string | yes | Make name such as toyota, FORD or Harley-Davidson, in upper or lower case. Names come from makes.  |
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `model` | string |  | Model name such as F-150 or CAMRY; part of the name works.  |
| `model_year` | integer | yes | Four-digit model year such as 2019, up to 2035. The earliest is 1960 for recalls, complaints and investigations, 1971 for dimensions, 1980 for decoding and models, and 2010 for safety_ratings.  |

## Details

This endpoint provides official vehicle physical measurements including length, width, height, wheelbase, and curb weight. Users specify a manufacturer make and a model year, with optional filters for specific model names. The response includes structured measurement values in metric units along with raw specification codes.

### Use cases

- Verify garage and parking space clearances for specific vehicle models.
- Calculate cargo capacity and transport carrier fitting limits based on external vehicle dimensions.
- Estimate shipping and freight costs using standardized vehicle curb weights.
- Compare physical sizes across different vehicle trims and configuration versions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vehicle-data/dimensions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "Honda", "model_year": 2023}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | Yes | Make name such as toyota, FORD or Harley-Davidson, in upper or lower case. Names come from makes. |
| `model_year` | integer | Yes | Four-digit model year such as 2019, up to 2035. The earliest is 1960 for recalls, complaints and investigations, 1971 for dimensions, 1980 for decoding and models, and 2010 for safety_ratings. |
| `model` | string | No | Model name such as F-150 or CAMRY; part of the name works. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "dimensions",
  "count": 16,
  "platform": "vehicle_data",
  "results": [
    {
      "attribution": "Public vehicle information from U.S. DOT NHTSA vPIC API (https://vpic.nhtsa.dot.gov/api/). Covers vehicles registered/sold in the U.S.",
      "collected_at": "2026-12-27T14:59:02+00:00",
      "curb_weight_kg": 1391,
      "license": "US-Public-Domain",
      "make": "HONDA",
      "model": "CIVIC 1.5L 4DR SEDAN",
      "model_year_code": "22",
      "overall_height_cm": 142,
      "overall_length_cm": 467,
      "overall_width_cm": 180,
      "platform": "vehicle_data",
      "rank": 1,
      "source": "nhtsa_vpic",
      "specs": {
        "A": "126",
        "B": "112",
        "C": "35",
        "CW": "1391",
        "D": "77",
        "E": "111",
        "F": "93",
        "G": "100",
        "MYR": "22",
        "Make": "HONDA",
        "Model": "CIVIC 1.5L 4DR SEDAN",
        "OH": "142",
        "OL": "467",
        "OW": "180",
        "TWF": "155",
        "TWR": "158",
        "WB": "274",
        "WD": "60/40"
      },
      "wheelbase_cm": 274
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of vehicle measurement records returned in the response. |
| `results[].make` | The brand or manufacturer name of the vehicle. |
| `results[].model` | The specific vehicle model name and trim description. |
| `results[].overall_length_cm` | The total bumper-to-bumper vehicle length measured in centimeters. |
| `results[].overall_width_cm` | The total vehicle width measured in centimeters. |
| `results[].overall_height_cm` | The total exterior vehicle height measured in centimeters. |
| `results[].wheelbase_cm` | The distance between the centers of the front and rear wheels in centimeters. |
| `results[].curb_weight_kg` | The total weight of the vehicle with standard equipment and necessary fluids in kilograms. |
| `results[].specs` | A key-value map containing standardized dimension codes and raw vehicle metrics. |

### Notes

- The model_year field accepts four-digit years starting from 1971 up to 2035.
- The model parameter supports partial text matching to filter within a make.
- The limit parameter controls the maximum count of returned records without altering the underlying dataset.

### Pricing

$0.045 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vehicle-data/dimensions.json`](../../../catalog/models/vehicle-data/dimensions.json) · Store page: https://www.sandbase.ai/model/vehicle-data/dimensions
