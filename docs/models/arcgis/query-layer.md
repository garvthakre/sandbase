# ArcGIS public GIS layers Query Layer API: pricing, parameters and code examples

`arcgis/query-layer` · data API · ArcGIS public GIS layers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/arcgis-public-gis-layers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=arcgis%2Fquery-layer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search public ArcGIS layers using layer URLs, SQL where clauses, or coordinates to return tabular attribute records and WGS84 GeoJSON geometry.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=arcgis%2Fquery-layer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=arcgis%2Fquery-layer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "arcgis/query-layer", "url": "https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('arcgis/query-layer', {'url': 'https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("arcgis/query-layer", {
  "url": "https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0"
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
	result, err := c.Run(ctx, "arcgis/query-layer", sandbase.Params{
		"url": "https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/arcgis/query-layer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | ArcGIS REST service or layer URL: https://<host>/<adaptor>/rest/services/<folder>/<service>/FeatureServer[/<layer>] or …/MapServer[/<layer>], on ArcGIS Online (services*.arcgis.com/<orgId>/arcgis/rest/services/…) or an…  |
| `bbox` | array |  | [west, south, east, north] in WGS84 degrees.  |
| `layer` | number |  | Layer id within the service, when the URL names the service only.  |
| `limit` | number |  | Rows per page; the layer's maxRecordCount may cap it lower.  |
| `point` | object |  | WGS84 point: features at (or within distance_m of) this location.  |
| `where` | string |  | ArcGIS SQL-92 where clause, e.g. `PIN = '123-456-789'`, `ZONE_CODE LIKE 'R-%'`, `FLD_ZONE IN ('AE','VE')`.  |
| `offset` | number |  | Rows to skip (next_offset from the previous page).  |
| `order_by` | array |  | `FIELD` or `FIELD DESC`. Default: object id ascending, for stable paging.  |
| `count_only` | boolean |  | Return only total_count, no rows.  |
| `distance_m` | number |  | Search radius around point, in metres (default 0: features containing the point).  |
| `out_fields` | array |  | Fields to return (case-insensitive, checked against the layer). Default: all fields.  |
| `spatial_rel` | string |  | Relation between the features and point/bbox.  |
| `return_geometry` | boolean |  | Include GeoJSON geometry per row (WGS84).  |

## Details

Queries public ArcGIS FeatureServer and MapServer layers or tables using SQL where clauses, spatial coordinates, or bounding boxes. It returns tabular attribute records, optional GeoJSON geometry in WGS84, pagination offsets, and layer attribution details. The endpoint requires a target layer URL and accepts optional spatial, field selection, and pagination parameters.

### Use cases

- Identify the FEMA flood hazard zone designation for a specific property using GPS coordinates.
- Look up municipal parcel records and ownership attributes using an assessor parcel number (APN).
- Find all active zoning permits within a 500-metre radius of a project site.
- Page through complete administrative boundary datasets within a defined bounding box.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/arcgis/query-layer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bbox` | array<number> | No | [west, south, east, north] in WGS84 degrees. |
| `count_only` | boolean | No | Return only total_count, no rows. |
| `distance_m` | number | No | Search radius around point, in metres (default 0: features containing the point). |
| `layer` | number | No | Layer id within the service, when the URL names the service only. |
| `limit` | number | No | Rows per page; the layer's maxRecordCount may cap it lower. |
| `offset` | number | No | Rows to skip (next_offset from the previous page). |
| `order_by` | array<string> | No | `FIELD` or `FIELD DESC`. Default: object id ascending, for stable paging. |
| `out_fields` | array<string> | No | Fields to return (case-insensitive, checked against the layer). Default: all fields. |
| `point` | object | No | WGS84 point: features at (or within distance_m of) this location. |
| `return_geometry` | boolean | No | Include GeoJSON geometry per row (WGS84). |
| `spatial_rel` | string | No | Relation between the features and point/bbox. |
| `url` | string | Yes | ArcGIS REST service or layer URL: https://<host>/<adaptor>/rest/services/<folder>/<service>/FeatureServer[/<layer>] or …/MapServer[/<layer>], on ArcGIS Online (services*.arcgis.com/<orgId>/arcgis/rest/services/…) or an agency's ArcGIS Server (gis.<agency>.gov/arcgis/rest/services/…), or ArcGIS Online's stored-credential proxy (utility.arcgis.com/usrsvcs/servers/<itemId>/rest/services/…) as search_datasets returns it. Query strings are ignored; URLs carrying a token or key are refused. |
| `where` | string | No | ArcGIS SQL-92 where clause, e.g. `PIN = '123-456-789'`, `ZONE_CODE LIKE 'R-%'`, `FLD_ZONE IN ('AE','VE')`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": {
    "access_information": "Source: FEMA, Esri",
    "copyright_text": null,
    "item_id": "ccd29fb4bd5e4b44a2d61638829a5d7e",
    "item_url": "https://www.arcgis.com/home/item.html?id=ccd29fb4bd5e4b44a2d61638829a5d7e",
    "license_info": "This work is licensed under the Esri Master License Agreement. View Summary | View Terms of Use"
  },
  "count": 25,
  "count_only": false,
  "exceeded_transfer_limit": true,
  "layer": {
    "geometry_type": "Polygon",
    "name": "USA_Flood_Hazard_Areas",
    "object_id_field": "OBJECTID",
    "url": "https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0"
  },
  "limit": 25,
  "next_offset": 25,
  "observed_at_ms": 1798475758910,
  "offset": 0,
  "return_geometry": false,
  "rows": [
    {
      "attributes": {
        "AR_REVERT": "",
        "AR_SUBTRV": "",
        "BFE_REVERT": -9999,
        "DEPTH": null,
        "DEP_REVERT": -9999,
        "DFIRM_ID": "19079C",
        "DUAL_ZONE": "",
        "FLD_AR_ID": "19079C_9698",
        "FLD_ZONE": "X",
        "GFID": "5bd5fdda-8f99-4553-8e8d-7c7b50d8a6b2",
        "GlobalID": "5f98f0fd-f43e-4978-89b1-bb5f4eccc0f7",
        "LEN_UNIT": "",
        "OBJECTID": 1,
        "SFHA_TF": "F",
        "SOURCE_CIT": "19079C_STUDY2",
        "STATIC_BFE": null,
        "STUDY_TYP": "SFHAs With Low Flood Risk",
        "VELOCITY": null,
        "VEL_UNIT": "",
        "VERSION_ID": "2.4.3.0",
        "V_DATUM": "",
        "ZONE_SUBTY": "0.2 Percent Annual Chance Flood Hazard",
        "esri_symbology": "0.2% Annual Chance Flood Hazard"
      }
    }
  ],
  "total_count": 4978131,
  "where": "1=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution.license_info` | Terms and licensing conditions governing the layer data. |
| `count` | Number of records returned in the current response page. |
| `exceeded_transfer_limit` | Boolean indicating whether the query matched more records than could be returned in this single response. |
| `layer.geometry_type` | Geometry type for the queried layer, such as Polygon, Point, or Polyline. |
| `next_offset` | Offset integer to pass in the subsequent request to fetch the next page of results. |
| `rows[].attributes` | Key-value map containing the feature's attribute field names and their values. |
| `total_count` | Total number of records in the layer that match the query criteria. |
| `where` | ArcGIS SQL-92 expression evaluated by the remote service to filter the records. |

### Notes

- Field names are case-insensitive and can be discovered beforehand using [arcgis/describe-layer](describe-layer.md).
- Pagination is controlled using `limit` and `offset`, where `limit` can be set up to 200 but may be capped lower by the layer's internal `maxRecordCount`.
- Coordinates in `point` and `bbox` parameters must use the WGS84 spatial reference system, with distance specified in metres via `distance_m`.
- Set `count_only` to true to return only the `total_count` and skip attribute data processing.
- Data comes from ArcGIS public GIS layers and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/arcgis/query-layer.json`](../../../catalog/models/arcgis/query-layer.json) · Store page: https://www.sandbase.ai/model/arcgis/query-layer
