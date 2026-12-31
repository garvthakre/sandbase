# USGS National Map Dataset Catalog API: pricing, parameters and code examples

`nationalmap/list-datasets` · data API · USGS National Map · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usgs-national-map.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nationalmap%2Flist-datasets#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering dataset tags (such as US Topo or 3DEP Elevation) and metadata before searching for downloadable National Map products.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nationalmap%2Flist-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nationalmap%2Flist-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nationalmap/list-datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nationalmap/list-datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nationalmap/list-datasets", {});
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
	result, err := c.Run(ctx, "nationalmap/list-datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nationalmap/list-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of datasets to return (default 50).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against title, tag, or description.  |
| `category` | string |  | Optional case-insensitive substring filter matched against parentCategory (e.g. Map, Data).  |

## Details

This API returns a list of geospatial datasets available through the USGS National Map Access service, including tags, descriptions, and catalog links. Requests accept optional parameters to limit the result count or filter datasets by category and search keywords.

### Use cases

- Discover available dataset tags before querying for downloadable files in the [nationalmap/search-products](search-products.md) API.
- Filter National Map collections by parent categories such as Map or Data to find specific product types.
- Retrieve metadata catalog URLs on Data.gov or ScienceBase for specific USGS geospatial holdings.
- Check dataset update frequencies and descriptions to select the right boundary or elevation layers for a project.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nationalmap/list-datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional case-insensitive substring filter matched against parentCategory (e.g. Map, Data). |
| `limit` | number | No | Maximum number of datasets to return (default 50). |
| `query` | string | No | Optional case-insensitive keyword filter matched against title, tag, or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "data_gov_url": "https://catalog.data.gov/dataset/usgs-us-topo-map-collection",
      "description": "Layered GeoPDF 7.5 Minute Quadrangle Map. Layers of geospatial data include orthoimagery, roads, grids, geographic names, elevation contours, hydrography, an...",
      "id": "us-topo-main",
      "info_url": "https://www.sciencebase.gov/catalog/item/4f554236e4b018de15819c85",
      "last_updated_date": "Sep 7, 2019",
      "parent_category": "Map",
      "refresh_cycle": "Daily",
      "sb_dataset_tag": "US Topo",
      "title": "US Topo"
    }
  ],
  "source_url": "https://tnmaccess.nationalmap.gov/api/v1/datasets",
  "total_count": 15
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | An array of geospatial dataset records matching the request filters. |
| `items[].id` | Unique string identifier for the dataset within the National Map catalog. |
| `items[].title` | Official title of the dataset. |
| `items[].sb_dataset_tag` | ScienceBase tag string used to identify this dataset in related National Map product searches. |
| `items[].parent_category` | High-level grouping classification for the dataset, such as Map or Data. |
| `items[].refresh_cycle` | Update frequency for the dataset, such as Daily, Monthly, or As Needed. |
| `items[].last_updated_date` | Date the dataset entry was last updated, formatted as Month Day, Year (e.g., Sep 7, 2019). |
| `items[].info_url` | Web URL pointing to the detailed ScienceBase catalog page for the dataset. |
| `total_count` | Total number of datasets matching the criteria before applying the limit. |

### Notes

- The `limit` parameter defaults to 50 results if not specified in the request.
- Filtering with `category` performs a case-insensitive substring match against `parent_category`, while `query` checks across title, tag, and description fields.
- Use the `sb_dataset_tag` values returned here to filter results when calling [nationalmap/search-products](search-products.md).
- Data comes from USGS National Map and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nationalmap/list-datasets.json`](../../../catalog/models/nationalmap/list-datasets.json) · Store page: https://www.sandbase.ai/model/nationalmap/list-datasets
