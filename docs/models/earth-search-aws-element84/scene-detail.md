# Element 84 Earth Search Scene Detail API: pricing, parameters and code examples

`earth-search-aws-element84/scene-detail` · data API · Element 84 Earth Search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/element-84-earth-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=earth-search-aws-element84%2Fscene-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you need asset URLs or raster metadata for a scene id returned by search_scenes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=earth-search-aws-element84%2Fscene-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=earth-search-aws-element84%2Fscene-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "earth-search-aws-element84/scene-detail", "scene_id": "S2A_T13TDE_20260904T175741_L2A"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('earth-search-aws-element84/scene-detail', {'scene_id': 'S2A_T13TDE_20260904T175741_L2A'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("earth-search-aws-element84/scene-detail", {
  "scene_id": "S2A_T13TDE_20260904T175741_L2A"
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
	result, err := c.Run(ctx, "earth-search-aws-element84/scene-detail", sandbase.Params{
		"scene_id": "S2A_T13TDE_20260904T175741_L2A",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/earth-search-aws-element84/scene-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `scene_id` | string | yes | Earth Search item id, e.g. S2B_T16SDE_20260903T163711_L2A (sentinel-2-c1-l2a) or S2A_16SDE_20220909_0_L2A (sentinel-2-l2a). Pattern: ^[A-Za-z0-9_-]+$.  |
| `collection` | string |  | Collection of the scene id; inferred from the id form when omitted.  |

## Details

This API retrieves complete metadata and asset URLs for a specific Sentinel-2 scene using its Earth Search identifier. It returns raster properties such as bounding boxes, projection coordinates, and cloud cover metrics, alongside direct links to individual Cloud-Optimized GeoTIFFs (COGs) stored on Amazon S3. The request requires a scene ID and accepts an optional collection name.

### Use cases

- Download specific spectral band COG files for local image processing.
- Retrieve raster dimensions, scales, and affine transforms for georeferencing and spatial alignment.
- Check scene-level classification percentages, such as cloud, water, vegetation, and snow coverage.
- Extract the precise GeoJSON polygon footprint and EPSG code to overlay the scene boundaries on a map.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/earth-search-aws-element84/scene-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scene_id": "S2A_T13TDE_20260904T175741_L2A"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `collection` | string | No | Collection of the scene id; inferred from the id form when omitted. |
| `scene_id` | string | Yes | Earth Search item id, e.g. S2B_T16SDE_20260903T163711_L2A (sentinel-2-c1-l2a) or S2A_16SDE_20220909_0_L2A (sentinel-2-l2a). Pattern: ^[A-Za-z0-9_-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "assets": [
    {
      "data_type": "uint16",
      "file_size_bytes": 2664899,
      "gsd_m": 20,
      "href": "https://e84-earth-search-sentinel-data.s3.us-west-2.amazonaws.com/sentinel-2-c1-l2a/13/T/DE/2026/9/S2A_T13TDE_20260904T175741_L2A/AOT.tif",
      "key": "aot",
      "nodata": 0,
      "offset": 0,
      "roles": [
        "data"
      ],
      "scale": 0.001,
      "shape": [
        5490
      ],
      "title": "Aerosol optical thickness (AOT)",
      "transform": [
        20
      ],
      "type": "image/tiff; application=geotiff; profile=cloud-optimized"
    }
  ],
  "bbox": [
    -106.183161
  ],
  "boa_offset_applied": null,
  "cloud_cover_pct": 5.492865,
  "cloud_high_probability_pct": 2.717032,
  "cloud_medium_probability_pct": 2.775834,
  "cloud_shadow_pct": 2.80727,
  "collection": "sentinel-2-c1-l2a",
  "constellation": "sentinel-2",
  "covers_geometry": null,
  "created": "2026-09-05T02:03:39.755Z",
  "date": "2026-09-04",
  "datetime": "2026-09-04T18:03:10.203000Z",
  "epsg": 32613,
  "footprint": {
    "coordinates": [
      [
        [
          -106.18316062292897
        ]
      ]
    ],
    "type": "Polygon"
  },
  "grid_code": "MGRS-13TDE",
  "id": "S2A_T13TDE_20260904T175741_L2A",
  "item_url": "https://earth-search.aws.element84.com/v1/collections/sentinel-2-c1-l2a/items/S2A_T13TDE_20260904T175741_L2A",
  "missing": [],
  "nodata_pixel_pct": 0,
  "not_vegetated_pct": 47.23624,
  "observed_at_ms": 1798475753323,
  "platform": "sentinel-2a",
  "processing_baseline": "05.12",
  "product_uri": "S2A_MSIL2A_20260904T175741_N0512_R141_T13TDE_20260905T002311.SAFE",
  "snow_ice_pct": 0.0022,
  "sources": [
    {
      "name": "Element 84 Earth Search",
      "observed_at": "2026-12-28T16:35:53Z",
      "url": "https://earth-search.aws.element84.com/v1/collections/sentinel-2-c1-l2a/items/S2A_T13TDE_20260904T175741_L2A"
    }
  ],
  "spatial_precision": "grid_cell",
  "sun_azimuth": 154.798512603574,
  "sun_elevation": 54.3753507610306,
  "thin_cirrus_pct": 0,
  "thumbnail_url": "https://earth-search.aws.element84.com/v1/collections/sentinel-2-c1-l2a/items/S2A_T13TDE_20260904T175741_L2A/thumbnail",
  "updated": "2026-09-05T02:03:39.755Z",
  "vegetation_pct": 41.107556,
  "water_pct": 1.056413
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique Earth Search scene identifier. |
| `collection` | The Sentinel-2 collection identifier that contains the scene. |
| `epsg` | The EPSG spatial reference system code for the scene projection. |
| `cloud_cover_pct` | The total percentage of the scene covered by clouds. |
| `footprint.coordinates` | The GeoJSON polygon coordinate array defining the spatial boundary of the scene in longitude and latitude. |
| `assets[].key` | The identifier for the specific band or product asset, such as blue, aot, or cloud. |
| `assets[].href` | The full S3 URL pointing to the Cloud-Optimized GeoTIFF file for the asset. |
| `assets[].gsd_m` | The ground sample distance of the raster asset in meters. |
| `assets[].transform` | The affine transformation coefficients for georeferencing the raster pixels. |
| `assets[].shape` | The pixel dimensions of the raster asset as an array of [height, width]. |

### Notes

- The scene_id must match the pattern ^[A-Za-z0-9_-]+$ (e.g., S2A_T13TDE_20260904T175741_L2A).
- If the collection parameter is omitted, the API infers it from the format of the provided scene_id.
- Individual assets may have null values for scale or offset if scaling adjustments are not applicable to that raster layer.
- Data comes from Element 84 Earth Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/earth-search-aws-element84/scene-detail.json`](../../../catalog/models/earth-search-aws-element84/scene-detail.json) · Store page: https://www.sandbase.ai/model/earth-search-aws-element84/scene-detail
