# ArcGIS public GIS layers Search Datasets API: pricing, parameters and code examples

`arcgis/search-datasets` · data API · ArcGIS public GIS layers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/arcgis-public-gis-layers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=arcgis%2Fsearch-datasets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find which public ArcGIS layer holds the data (a county's parcels or zoning, FEMA flood zones, a park's trails, a city's permits) and get its service URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=arcgis%2Fsearch-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=arcgis%2Fsearch-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "arcgis/search-datasets", "q": "USA Flood Hazard Areas"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('arcgis/search-datasets', {'q': 'USA Flood Hazard Areas'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("arcgis/search-datasets", {
  "q": "USA Flood Hazard Areas"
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
	result, err := c.Run(ctx, "arcgis/search-datasets", sandbase.Params{
		"q": "USA Flood Hazard Areas",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/arcgis/search-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Keywords (ArcGIS search syntax allowed, e.g. `parcels Napa`, `title:zoning`, `tags:flood`). Every word must match the item's title, tags, snippet, description or type keywords (stemmed: `limited` also matches `limit`;…  |
| `bbox` | array |  | [west, south, east, north] in WGS84 degrees: items whose extent intersects it.  |
| `page` | number |  | Page.  |
| `site` | string |  | An ArcGIS Hub open-data site (hostname or any URL on it, e.g. data-smcmaps.opendata.arcgis.com or opendata.dc.gov). Restricts results to the site's organization.  |
| `sort` | string |  | Sort.  |
| `type` | string |  | Service type; feature services support the richest queries.  |
| `limit` | number |  | Limit.  |
| `owner` | string |  | ArcGIS username of the publisher (from a previous result's owner).  |
| `org_id` | string |  | ArcGIS Online organization id, e.g. the segment after services.arcgis.com/ in a service URL. Pattern: ^[A-Za-z0-9]{10,32}$.  |

## Details

This API searches the public ArcGIS Online and ArcGIS Hub catalogs for public government GIS layers, such as parcels, flood zones, zoning maps, and boundaries. It takes search keywords along with optional spatial bounds, organization IDs, publisher usernames, or Hub domain filters. It returns matching Feature Services and Map Services complete with their metadata, spatial extents, and direct REST endpoint URLs.

### Use cases

- Locate authoritative municipal or county GIS endpoints for parcel and boundary data by keyword and location.
- Find FEMA flood hazard and zone boundary layers intersecting a specific WGS84 bounding box.
- Discover open datasets published across a specific ArcGIS Hub open data portal domain.
- Retrieve the direct REST FeatureServer URL needed to inspect schemas or query spatial features.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/arcgis/search-datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "USA Flood Hazard Areas"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bbox` | array<number> | No | [west, south, east, north] in WGS84 degrees: items whose extent intersects it. |
| `limit` | number | No | Limit. |
| `org_id` | string | No | ArcGIS Online organization id, e.g. the segment after services.arcgis.com/ in a service URL. Pattern: ^[A-Za-z0-9]{10,32}$. |
| `owner` | string | No | ArcGIS username of the publisher (from a previous result's owner). |
| `page` | number | No | Page. |
| `q` | string | No | Keywords (ArcGIS search syntax allowed, e.g. `parcels Napa`, `title:zoning`, `tags:flood`). Every word must match the item's title, tags, snippet, description or type keywords (stemmed: `limited` also matches `limit`; `access`, `feature`, `service`, `data` match every hosted layer), so use 2–4 specific subject words, not a sentence; a long descriptive query returns zero items with a `no_matches` warning. A publisher or place name the item's text lacks excludes it (NZTA's `LAR_Sections` layer is not found by `NZTA limited access road`): put the publisher in owner/org_id/site and the place in bbox or site instead. A page where no item carries every word in its title, tags or snippet carries a `weak_matches` warning. |
| `site` | string | No | An ArcGIS Hub open-data site (hostname or any URL on it, e.g. data-smcmaps.opendata.arcgis.com or opendata.dc.gov). Restricts results to the site's organization. |
| `sort` | string | No | Sort. |
| `type` | string | No | Service type; feature services support the richest queries. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "access": "public",
      "access_information": "Source: FEMA, Esri",
      "authoritative": true,
      "bbox": [
        -83.190567
      ],
      "content_status": "public_authoritative",
      "created": "2026-03-23T19:28:14Z",
      "id": "ccd29fb4bd5e4b44a2d61638829a5d7e",
      "item_url": "https://www.arcgis.com/home/item.html?id=ccd29fb4bd5e4b44a2d61638829a5d7e",
      "license_info": "This work is licensed under the Esri Master License Agreement. View Summary | View Terms of Use",
      "modified": "2026-12-14T19:36:08Z",
      "org_id": "7weheFjxuNkGGiZi",
      "owner": "esri_landscapes",
      "snippet": "This feature layer displays Flood Hazard Areas from the Flood Insurance Rate Map created by the Federal Emergency Management Agency, updated annually.",
      "tags": [
        "FIRM"
      ],
      "title": "USA Flood Hazard Areas",
      "type": "Feature Service",
      "url": "https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer",
      "views": 798988
    }
  ],
  "limit": 20,
  "next_page": 2,
  "observed_at_ms": 1798478211773,
  "org_id": null,
  "page": 1,
  "query": "(USA Flood Hazard Areas) AND (type:\"Feature Service\" OR type:\"Map Service\")",
  "site": null,
  "total": 792
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of catalog items returned in the current response page. |
| `total` | The total number of public datasets matching the search query across the catalog. |
| `next_page` | The page number for the next set of results, or null if on the last page. |
| `items[].id` | The unique 32-character hexadecimal identifier of the ArcGIS item. |
| `items[].title` | The display name of the GIS dataset. |
| `items[].type` | The service format of the layer, such as 'Feature Service' or 'Map Service'. |
| `items[].url` | The direct ArcGIS REST endpoint URL for the hosted FeatureServer or MapServer. |
| `items[].bbox` | The geographic bounding coordinates of the dataset's extent in WGS84 degrees. |
| `items[].authoritative` | Boolean flag indicating whether the dataset is marked as an authoritative public record. |
| `items[].org_id` | The unique identifier of the ArcGIS Online organization hosting the item. |

### Notes

- Search terms in `q` must match all words across an item's title, snippet, description, or tags; keep queries to 2–4 concise keywords to prevent zero-result warnings.
- Bounding boxes must be formatted as `[west, south, east, north]` in standard WGS84 decimal degrees.
- Results can be paged using `page` and `limit` up to a maximum catalog depth of 10,000 items.
- The returned `url` can be passed directly to [arcgis/describe-layer](describe-layer.md) to view layer schemas or [arcgis/query-layer](query-layer.md) to fetch geometry and attributes.
- Data comes from ArcGIS public GIS layers and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/arcgis/search-datasets.json`](../../../catalog/models/arcgis/search-datasets.json) · Store page: https://www.sandbase.ai/model/arcgis/search-datasets
