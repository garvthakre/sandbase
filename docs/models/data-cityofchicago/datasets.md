# Chicago Data Portal Datasets API: pricing, parameters and code examples

`data-cityofchicago/datasets` · data API · Chicago Data Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chicago-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofchicago%2Fdatasets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when the 4x4 dataset id is unknown: find the dataset, then call `dataset` for its columns and `rows` for its data.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofchicago%2Fdatasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofchicago%2Fdatasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofchicago/datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofchicago/datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofchicago/datasets", {});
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
	result, err := c.Run(ctx, "data-cityofchicago/datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofchicago/datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `only` | string |  | Restrict to one asset type. `datasets` are the tabular assets that `rows` can query.  |
| `tags` | array |  | Portal tags as returned by `facets`; an asset must carry all of them.  |
| `limit` | number |  | Results per page (1-100).  |
| `order` | string |  | Sort order. `relevance` (default) needs a `query`; the others are descending except `name`.  |
| `query` | string |  | Free-text search over names, descriptions, tags and columns, for example `311 service requests` or `crimes`.  |
| `cursor` | string |  | Opaque `next_cursor` from the previous page; return it with the same search parameters.  |
| `category` | string |  | Exact portal category as returned by `facets` (for example `Public Safety` or `Service Requests`).  |
| `dataset_id` | string |  | Look up one asset by 4x4 id (for example `v6vf-nfxy`) or by a data.cityofchicago.org URL containing it. Unknown ids are not_found.  |

## Details

This API searches and retrieves metadata from the Chicago Data Portal catalog. It accepts free-text search queries, portal categories, tags, asset types, sort orders, or specific 4x4 asset IDs. Results include asset identifiers, schema columns, data types, descriptions, usage counts, and SODA API endpoints.

### Use cases

- Locate tabular datasets related to specific public services like 311 requests or crime incidents.
- Retrieve the 4x4 dataset ID and SODA API endpoint required to query specific tabular rows.
- Inspect column field names and data types for an asset before downloading its contents.
- Track download counts and total page views across city data assets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofchicago/datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Exact portal category as returned by `facets` (for example `Public Safety` or `Service Requests`). |
| `cursor` | string | No | Opaque `next_cursor` from the previous page; return it with the same search parameters. |
| `dataset_id` | string | No | Look up one asset by 4x4 id (for example `v6vf-nfxy`) or by a data.cityofchicago.org URL containing it. Unknown ids are not_found. |
| `limit` | number | No | Results per page (1-100). |
| `only` | string | No | Restrict to one asset type. `datasets` are the tabular assets that `rows` can query. |
| `order` | string | No | Sort order. `relevance` (default) needs a `query`; the others are descending except `name`. |
| `query` | string | No | Free-text search over names, descriptions, tags and columns, for example `311 service requests` or `crimes`. |
| `tags` | array<string> | No | Portal tags as returned by `facets`; an asset must carry all of them. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "datasets": [
    {
      "api_url": "https://data.cityofchicago.org/resource/ydr8-5enu.json",
      "attribution": "City of Chicago",
      "attribution_link": "http://www.cityofchicago.org",
      "category": "Buildings",
      "columns": [
        {
          "datatype": "Number",
          "field_name": "residential_unit_change",
          "name": "RESIDENTIAL_UNIT_CHANGE"
        }
      ],
      "created_at": "2011-09-30T12:00:08.000Z",
      "data_updated_at": "2026-12-28T15:41:11.000Z",
      "description": "Building permits issued by the City of Chicago from 2006 to the present, excluding permits that have been voided or revoked after issuance. Most types of per...",
      "domain": "data.cityofchicago.org",
      "download_count": 173823,
      "id": "ydr8-5enu",
      "license": "See Terms of Use",
      "link": "https://data.cityofchicago.org/Buildings/Building-Permits/ydr8-5enu",
      "metadata_updated_at": "2026-11-30T19:52:17.000Z",
      "name": "Building Permits",
      "page_views_total": 7145991,
      "parent_ids": [],
      "permalink": "https://data.cityofchicago.org/d/ydr8-5enu",
      "provenance": "official",
      "tags": [
        "buildings"
      ],
      "type": "dataset",
      "updated_at": "2026-12-28T15:41:11.000Z"
    }
  ],
  "next_cursor": "20",
  "observed_at_ms": 1798473435451,
  "portal": "data.cityofchicago.org",
  "query": null,
  "source_url": "https://data.cityofchicago.org/api/catalog/v1?search_context=data.cityofchicago.org&limit=20&offset=0",
  "total_count": 2051
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of dataset results returned in the current page. |
| `total_count` | The total number of catalog assets matching the query parameters. |
| `next_cursor` | An opaque pagination token to pass as cursor in the next request to retrieve the subsequent page. |
| `datasets[].id` | The unique 4x4 alphanumeric identifier of the portal asset. |
| `datasets[].type` | The asset format classification, such as dataset, map, chart, or filter. |
| `datasets[].api_url` | The direct SODA API URL for tabular records, or null if the asset is non-tabular. |
| `datasets[].columns[].field_name` | The machine-readable column key used when querying rows. |
| `datasets[].columns[].datatype` | The data format for the column, such as Text or Number. |
| `datasets[].download_count` | The cumulative number of times the asset has been downloaded. |
| `datasets[].page_views_total` | The total lifetime page views recorded for the asset. |

### Notes

- Paginate results by passing the opaque `next_cursor` string into the `cursor` parameter on subsequent requests along with matching search parameters.
- Only entries where `type` is `dataset` provide a valid `api_url` containing rows that can be queried with [data-cityofchicago/rows](rows.md).
- Looking up an unknown `dataset_id` returns a not found error, whereas search queries with no matches return an empty list with a 200 status code.
- Use [data-cityofchicago/facets](facets.md) to discover valid values for the `category` and `tags` parameters.
- Data comes from Chicago Data Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofchicago/datasets.json`](../../../catalog/models/data-cityofchicago/datasets.json) · Store page: https://www.sandbase.ai/model/data-cityofchicago/datasets
