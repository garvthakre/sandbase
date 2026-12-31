# USGS National Map Downloadable Products API: pricing, parameters and code examples

`nationalmap/search-products` · data API · USGS National Map · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usgs-national-map.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nationalmap%2Fsearch-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding downloadable GeoTIFF, GeoPDF, or LAZ geospatial tiles for a specific dataset, bounding box, or search query.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nationalmap%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nationalmap%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nationalmap/search-products"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nationalmap/search-products', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nationalmap/search-products", {});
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
	result, err := c.Run(ctx, "nationalmap/search-products", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nationalmap/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bbox` | string |  | Bounding box as 'west,south,east,north' in WGS84 decimal degrees (e.g. '-105.3,40.0,-105.2,40.1').  |
| `limit` | number |  | Maximum products to return (1-100, default 20).  |
| `query` | string |  | Optional free-text search query.  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `datasets` | string |  | Comma-separated TNM dataset names (e.g. 'National Elevation Dataset (NED) 1/3 arc-second', 'US Topo').  |
| `continuation` | string |  | Opaque offset continuation token returned by a previous call.  |
| `prod_formats` | string |  | Optional comma-separated product format filter (e.g. 'GeoTIFF', 'GeoPDF').  |

## Details

This API searches downloadable USGS National Map products including 3DEP elevation models, US Topo maps, hydrography, and geographic boundary files. It returns matching records with metadata, bounding coordinates, direct download URLs, and file sizes. Searches can be filtered by spatial bounding box, dataset name, file format, or free-text query.

### Use cases

- Locate downloadable GeoTIFF elevation tiles covering a specific regional bounding box.
- Retrieve US Topo GeoPDF maps for outdoor recreation or backcountry planning.
- Download hydrography datasets in FileGDB or GeoPackage format for GIS analysis.
- Find raw point cloud or elevation DEM archives across state-level extents.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nationalmap/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bbox` | string | No | Bounding box as 'west,south,east,north' in WGS84 decimal degrees (e.g. '-105.3,40.0,-105.2,40.1'). |
| `continuation` | string | No | Opaque offset continuation token returned by a previous call. |
| `datasets` | string | No | Comma-separated TNM dataset names (e.g. 'National Elevation Dataset (NED) 1/3 arc-second', 'US Topo'). |
| `limit` | number | No | Maximum products to return (1-100, default 20). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `prod_formats` | string | No | Optional comma-separated product format filter (e.g. 'GeoTIFF', 'GeoPDF'). |
| `query` | string | No | Optional free-text search query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "16",
  "has_more": true,
  "items": [
    {
      "bounding_box": {
        "max_x": -129.5,
        "max_y": 71.43979,
        "min_x": -179.99,
        "min_y": 51.17509
      },
      "download_url": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Hydrography/3DHP/Annual/GDB/3dhp_all_GDB_FY26_Alaska_20260112/3dhp_all_Alaska_20260112_GDB.zip",
      "extent": "Alaska",
      "format": "FileGDB",
      "last_updated": "2026-01-23T20:41:06.655-07:00",
      "meta_url": "https://www.sciencebase.gov/catalog/item/69743a66d4be0260181a1220",
      "preview_graphic_url": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Hydrography/3DHP/Annual/GDB/3dhp_all_GDB_FY26_Alaska_20260112/3dhp_all_Alaska_20260112_GDB.jpg",
      "publication_date": "2026-01-23",
      "size_in_bytes": 1877139784,
      "source_id": "69743a66d4be0260181a1220",
      "title": "3D Hydrography Program (3DHP) (Alaska) (published 20260123) FileGDB"
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://tnmaccess.nationalmap.gov/api/v1/products?max=20&offset=0",
  "total": 19693938
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].title` | The full display name of the product, including dataset, region, and format details. |
| `items[].download_url` | Direct HTTPS URL to download the zipped data archive. |
| `items[].format` | File format of the distributed product, such as FileGDB, GeoPackage, or GeoTIFF. |
| `items[].size_in_bytes` | Total uncompressed or archive file size measured in bytes. |
| `items[].extent` | Descriptive geographical scope of the tile, such as 'Alaska' or 'Contiguous US'. |
| `items[].bounding_box` | Object containing the spatial bounds defined by min_x, max_x, min_y, and max_y in WGS84 decimal degrees. |
| `items[].last_updated` | ISO 8601 timestamp with timezone offset indicating when the product was last modified. |
| `continuation` | Opaque token to pass into subsequent calls to fetch the next page of results. |
| `total` | Total number of products matching the query parameters across all pages. |

### Notes

- Spatial bounding boxes must be formatted as 'west,south,east,north' in WGS84 decimal degrees.
- Pagination is controlled using `limit` (between 1 and 100, default 20) along with either `offset` or the `continuation` token.
- To find valid values for the `datasets` filter parameter, query the [nationalmap/list-datasets](list-datasets.md) endpoint.
- Data comes from USGS National Map and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nationalmap/search-products.json`](../../../catalog/models/nationalmap/search-products.json) · Store page: https://www.sandbase.ai/model/nationalmap/search-products
