# USGS National Map Point Elevation API: pricing, parameters and code examples

`nationalmap/get-elevation` · data API · USGS National Map · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usgs-national-map.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nationalmap%2Fget-elevation#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up the exact ground elevation in meters or feet for any U.S.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nationalmap%2Fget-elevation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nationalmap%2Fget-elevation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nationalmap/get-elevation", "latitude": 45.533062, "longitude": -107.392493}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nationalmap/get-elevation', {'latitude': 45.533062, 'longitude': -107.392493})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nationalmap/get-elevation", {
  "latitude": 45.533062,
  "longitude": -107.392493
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
	result, err := c.Run(ctx, "nationalmap/get-elevation", sandbase.Params{
		"latitude": 45.533062,
		"longitude": -107.392493,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nationalmap/get-elevation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `units` | string |  | Elevation units: 'Meters' (default) or 'Feet'.  |
| `latitude` | number | yes | WGS84 latitude in decimal degrees (e.g. 40.015).  |
| `longitude` | number | yes | WGS84 longitude in decimal degrees (e.g. -105.2705).  |

## Details

Returns ground terrain elevation data for a single geographic point from the USGS Elevation Point Query Service (EPQS). The API requires WGS84 decimal degree coordinates and accepts an optional parameter to specify output units in meters or feet. Coverage includes the United States and its territories, along with adjacent areas of Canada and Mexico.

### Use cases

- Looking up precise ground surface elevation for a set of GPS survey coordinates.
- Validating antenna mast or sensor installation heights above sea level.
- Enriching flight path and drone waypoint coordinates with ground clearance thresholds.
- Calculating vertical elevation changes along trail or pipeline route segments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nationalmap/get-elevation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latitude": 45.533062, "longitude": -107.392493, "units": "Feet"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `latitude` | number | Yes | WGS84 latitude in decimal degrees (e.g. 40.015). |
| `longitude` | number | Yes | WGS84 longitude in decimal degrees (e.g. -105.2705). |
| `units` | string | No | Elevation units: 'Meters' (default) or 'Feet'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "elevation": 3334.6452553602194,
  "latitude": 45.533062,
  "longitude": -107.392493,
  "raster_id": 141279,
  "resolution": 1,
  "spatial_reference_wkid": 4326,
  "units": "Feet"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `elevation` | Calculated ground terrain elevation value at the queried coordinates, expressed in the requested unit. |
| `latitude` | The query latitude coordinate in decimal degrees WGS84. |
| `longitude` | The query longitude coordinate in decimal degrees WGS84. |
| `raster_id` | Identifier of the underlying 3DEP elevation raster dataset used for the sample. |
| `resolution` | The nominal resolution of the source raster grid cell used for the query. |
| `spatial_reference_wkid` | Well-Known ID (WKID) of the spatial reference system for the coordinate, typically 4326 for WGS84. |
| `units` | The measurement unit of the returned elevation value, either 'Meters' or 'Feet'. |

### Notes

- Coordinates must be supplied as decimal numbers in WGS84 (EPSG:4326).
- Points outside USGS 3DEP coverage or in open water lacking elevation models return a not_found error.
- The units parameter defaults to 'Meters' if omitted.
- To discover or download the underlying raw elevation raster datasets directly, use [nationalmap/search-products](search-products.md).
- Data comes from USGS National Map and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nationalmap/get-elevation.json`](../../../catalog/models/nationalmap/get-elevation.json) · Store page: https://www.sandbase.ai/model/nationalmap/get-elevation
