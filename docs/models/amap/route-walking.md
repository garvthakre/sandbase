# AMap Route Walking API: pricing, parameters and code examples

`amap/route-walking` · data API · AMap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amap%2Froute-walking#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get pedestrian routes, walking distance, duration, and turn-by-turn navigation polylines in mainland China between origin and destination coordinates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amap%2Froute-walking#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amap%2Froute-walking#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amap/route-walking", "destination": "116.403963,39.915119", "origin": "116.397428,39.90923"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amap/route-walking', {'destination': '116.403963,39.915119', 'origin': '116.397428,39.90923'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amap/route-walking", {
  "destination": "116.403963,39.915119",
  "origin": "116.397428,39.90923"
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
	result, err := c.Run(ctx, "amap/route-walking", sandbase.Params{
		"destination": "116.403963,39.915119",
		"origin": "116.397428,39.90923",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amap/route-walking` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `origin` | string | yes | GCJ-02 coordinate as `longitude,latitude` (the datum AMap uses; not WGS-84), e.g. `116.397428,39.90923`. Pattern: ^-?[0-9]{1,3}(\.[0-9]+)?,-?[0-9]{1,2}(\.[0-9]+)?$.  |
| `destination` | string | yes | GCJ-02 coordinate as `longitude,latitude` (the datum AMap uses; not WGS-84), e.g. `116.397428,39.90923`. Pattern: ^-?[0-9]{1,3}(\.[0-9]+)?,-?[0-9]{1,2}(\.[0-9]+)?$.  |

## Details

The AMap Route Walking API calculates pedestrian directions between two coordinates in mainland China. It requires origin and destination coordinates in the GCJ-02 datum formatted as longitude,latitude strings. The response provides total walking distance, estimated duration, and turn-by-turn navigation steps with line geometries.

### Use cases

- Guide pedestrians from a subway station exit to a specific venue or restaurant.
- Show estimated walking times and step-by-step instructions for tourists between nearby attractions.
- Calculate the walking leg from a parked vehicle to the final destination.
- Render route paths on a map interface using the coordinate polylines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amap/route-walking" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"destination": "116.403963,39.915119", "origin": "116.397428,39.90923"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `destination` | string | Yes | GCJ-02 coordinate as `longitude,latitude` (the datum AMap uses; not WGS-84), e.g. `116.397428,39.90923`. Pattern: ^-?[0-9]{1,3}(\.[0-9]+)?,-?[0-9]{1,2}(\.[0-9]+)?$. |
| `origin` | string | Yes | GCJ-02 coordinate as `longitude,latitude` (the datum AMap uses; not WGS-84), e.g. `116.397428,39.90923`. Pattern: ^-?[0-9]{1,3}(\.[0-9]+)?,-?[0-9]{1,2}(\.[0-9]+)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "destination": "116.403963,39.915119",
  "mode": "walking",
  "observed_at_ms": 1798333242355,
  "origin": "116.397428,39.90923",
  "routes": [
    {
      "distance_m": 1199,
      "duration_s": 959,
      "steps": [
        {
          "action": "右转",
          "assistant_action": null,
          "distance_m": 391,
          "duration_s": 313,
          "instruction": "向北步行391米右转",
          "orientation": "北",
          "polyline": "116.397435,39.909227;116.397387,39.910373;116.397387,39.910373;116.397348,39.911211;116.397348,39.911211;116.397283,39.912604;116.397283,39.912604;116.397279...",
          "road_name": null
        }
      ]
    }
  ],
  "source_url": "https://amap-pc-ssr.amap.com/ssr/api/getWalkRoutePlan?fromX=116.397428&fromY=39.90923&toX=116.403963&toY=39.915119"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of route alternatives returned. |
| `mode` | The travel mode evaluated for the plan, here fixed as walking. |
| `routes[].distance_m` | The total walking distance of the planned route in meters. |
| `routes[].duration_s` | The estimated total travel time on foot in seconds. |
| `routes[].steps[].instruction` | Human-readable walking guidance and directional instructions for this step. |
| `routes[].steps[].action` | The primary turn action required at the start of the step, such as left turn or right turn. |
| `routes[].steps[].distance_m` | The length of the individual walking step in meters. |
| `routes[].steps[].road_name` | The name of the road or pedestrian path, or null if unnamed. |
| `routes[].steps[].polyline` | A semicolon-separated list of GCJ-02 longitude,latitude coordinate pairs describing the step path. |

### Notes

- Coordinates for `origin` and `destination` must use the GCJ-02 coordinate system formatted as `longitude,latitude`; WGS-84 coordinates will result in spatial offsets.
- Polylines provide shape points separated by semicolons, with each point ordered as longitude followed by latitude.
- Coordinates can be discovered using [amap/suggest-places](suggest-places.md) before requesting walking directions.
- For other travel modes between the same locations, refer to [amap/route-driving](route-driving.md) or [amap/route-cycling](route-cycling.md).
- Data comes from AMap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amap/route-walking.json`](../../../catalog/models/amap/route-walking.json) · Store page: https://www.sandbase.ai/model/amap/route-walking
