# Open Topo Data Elevation API Get Elevation API: pricing, parameters and code examples

`api-opentopodata/get-elevation` · data API · Open Topo Data Elevation API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/open-topo-data-elevation-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-opentopodata%2Fget-elevation#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get the elevation of a single point using ETOPO1, SRTM, ASTER, or another public DEM dataset.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-opentopodata%2Fget-elevation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-opentopodata%2Fget-elevation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-opentopodata/get-elevation", "lat": 10, "lon": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-opentopodata/get-elevation', {'lat': 10, 'lon': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-opentopodata/get-elevation", {
  "lat": 10,
  "lon": 10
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
	result, err := c.Run(ctx, "api-opentopodata/get-elevation", sandbase.Params{
		"lat": 10,
		"lon": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-opentopodata/get-elevation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lat` | number | yes | Latitude in decimal degrees.  |
| `lon` | number | yes | Longitude in decimal degrees.  |
| `dataset` | string |  | DEM dataset slug such as etopo1 (default), srtm90m, srtm30m, aster30m, mapzen, or ned10m.  |
| `interpolation` | string |  | Interpolation method (default bilinear).  |

## Details

The Open Topo Data Elevation API Get Elevation endpoint returns the terrain elevation in meters for a specific geographic point. It requires latitude and longitude coordinates in decimal degrees and allows selecting a digital elevation model (DEM) dataset and interpolation method.

### Use cases

- Looking up the ground elevation for a specific GPS coordinate.
- Calculating true altitude above ground level for aviation or drone operations.
- Validating terrain height at proposed radio tower or weather station installations.
- Enriching geographic point datasets with elevation data from global DEM models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-opentopodata/get-elevation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lat": 10, "lon": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | No | DEM dataset slug such as etopo1 (default), srtm90m, srtm30m, aster30m, mapzen, or ned10m. |
| `interpolation` | string | No | Interpolation method (default bilinear). |
| `lat` | number | Yes | Latitude in decimal degrees. |
| `lon` | number | Yes | Longitude in decimal degrees. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dataset": "etopo1",
  "elevation_meters": 515,
  "latitude": 10,
  "longitude": 10,
  "source_url": "https://api.opentopodata.org/v1/etopo1?locations=10%2C10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset` | The identifier slug of the digital elevation model used for the lookup, such as etopo1 or srtm30m. |
| `elevation_meters` | The terrain elevation above sea level at the specified coordinates, expressed in meters as an integer or float. |
| `latitude` | The queried latitude coordinate in decimal degrees. |
| `longitude` | The queried longitude coordinate in decimal degrees. |
| `source_url` | The full upstream source URL used to retrieve the raw elevation query. |

### Notes

- Coordinates must be provided as decimal degrees in the 'lat' and 'lon' parameters.
- If not specified, the 'dataset' defaults to 'etopo1' and 'interpolation' defaults to 'bilinear'.
- Supported datasets include global and regional DEMs such as etopo1, srtm90m, srtm30m, aster30m, mapzen, and ned10m.
- Data comes from Open Topo Data Elevation API and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-opentopodata/get-elevation.json`](../../../catalog/models/api-opentopodata/get-elevation.json) · Store page: https://www.sandbase.ai/model/api-opentopodata/get-elevation
