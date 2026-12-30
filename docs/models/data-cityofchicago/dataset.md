# Chicago Data Portal Dataset API: pricing, parameters and code examples

`data-cityofchicago/dataset` · data API · Chicago Data Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chicago-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofchicago%2Fdataset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before `rows`: column field names and datatypes must come from here, not be guessed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofchicago%2Fdataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofchicago%2Fdataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofchicago/dataset", "dataset_id": "v6vf-nfxy"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofchicago/dataset', {'dataset_id': 'v6vf-nfxy'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofchicago/dataset", {
  "dataset_id": "v6vf-nfxy"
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
	result, err := c.Run(ctx, "data-cityofchicago/dataset", sandbase.Params{
		"dataset_id": "v6vf-nfxy",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofchicago/dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset_id` | string | yes | 4x4 id (for example `v6vf-nfxy`) or a portal URL containing it: https://data.cityofchicago.org/d/<id>, .../<Category>/<Name>/<id>, .../resource/<id>.json.  |

## Details

Returns comprehensive metadata and schema details for a specific Chicago Data Portal dataset, including column definitions, data types, and cached value statistics. It requires a dataset identifier provided either as a 4x4 alphanumeric ID or as a direct portal URL. Use this endpoint before querying dataset contents to discover exact field names, data types, and the unique row identifier.

### Use cases

- Discover valid SoQL field names and data types before constructing queries in data-cityofchicago/rows.
- Inspect the primary key via row_identifier to properly track and update records over time.
- Review column-level value distributions and top frequencies using cached column statistics.
- Verify dataset update frequencies and row modification timestamps to determine refresh schedules.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofchicago/dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "v6vf-nfxy"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | Yes | 4x4 id (for example `v6vf-nfxy`) or a portal URL containing it: https://data.cityofchicago.org/d/<id>, .../<Category>/<Name>/<id>, .../resource/<id>.json. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://data.cityofchicago.org/resource/v6vf-nfxy.json",
  "asset_type": "dataset",
  "attribution": "City of Chicago",
  "attribution_link": "https://chicago.gov",
  "category": "Service Requests",
  "column_count": 45,
  "columns": [
    {
      "cached": {
        "cardinality": 15177509,
        "count": 15177509,
        "non_null_count": 15177509,
        "null_count": 0,
        "top": [
          {
            "count": 1,
            "value": "SR18-00011712"
          }
        ]
      },
      "datatype": "text",
      "description": "",
      "field_name": "sr_number",
      "name": "SR_NUMBER",
      "position": 1,
      "render_type": "text"
    }
  ],
  "created_at": "2018-12-13T19:44:32Z",
  "custom_fields": {
    "Metadata": {
      "Changes and Other Historical Information Useful to Understanding This Dataset": "https://www.google.com/search?q=site:data.cityofchicago.org/stories+\"Related+dataset+ID+s\"+\"v6vf-nfxy\"",
      "Data Owner": "City of Chicago",
      "Frequency": "Data are updated multiple times per day",
      "Time Period": "12/18/2018 to present, plus some records "
    }
  },
  "data_owner": "City of Chicago",
  "description": "311 Service Requests received by the City of Chicago. This dataset includes requests created after the launch of the new 311 system on 12/18/2018 and some re...",
  "display_type": "table",
  "download_count": 28847,
  "id": "v6vf-nfxy",
  "license": {
    "id": "SEE_TERMS_OF_USE",
    "name": "See Terms of Use",
    "terms_link": null
  },
  "metadata_url": "https://data.cityofchicago.org/api/views/v6vf-nfxy.json",
  "name": "311 Service Requests",
  "observed_at_ms": 1798473435061,
  "provenance": "official",
  "publication_date": "2023-08-17T22:59:06Z",
  "row_identifier": "sr_number",
  "rows_updated_at": "2026-12-28T15:22:22Z",
  "source_url": "https://data.cityofchicago.org/d/v6vf-nfxy",
  "tags": [
    "service requests"
  ],
  "time_period": "12/18/2018 to present, plus some records",
  "update_frequency": "Data are updated multiple times per day",
  "view_count": 138937,
  "view_last_modified": "2026-06-15T21:48:24Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique 4x4 alphanumeric identifier for the dataset on the portal. |
| `row_identifier` | The field name acting as the unique primary key for rows in this dataset. |
| `rows_updated_at` | ISO 8601 timestamp indicating when the dataset's rows were last updated or modified. |
| `columns[].field_name` | The lowercase snake_case SoQL field name used to query and filter values in data endpoints. |
| `columns[].datatype` | The data portal system type for the column, such as text, number, calendar_date, or point. |
| `columns[].cached.cardinality` | The estimated number of distinct non-null values present in the column across the dataset. |
| `columns[].cached.top[].value` | A sample high-frequency value recorded in the cached column statistics. |
| `api_url` | The direct SODA API endpoint URL for querying the dataset's records in JSON format. |

### Notes

- Accepts either a standard 4x4 identifier (such as `v6vf-nfxy`) or any full data.cityofchicago.org dataset URL; invalid or unrecognized IDs return a not found response.
- Always retrieve column names from `columns[].field_name` rather than `columns[].name`, as SoQL queries in [data-cityofchicago/rows](rows.md) require the lower snake_case identifiers.
- Dataset metrics such as `download_count`, `view_count`, and column value distributions are cached and may lag real-time query counts.
- Data comes from Chicago Data Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofchicago/dataset.json`](../../../catalog/models/data-cityofchicago/dataset.json) · Store page: https://www.sandbase.ai/model/data-cityofchicago/dataset
