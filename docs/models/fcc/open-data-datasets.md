# FCC Open Data Datasets API: pricing, parameters and code examples

`fcc/open-data-datasets` · data API · FCC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fcc%2Fopen-data-datasets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the 4x4 dataset id for a topic (`broadband`, `consumer complaints`) before `open_data_rows`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fopen-data-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fopen-data-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fcc/open-data-datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fcc/open-data-datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fcc/open-data-datasets", {});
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
	result, err := c.Run(ctx, "fcc/open-data-datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fcc/open-data-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Full-text catalog search; omit to list every dataset.  |
| `offset` | number |  | Offset.  |

## Details

This API searches the FCC open data catalog and returns metadata for published datasets. Users can pass an optional full-text search query along with limit and offset parameters to browse or filter listings. Each entry includes the dataset's unique identifier, schema column names, update timestamps, and web links.

### Use cases

- Find the 4x4 dataset ID for consumer complaint logs before querying row-level data.
- Search the catalog for broadband and wireline datasets available for public analysis.
- Inspect dataset schemas and available column field names prior to automated ingestion.
- Track the update dates and download counts of regulatory datasets over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fcc/open-data-datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `query` | string | No | Full-text catalog search; omit to list every dataset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "datasets": [
    {
      "attribution_link": "https://consumercomplaints.fcc.gov/hc/en-us",
      "category": "Consumer",
      "columns": [
        "caller_id_number"
      ],
      "created_at": "2016-03-07T23:15:08.000Z",
      "data_updated_at": "2026-12-28T05:57:09.000Z",
      "description": "Individual informal consumer complaint data detailing complaints filed with the Consumer Help Center beginning October 31, 2014. This data represents informa...",
      "download_count": 51806,
      "id": "3xyp-aqkj",
      "license": "Public Domain U.S. Government",
      "link": "https://opendata.fcc.gov/Consumer/CGB-Consumer-Complaints-Data/3xyp-aqkj",
      "name": "CGB - Consumer Complaints Data",
      "tags": [
        "fcc"
      ],
      "type": "dataset",
      "updated_at": "2026-12-28T05:57:09.000Z",
      "url": "https://opendata.fcc.gov/d/3xyp-aqkj"
    }
  ],
  "next_offset": 10,
  "observed_at_ms": 1798473605120,
  "offset": 0,
  "query_url": "https://opendata.fcc.gov/api/catalog/v1?search_context=opendata.fcc.gov&only=datasets&limit=10&offset=0",
  "total": 56
}
```

### Response fields

| Field | Meaning |
|---|---|
| `datasets[].id` | The four-by-four alphanumeric identifier assigned to the dataset. |
| `datasets[].name` | The human-readable title of the dataset. |
| `datasets[].category` | The FCC bureau or subject area category grouping the dataset, such as Consumer or Wireline. |
| `datasets[].columns` | An array of field name strings representing the columns available in the dataset. |
| `datasets[].data_updated_at` | The ISO 8601 UTC timestamp indicating when the underlying data records were last modified. |
| `datasets[].download_count` | The cumulative number of times the dataset has been downloaded. |
| `datasets[].url` | The direct web address to access the dataset's catalog landing page. |
| `total` | The total number of datasets matching the search criteria across all pages. |
| `next_offset` | The offset integer to supply in subsequent requests to retrieve the next page of results. |

### Notes

- Pagination is controlled using the `limit` and `offset` parameters, with `next_offset` indicating the offset value for the subsequent page.
- Omit the `query` parameter to list all available datasets across the catalog.
- Use the returned `datasets[].id` value to query individual table records via [fcc/open-data-rows](open-data-rows.md).
- Data comes from FCC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fcc/open-data-datasets.json`](../../../catalog/models/fcc/open-data-datasets.json) · Store page: https://www.sandbase.ai/model/fcc/open-data-datasets
