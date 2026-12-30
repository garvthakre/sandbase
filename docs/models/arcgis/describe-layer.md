# ArcGIS public GIS layers Describe Layer API: pricing, parameters and code examples

`arcgis/describe-layer` · data API · ArcGIS public GIS layers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/arcgis-public-gis-layers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=arcgis%2Fdescribe-layer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before query_layer: find the right layer id in a service and the exact field names and codes for a where clause (zoning codes, flood zone values), or check a layer's licence and record limits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=arcgis%2Fdescribe-layer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=arcgis%2Fdescribe-layer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "arcgis/describe-layer", "url": "https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('arcgis/describe-layer', {'url': 'https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("arcgis/describe-layer", {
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
	result, err := c.Run(ctx, "arcgis/describe-layer", sandbase.Params{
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

Same call via the path form: `POST /v1/api/arcgis/describe-layer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | ArcGIS REST service or layer URL, or an ArcGIS Online item page (https://www.arcgis.com/home/item.html?id=…). https://<host>/<adaptor>/rest/services/<folder>/<service>/FeatureServer[/<layer>] or …/MapServer[/<layer>],…  |
| `layer` | number |  | Layer id within the service, when the URL names the service only.  |
| `item_id` | string |  | ArcGIS item id of a Feature Service or Map Service (from search_datasets), optionally with a Hub `_<layer>` suffix. Alternative to url. Pattern: ^[0-9a-fA-F]{32}(_[0-9]{1,6})?$.  |

## Details

This API retrieves metadata for an ArcGIS FeatureServer or MapServer service or individual layer, including schema fields, geometry types, spatial extents, service limits, and data attribution. It requires either an ArcGIS REST URL or an ArcGIS Online item ID, with an optional layer ID when referencing a top-level service.

### Use cases

- Identify available sublayer IDs and geometry types within a multi-layer service before fetching features.
- Inspect field names, data types, and attribute domains to build valid query filters.
- Retrieve licensing terms, copyright strings, and citation credits for a dataset.
- Check query capabilities such as pagination support, order-by support, and maximum record limits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/arcgis/describe-layer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | string | No | ArcGIS item id of a Feature Service or Map Service (from search_datasets), optionally with a Hub `_<layer>` suffix. Alternative to url. Pattern: ^[0-9a-fA-F]{32}(_[0-9]{1,6})?$. |
| `layer` | number | No | Layer id within the service, when the URL names the service only. |
| `url` | string | No | ArcGIS REST service or layer URL, or an ArcGIS Online item page (https://www.arcgis.com/home/item.html?id=…). https://<host>/<adaptor>/rest/services/<folder>/<service>/FeatureServer[/<layer>] or …/MapServer[/<layer>], on ArcGIS Online (services*.arcgis.com/<orgId>/arcgis/rest/services/…) or an agency's ArcGIS Server (gis.<agency>.gov/arcgis/rest/services/…), or ArcGIS Online's stored-credential proxy (utility.arcgis.com/usrsvcs/servers/<itemId>/rest/services/…) as search_datasets returns it. Query strings are ignored; URLs carrying a token or key are refused. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": {
    "access_information": "Source: FEMA, Esri",
    "copyright_text": null,
    "item_id": "ccd29fb4bd5e4b44a2d61638829a5d7e",
    "item_title": "USA Flood Hazard Areas",
    "item_url": "https://www.arcgis.com/home/item.html?id=ccd29fb4bd5e4b44a2d61638829a5d7e",
    "license_info": "This work is licensed under the Esri Master License Agreement. View Summary | View Terms of Use"
  },
  "layer": {
    "bbox_wgs84": [
      -170.84842
    ],
    "capabilities": [
      "Query"
    ],
    "copyright_text": null,
    "description": null,
    "display_field": null,
    "extent": {
      "wkid": 3857,
      "xmax": 16233965.037100002,
      "xmin": -19018759.0796,
      "ymax": 10040669.876500005,
      "ymin": -1617292.3216999993
    },
    "field_count": 23,
    "fields": [
      {
        "alias": "Object ID",
        "domain": null,
        "length": null,
        "name": "OBJECTID",
        "nullable": false,
        "type": "OID"
      }
    ],
    "geometry_type": "Polygon",
    "id": 0,
    "max_record_count": 2000,
    "name": "USA_Flood_Hazard_Areas",
    "object_id_field": "OBJECTID",
    "queryable": true,
    "supports_order_by": true,
    "supports_pagination": true,
    "supports_statistics": true,
    "type": "Feature Layer",
    "url": "https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0"
  },
  "observed_at_ms": 1798478210729,
  "service": {
    "capabilities": [
      "Query"
    ],
    "copyright_text": null,
    "current_version": 12,
    "description": null,
    "host": "services5.arcgis.com",
    "item_id": "ccd29fb4bd5e4b44a2d61638829a5d7e",
    "layers": [
      {
        "geometry_type": "Polygon",
        "id": 0,
        "name": "USA_Flood_Hazard_Areas",
        "parent_layer_id": null,
        "type": "Feature Layer",
        "url": "https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0"
      }
    ],
    "max_record_count": 2000,
    "name": "USA_Flood_Hazard_Areas_view",
    "tables": [],
    "type": "FeatureServer",
    "url": "https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer"
  },
  "url": "https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution.license_info` | Licensing text, terms of use, or master agreement details for the ArcGIS Online item. |
| `layer.id` | Integer identifier for the layer within the ArcGIS service. |
| `layer.geometry_type` | Shape type of the layer's features, such as Polygon or Point. |
| `layer.fields[].name` | Machine-readable field name used in query filters and return field lists. |
| `layer.fields[].type` | Attribute data type, such as OID, String, Integer, or Date. |
| `layer.extent.wkid` | Well-Known ID (WKID) representing the spatial reference system of the layer extent coordinates. |
| `layer.max_record_count` | Maximum number of feature records the layer will return in a single query request. |
| `layer.supports_pagination` | Boolean indicating whether the layer supports result offsetting and limit-based pagination. |
| `service.layers[].name` | Display name of a layer or table available within the parent service. |

### Notes

- Pass a service or layer URL discovered via [arcgis/search-datasets](search-datasets.md) or provide an ArcGIS 32-character hexadecimal item ID.
- Private, token-protected, or credentialed services return a not_found error, and URLs carrying token query parameters are rejected.
- Inspect `layer.fields` and `layer.max_record_count` before submitting feature queries to [arcgis/query-layer](query-layer.md).
- Data comes from ArcGIS public GIS layers and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/arcgis/describe-layer.json`](../../../catalog/models/arcgis/describe-layer.json) · Store page: https://www.sandbase.ai/model/arcgis/describe-layer
