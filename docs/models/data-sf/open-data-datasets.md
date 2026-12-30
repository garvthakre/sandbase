# DataSF open data portal Open Data Datasets API: pricing, parameters and code examples

`data-sf/open-data-datasets` · data API · DataSF open data portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/datasf-open-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-sf%2Fopen-data-datasets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when the 4x4 dataset id is unknown: find the dataset, then call `dataset` for its columns and `rows` for its data.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fopen-data-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fopen-data-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-sf/open-data-datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-sf/open-data-datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-sf/open-data-datasets", {});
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
	result, err := c.Run(ctx, "data-sf/open-data-datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-sf/open-data-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `only` | string |  | Restrict to one asset type. `datasets` are the tabular assets that `rows` can query.  |
| `tags` | array |  | Portal tags as returned by `facets`; an asset must carry all of them.  |
| `limit` | number |  | Results per page (1-100).  |
| `order` | string |  | Sort order. `relevance` (default) needs a `query`; the others are descending except `name`.  |
| `query` | string |  | Free-text search over names, descriptions, tags and columns, for example `zoning` or `building permits`.  |
| `cursor` | string |  | Opaque `next_cursor` from the previous page; return it with the same search parameters.  |
| `category` | string |  | Exact portal category as returned by `facets` (for example `Housing and Buildings`).  |
| `dataset_id` | string |  | Look up one asset by 4x4 id (for example `3i4a-hu95`) or by a data.sf.gov / data.sfgov.org URL containing it. Unknown ids are not_found.  |

## Details

This API searches the DataSF open data catalog and returns metadata, schema structures, and API endpoints for available public assets. It accepts optional filtering criteria such as free-text queries, specific categories, tags, asset types, sorting options, or a direct 4x4 dataset identifier. Use it to discover datasets and retrieve the identifier needed to fetch records.

### Use cases

- Search the catalog for specific keywords like 'zoning' or 'building permits' to discover relevant datasets.
- Look up metadata and column schemas for a single dataset using its unique 4x4 identifier.
- Filter the DataSF catalog by category or tag to find tabular datasets ready for data querying.
- Identify tabular datasets that provide a SODA endpoint for downstream row retrieval.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-sf/open-data-datasets" \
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
| `dataset_id` | string | No | Look up one asset by 4x4 id (for example `3i4a-hu95`) or by a data.sf.gov / data.sfgov.org URL containing it. Unknown ids are not_found. |
| `limit` | number | No | Results per page (1-100). |
| `only` | string | No | Restrict to one asset type. `datasets` are the tabular assets that `rows` can query. |
| `order` | string | No | Sort order. `relevance` (default) needs a `query`; the others are descending except `name`. |
| `query` | string | No | Free-text search over names, descriptions, tags and columns, for example `zoning` or `building permits`. |
| `tags` | array<string> | No | Portal tags as returned by `facets`; an asset must carry all of them. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "datasets": [
    {
      "api_url": null,
      "attribution": null,
      "attribution_link": null,
      "category": "",
      "columns": [],
      "created_at": "2023-10-18T15:38:24.000Z",
      "data_updated_at": "2023-10-27T19:40:39.000Z",
      "description": "<b><i>***As of November 2023, this map has been updated to use a new format. For details, please see <a href=\"https://data.sfgov.org/stories/s/q44z-zyx4\">her...",
      "domain": "data.sf.gov",
      "download_count": 6162,
      "id": "srq6-hmpi",
      "license": "Open Data Commons Public Domain Dedication and License",
      "link": "https://data.sf.gov/dataset/San-Francisco-ZIP-Codes/srq6-hmpi",
      "metadata_updated_at": "2024-03-13T18:56:12.000Z",
      "name": "San Francisco ZIP Codes",
      "page_views_total": 723735,
      "parent_ids": [
        "uq3t-6t53"
      ],
      "permalink": "https://data.sf.gov/d/srq6-hmpi",
      "provenance": "official",
      "tags": [],
      "type": "map",
      "updated_at": "2024-03-13T18:56:12.000Z"
    }
  ],
  "next_cursor": "20",
  "observed_at_ms": 1798473379216,
  "portal": "data.sf.gov",
  "query": null,
  "source_url": "https://api.us.socrata.com/api/catalog/v1?search_context=data.sf.gov&limit=20&offset=0",
  "total_count": 1231
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of dataset and asset results returned in the current response page. |
| `total_count` | The total number of assets matching the query criteria across all pages. |
| `next_cursor` | An opaque string token used to fetch the subsequent page of search results. |
| `datasets[].id` | The unique 4x4 alphanumeric identifier for the asset on the data portal. |
| `datasets[].name` | The display title of the asset or dataset. |
| `datasets[].type` | The asset type classification, such as 'dataset', 'map', 'filter', 'chart', or 'story'. |
| `datasets[].api_url` | The direct SODA API endpoint URL for tabular datasets, or null if the asset cannot be queried for rows. |
| `datasets[].category` | The primary portal category assigned to the asset, such as 'Economy and Community'. |
| `datasets[].columns[].field_name` | The machine-readable identifier for a column used when querying rows. |
| `datasets[].download_count` | The total lifetime number of file downloads recorded for the asset. |

### Notes

- Pagination is controlled using `limit` (1 to 100) and the opaque `next_cursor` value returned from the previous request.
- To retrieve rows using [data-sf/open-data-rows](open-data-rows.md), filter by `only: "datasets"` or ensure the asset's `type` is `dataset` with a non-null `api_url`.
- Queries with no matches return an HTTP 200 with an empty `datasets` array, while querying an unknown `dataset_id` returns a not found error.
- Use [data-sf/open-data-facets](open-data-facets.md) to discover valid category and tag strings before filtering.
- Data comes from DataSF open data portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-sf/open-data-datasets.json`](../../../catalog/models/data-sf/open-data-datasets.json) · Store page: https://www.sandbase.ai/model/data-sf/open-data-datasets
