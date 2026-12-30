# CMS Medicare Provider Data Search Datasets API: pricing, parameters and code examples

`medicare/search-datasets` · data API · CMS Medicare Provider Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-medicare-provider-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=medicare%2Fsearch-datasets#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Medicare provider quality, hospital, nursing home, home health, hospice, dialysis, and clinician dataset IDs and download links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=medicare%2Fsearch-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=medicare%2Fsearch-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "medicare/search-datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('medicare/search-datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("medicare/search-datasets", {});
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
	result, err := c.Run(ctx, "medicare/search-datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/medicare/search-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results per page (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive substring search across title, description, dataset ID, theme, and keywords.  |
| `theme` | string |  | Optional theme filter (e.g. Hospitals, Nursing homes, Dialysis facilities, Doctors and clinicians).  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `keyword` | string |  | Optional keyword filter.  |
| `continuation` | string |  | Opaque offset cursor from a previous call.  |

## Details

This API searches the CMS Medicare Provider Data catalog and returns metadata for available datasets, including their unique identifiers, titles, and direct CSV download links. It accepts optional filtering parameters such as keyword, theme, text query, and pagination controls like limit and offset. When called with an empty request, it returns a paginated list of all available provider datasets.

### Use cases

- Locate specific dataset IDs to query rows or retrieve detailed schema information via downstream APIs.
- Find direct CSV download URLs for dialysis facility listings, state quality averages, and national metrics.
- Filter provider datasets by healthcare categories such as hospitals, nursing homes, or dialysis facilities.
- Monitor dataset maintenance schedules using release, modification, and upcoming update dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/medicare/search-datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous call. |
| `keyword` | string | No | Optional keyword filter. |
| `limit` | number | No | Results per page (default 20, max 100). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `query` | string | No | Optional case-insensitive substring search across title, description, dataset ID, theme, and keywords. |
| `theme` | string | No | Optional theme filter (e.g. Hospitals, Nursing homes, Dialysis facilities, Doctors and clinicians). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "20",
  "items": [
    {
      "api_url": "https://data.cms.gov/provider-data/api/1/datastore/query/23ew-n7w9/0",
      "dataset_id": "23ew-n7w9",
      "description": "A list of all dialysis facilities registered with Medicare that includes addresses and phone numbers, as well as services and quality of care provided.",
      "download_url": "https://data.cms.gov/provider-data/sites/default/files/resources/610e4ab03db86f9cfac93530c3ba5a7c_1792706819/DFC_FACILITY_2.csv",
      "issued": "2020-03-14",
      "keywords": [
        "Quality"
      ],
      "landing_page": "https://data.cms.gov/provider-data/dataset/23ew-n7w9",
      "modified": "2026-10-22",
      "next_update_date": "2027-01-20",
      "themes": [
        "Dialysis facilities"
      ],
      "title": "Dialysis Facility - Listing by Facility"
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://data.cms.gov/provider-data/api/1/metastore/schemas/dataset/items",
  "total_count": 239
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | The total number of datasets matching the search criteria across all pages. |
| `continuation` | An opaque token string used to retrieve the next page of results. |
| `items[].dataset_id` | The unique identifier for the CMS provider dataset, such as 23ew-n7w9. |
| `items[].title` | The human-readable name of the dataset. |
| `items[].description` | A summary explaining the contents, scope, and metrics included in the dataset. |
| `items[].download_url` | The direct URL to download the full dataset as a CSV file. |
| `items[].api_url` | The endpoint URL for directly querying records within the datastore. |
| `items[].themes[]` | The categories or facility classifications assigned to the dataset, such as Dialysis facilities. |
| `items[].modified` | The date the dataset was last updated, formatted as YYYY-MM-DD. |
| `items[].next_update_date` | The anticipated date of the next dataset release, formatted as YYYY-MM-DD. |

### Notes

- Pagination is handled using 'limit' (default 20, maximum 100) and zero-based 'offset', or by passing the 'continuation' string returned in the response.
- The 'query' parameter performs a case-insensitive substring search across the dataset ID, title, description, theme, and keywords.
- Use the returned 'dataset_id' to fetch individual records using [medicare/query-rows](query-rows.md) or inspect dataset metadata using [medicare/get-dataset](get-dataset.md).
- Data comes from CMS Medicare Provider Data and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/medicare/search-datasets.json`](../../../catalog/models/medicare/search-datasets.json) · Store page: https://www.sandbase.ai/model/medicare/search-datasets
