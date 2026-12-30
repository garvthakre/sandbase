# Socrata open-data portals Search Datasets API: pricing, parameters and code examples

`socrata/search-datasets` · data API · Socrata open-data portals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/socrata-open-data-portals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=socrata%2Fsearch-datasets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for city, county or state open data (permits, inspections, 311, code violations, business licenses, crime, property) when the dataset id is unknown.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=socrata%2Fsearch-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=socrata%2Fsearch-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "socrata/search-datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('socrata/search-datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("socrata/search-datasets", {});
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
	result, err := c.Run(ctx, "socrata/search-datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/socrata/search-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tags` | array |  | Portal tags; with `domain` these are the portal's own tags (e.g. `permits`).  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Free-text search over dataset names, descriptions, columns and tags, e.g. `building permits`, `restaurant inspections`, `311`.  |
| `domain` | string |  | Limit to one portal: hostname or URL (data.cityofchicago.org). Verified as a Socrata domain (US region first, then EU). Omit to search every public Socrata portal in `region`.  |
| `offset` | number |  | Result offset (next_offset of the previous page). The Discovery API stops at 10000 results.  |
| `region` | string |  | Discovery API region for an all-portal search (us: US/Canada/most portals; eu: European portals such as opendata.rdw.nl). With `domain` it is only the first region tried.  |
| `category` | string |  | Category filter. With `domain`: the portal's own category name (e.g. `Buildings`). Without: Socrata's global lowercase categories (e.g. `public safety`).  |

## Details

This API searches Socrata open-data catalogs for datasets across all public portals in a region or within a single portal domain. It accepts optional filters for free-text search terms, categories, tags, domains, and pagination limits. The response returns metadata for matching datasets, including unique identifiers, descriptions, column schemas, and direct API endpoints.

### Use cases

- Find dataset identifiers for municipal records like building permits, 311 calls, or restaurant inspections.
- Catalog all datasets published by a specific city or county portal domain.
- Search across regional portals for topic-specific data matching keywords or categories.
- Retrieve column names and data types to prepare queries before fetching rows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/socrata/search-datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category filter. With `domain`: the portal's own category name (e.g. `Buildings`). Without: Socrata's global lowercase categories (e.g. `public safety`). |
| `domain` | string | No | Limit to one portal: hostname or URL (data.cityofchicago.org). Verified as a Socrata domain (US region first, then EU). Omit to search every public Socrata portal in `region`. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Result offset (next_offset of the previous page). The Discovery API stops at 10000 results. |
| `query` | string | No | Free-text search over dataset names, descriptions, columns and tags, e.g. `building permits`, `restaurant inspections`, `311`. |
| `region` | string | No | Discovery API region for an all-portal search (us: US/Canada/most portals; eu: European portals such as opendata.rdw.nl). With `domain` it is only the first region tried. |
| `tags` | array<string> | No | Portal tags; with `domain` these are the portal's own tags (e.g. `permits`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "datasets": [
    {
      "api_url": "https://www.dallasopendata.com/resource/9fxf-t2tr.json",
      "attribution": "Dallas Police Department",
      "category": "Public Safety",
      "column_count": 13,
      "columns": [
        {
          "datatype": "Text",
          "field_name": "division",
          "name": "Division"
        }
      ],
      "created_at": "2013-10-08T16:07:58.000Z",
      "data_updated_at": "2026-12-28T07:06:02.000Z",
      "description": "Due to technical issues the Active Calls dataset may experience intermittent delays in automated data refreshing. Staff is actively monitoring the situation....",
      "domain": "www.dallasopendata.com",
      "download_count": 6570866,
      "id": "9fxf-t2tr",
      "license": "Open Data Commons Attribution License",
      "name": "Dallas Police Active Calls",
      "page_views_total": 10600154,
      "permalink": "https://www.dallasopendata.com/d/9fxf-t2tr",
      "tags": [
        "criminal"
      ],
      "updated_at": "2026-12-28T07:06:02.000Z"
    }
  ],
  "domain": null,
  "next_offset": 10,
  "observed_at_ms": 1798441651711,
  "offset": 0,
  "query": null,
  "region": "us",
  "source_url": "https://api.us.socrata.com/api/catalog/v1?only=dataset&limit=10&offset=0",
  "total_count": 10000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of dataset records returned in the current page. |
| `total_count` | The total number of datasets matching the search criteria, capped at 10000. |
| `next_offset` | The offset value to pass in subsequent requests to retrieve the next page of results. |
| `datasets[].id` | The unique 4x4 alphanumeric identifier for the dataset. |
| `datasets[].name` | The title of the dataset. |
| `datasets[].domain` | The hostname of the Socrata portal where the dataset is hosted. |
| `datasets[].columns[].field_name` | The API field name used when filtering or querying this column. |
| `datasets[].columns[].datatype` | The data type of the column, such as Text, Number, or Calendar date. |
| `datasets[].api_url` | The direct SODA API endpoint URL for reading the dataset's rows. |
| `datasets[].data_updated_at` | The ISO 8601 UTC timestamp indicating when the dataset rows were last refreshed. |

### Notes

- Pagination is controlled using `limit` (up to 100) and `offset`, but the catalog discovery index stops returning results past an offset of 10000.
- Queries with no matches return an empty `datasets` array, while passing an unserved domain produces an `invalid_input not_socrata_portal` error.
- After discovering a dataset ID, use [socrata/describe-dataset](describe-dataset.md) for the full column list and row count, or [socrata/query-dataset](query-dataset.md) to fetch rows.
- Data comes from Socrata open-data portals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/socrata/search-datasets.json`](../../../catalog/models/socrata/search-datasets.json) · Store page: https://www.sandbase.ai/model/socrata/search-datasets
