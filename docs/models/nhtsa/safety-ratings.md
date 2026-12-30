# NHTSA Safety Ratings API: pricing, parameters and code examples

`nhtsa/safety-ratings` · data API · NHTSA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhtsa%2Fsafety-ratings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Crash-test ratings for a year/make/model, or for the ncap_id returned by search_vehicles or decode_vin.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fsafety-ratings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fsafety-ratings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhtsa/safety-ratings", "ncap_vehicle_id": 14720}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhtsa/safety-ratings', {'ncap_vehicle_id': 14720})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhtsa/safety-ratings", {
  "ncap_vehicle_id": 14720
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
	result, err := c.Run(ctx, "nhtsa/safety-ratings", sandbase.Params{
		"ncap_vehicle_id": 14720,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhtsa/safety-ratings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string |  | Make as NHTSA lists it (case-insensitive), e.g. 'toyota'.  |
| `model_year` | number |  | Model year.  |
| `model_param` | string |  | Model as NHTSA's NCAP ratings list it for that year and make (case-insensitive; spaces and punctuation may differ), e.g. 'camry'. A name NCAP does not rate, or one that matches several rated names, is rejected with the…  |
| `ncap_vehicle_id` | number |  | NCAP VehicleId (ncap_id in vehicle records).  |

## Details

This API retrieves NHTSA New Car Assessment Program (NCAP) 5-star crash-test safety ratings, test media links, and driver-assistance feature availability. You can query ratings by specifying a single NCAP vehicle ID or by providing a model year, make, and model name. When querying by vehicle attributes, it returns ratings for up to 10 rated variants of that vehicle.

### Use cases

- Displaying official 5-star crash test ratings and safety badges on vehicle listing pages.
- Retrieving crash-test photo and video URLs for automotive research tools.
- Checking the availability and standard status of driver-assistance features like lane departure warning.
- Looking up safety scores using the NCAP ID obtained from VIN decoding tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhtsa/safety-ratings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ncap_vehicle_id": 14720}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | No | Make as NHTSA lists it (case-insensitive), e.g. 'toyota'. |
| `model_param` | string | No | Model as NHTSA's NCAP ratings list it for that year and make (case-insensitive; spaces and punctuation may differ), e.g. 'camry'. A name NCAP does not rate, or one that matches several rated names, is rejected with the rated names. |
| `model_year` | number | No | Model year. |
| `ncap_vehicle_id` | number | No | NCAP VehicleId (ncap_id in vehicle records). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "make": "TOYOTA",
  "model": "CAMRY",
  "model_year": 2020,
  "observed_at_ms": 1798442509560,
  "vehicles": [
    {
      "counts": {
        "complaints": 281,
        "investigations": 0,
        "recalls": 3
      },
      "description": "2020 Toyota CAMRY 4 DR FWD",
      "dynamic_tip_result": "No Tip",
      "electronic_stability_control": "Standard",
      "forward_collision_warning": "Standard",
      "front_crash_driver_side_rating": "5",
      "front_crash_passenger_side_rating": "5",
      "front_crash_picture_url": "https://static.nhtsa.gov/crashTest/images/2020/v10146P080.jpg",
      "front_crash_video_url": "https://static.nhtsa.gov/crashTest/videos/2020/v10146C017.wmv",
      "lane_departure_warning": "Standard",
      "make": "TOYOTA",
      "model": "CAMRY",
      "model_year": 2020,
      "ncap_vehicle_id": 14720,
      "overall_front_crash_rating": "5",
      "overall_rating": "5",
      "overall_side_crash_rating": "5",
      "rollover_possibility": 0.099,
      "rollover_rating": "5",
      "side_crash_driver_side_rating": "5",
      "side_crash_passenger_side_rating": "5",
      "side_crash_picture_url": "https://static.nhtsa.gov/crashTest/images/2020/v10144P104.jpg",
      "side_crash_video_url": "https://static.nhtsa.gov/crashTest/videos/2020/v10144C013.wmv",
      "side_pole_crash_rating": "5",
      "side_pole_picture_url": "https://static.nhtsa.gov/crashTest/images/2020/v10145P072.jpg",
      "side_pole_video_url": "https://static.nhtsa.gov/crashTest/videos/2020/v10145C013.wmv",
      "source_url": "https://api.nhtsa.gov/SafetyRatings/VehicleId/14720"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of vehicle records returned in the response array. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the record was observed. |
| `vehicles[].ncap_vehicle_id` | The unique NHTSA NCAP vehicle identifier. |
| `vehicles[].description` | A text description of the specific vehicle variant evaluated, including year, make, model, door count, and drivetrain. |
| `vehicles[].overall_rating` | The composite 5-star safety rating assigned to the vehicle as a string. |
| `vehicles[].rollover_possibility` | The estimated risk of rollover represented as a decimal fraction between 0 and 1. |
| `vehicles[].front_crash_picture_url` | The direct URL to an image captured during the frontal crash test. |
| `vehicles[].front_crash_video_url` | The direct URL to video footage of the frontal crash test. |
| `vehicles[].counts.recalls` | The total number of safety recalls recorded for the vehicle variant. |
| `vehicles[].lane_departure_warning` | The availability status of the lane departure warning system, such as 'Standard'. |

### Notes

- Queries require either `ncap_vehicle_id` or the combination of `model_year`, `make`, and `model_param`.
- If `model_param` does not match an evaluated NCAP model or matches multiple rated variants ambiguously, the request will fail with the list of valid rated names.
- You can retrieve the `ncap_vehicle_id` from the [nhtsa/decode-vin](decode-vin.md) or [nhtsa/search-vehicles](search-vehicles.md) APIs.
- Data comes from NHTSA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhtsa/safety-ratings.json`](../../../catalog/models/nhtsa/safety-ratings.json) · Store page: https://www.sandbase.ai/model/nhtsa/safety-ratings
