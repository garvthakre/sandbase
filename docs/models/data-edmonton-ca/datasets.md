# City of Edmonton Open Data Datasets API: pricing, parameters and code examples

`data-edmonton-ca/datasets` · data API · City of Edmonton Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-edmonton-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-edmonton-ca%2Fdatasets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when the 4x4 dataset id is unknown: find the dataset, then call `dataset` for its columns and `rows` for its data.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Fdatasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Fdatasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-edmonton-ca/datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-edmonton-ca/datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-edmonton-ca/datasets", {});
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
	result, err := c.Run(ctx, "data-edmonton-ca/datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-edmonton-ca/datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `only` | string |  | Restrict to one asset type. `datasets` are the tabular assets that `rows` can query.  |
| `tags` | array |  | Portal tags as returned by `facets`; an asset must carry all of them.  |
| `limit` | number |  | Results per page (1-100).  |
| `order` | string |  | Sort order. `relevance` (default) needs a `query`; the others are descending except `name`.  |
| `query` | string |  | Free-text search over names, descriptions, tags and columns, for example `permits` or `building permits`.  |
| `cursor` | string |  | Opaque `next_cursor` from the previous page; return it with the same search parameters.  |
| `category` | string |  | Exact portal category as returned by `facets` (for example `Housing and Buildings`).  |
| `dataset_id` | string |  | Look up one asset by 4x4 id (for example `24uj-dj8v`) or by a data.edmonton.ca URL containing it. Unknown ids are not_found.  |

## Details

This endpoint searches the City of Edmonton open data catalog and returns asset metadata such as identifiers, asset types, descriptions, tags, and column definitions. You can filter the catalog by free-text query, category, tags, asset type, or retrieve a specific asset directly by its 4x4 identifier. It provides the dataset IDs and resource URLs needed to query data rows in downstream endpoints.

### Use cases

- Locate tabular dataset IDs related to specific keywords like building permits or transit schedules.
- Look up metadata and column schemas for a single asset using its 4x4 identifier.
- Filter the Edmonton portal catalog by category and tags to discover available map views and charts.
- Find queryable tabular datasets that provide an API URL for row-level extraction.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-edmonton-ca/datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Exact portal category as returned by `facets` (for example `Housing and Buildings`). |
| `cursor` | string | No | Opaque `next_cursor` from the previous page; return it with the same search parameters. |
| `dataset_id` | string | No | Look up one asset by 4x4 id (for example `24uj-dj8v`) or by a data.edmonton.ca URL containing it. Unknown ids are not_found. |
| `limit` | number | No | Results per page (1-100). |
| `only` | string | No | Restrict to one asset type. `datasets` are the tabular assets that `rows` can query. |
| `order` | string | No | Sort order. `relevance` (default) needs a `query`; the others are descending except `name`. |
| `query` | string | No | Free-text search over names, descriptions, tags and columns, for example `permits` or `building permits`. |
| `tags` | array<string> | No | Portal tags as returned by `facets`; an asset must carry all of them. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "datasets": [
    {
      "api_url": "https://data.edmonton.ca/resource/24uj-dj8v.json",
      "attribution": "City of Edmonton",
      "attribution_link": null,
      "category": "Urban Planning & Economy",
      "columns": [
        {
          "datatype": "Text",
          "field_name": "building_type",
          "name": "BUILDING_TYPE"
        }
      ],
      "created_at": "2014-06-30T20:10:32.000Z",
      "data_updated_at": "2026-12-28T10:20:32.000Z",
      "description": "List of issued building permits from the City of Edmonton - Urban Planning & Economy Department for the public to do construction or maintenance on a structu...",
      "domain": "data.edmonton.ca",
      "download_count": 65097,
      "id": "24uj-dj8v",
      "license": "See Terms of Use",
      "link": "https://data.edmonton.ca/Urban-Planning-Economy/General-Building-Permits/24uj-dj8v",
      "metadata_updated_at": "2026-12-28T10:09:48.000Z",
      "name": "General Building Permits",
      "page_views_total": 221892,
      "parent_ids": [],
      "permalink": "https://data.edmonton.ca/d/24uj-dj8v",
      "provenance": "official",
      "tags": [
        "building permits"
      ],
      "type": "dataset",
      "updated_at": "2026-12-28T10:20:32.000Z"
    }
  ],
  "next_cursor": "20",
  "observed_at_ms": 1798473804585,
  "portal": "data.edmonton.ca",
  "query": null,
  "source_url": "https://api.us.socrata.com/api/catalog/v1?search_context=data.edmonton.ca&domains=data.edmonton.ca&limit=20&offset=0",
  "total_count": 2100
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of asset records returned in the current page. |
| `total_count` | The total number of assets matching the query criteria across the entire portal catalog. |
| `next_cursor` | An opaque string token passed into the cursor parameter to retrieve the next page of results. |
| `datasets[].id` | The unique 4x4 alphanumeric identifier for the asset on data.edmonton.ca. |
| `datasets[].name` | The public title of the dataset or asset. |
| `datasets[].type` | The asset type classification, such as dataset, map, chart, or story. |
| `datasets[].api_url` | The SODA API endpoint URL for querying tabular data rows, or null if the asset is not a tabular dataset. |
| `datasets[].columns[].field_name` | The programmatic column identifier used when querying dataset rows. |
| `datasets[].columns[].datatype` | The schema data type for the column, such as Text, Number, or Point. |
| `datasets[].download_count` | The total cumulative number of times the asset has been downloaded. |

### Notes

- To retrieve row-level records, filter with only set to 'datasets' and pass the dataset id to [data-edmonton-ca/rows](rows.md); non-dataset assets have a null api_url and cannot be queried for rows.
- Use [data-edmonton-ca/facets](facets.md) to discover valid values for the category and tags filter parameters.
- Pagination is controlled using limit (accepting 1 to 100) and the opaque next_cursor string from the previous page response.
- Supplying an unknown dataset_id returns a not_found error, while search queries that match no assets return a 200 response with an empty datasets array.
- Data comes from City of Edmonton Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-edmonton-ca/datasets.json`](../../../catalog/models/data-edmonton-ca/datasets.json) · Store page: https://www.sandbase.ai/model/data-edmonton-ca/datasets
