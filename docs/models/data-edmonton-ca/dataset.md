# City of Edmonton Open Data Dataset API: pricing, parameters and code examples

`data-edmonton-ca/dataset` · data API · City of Edmonton Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-edmonton-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-edmonton-ca%2Fdataset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before `rows`: column field names and datatypes must come from here, not be guessed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Fdataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Fdataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-edmonton-ca/dataset", "dataset_id": "24uj-dj8v"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-edmonton-ca/dataset', {'dataset_id': '24uj-dj8v'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-edmonton-ca/dataset", {
  "dataset_id": "24uj-dj8v"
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
	result, err := c.Run(ctx, "data-edmonton-ca/dataset", sandbase.Params{
		"dataset_id": "24uj-dj8v",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-edmonton-ca/dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset_id` | string | yes | 4x4 id (for example `24uj-dj8v`) or a portal URL containing it: https://data.edmonton.ca/d/<id>, .../<Category>/<Name>/<id>, .../resource/<id>.json.  |

## Details

This API retrieves complete dataset metadata and column definitions for a single Edmonton Open Data asset. It requires either a 4x4 dataset identifier or a full Edmonton Open Data portal URL. Returned information includes field names, data types, value statistics, custom metadata, and direct endpoint URLs.

### Use cases

- Inspect column field names and data types before executing queries against the dataset.
- Check cached column statistics like cardinality, null counts, and frequent values to understand data coverage.
- Track dataset update intervals, row modification timestamps, and licensing terms for automated pipelines.
- Resolve full SODA resource and documentation URLs from a 4x4 dataset identifier.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-edmonton-ca/dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "24uj-dj8v"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | Yes | 4x4 id (for example `24uj-dj8v`) or a portal URL containing it: https://data.edmonton.ca/d/<id>, .../<Category>/<Name>/<id>, .../resource/<id>.json. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://data.edmonton.ca/resource/24uj-dj8v.json",
  "asset_type": "dataset",
  "attribution": "City of Edmonton",
  "attribution_link": null,
  "category": "Urban Planning & Economy",
  "column_count": 34,
  "columns": [
    {
      "cached": {
        "cardinality": 250447,
        "count": 250447,
        "non_null_count": 250447,
        "null_count": 0,
        "top": [
          {
            "count": 1,
            "value": "0-100001670"
          }
        ]
      },
      "datatype": "text",
      "description": "I system generated ID used to identify a particular row of data.",
      "field_name": "row_id",
      "name": "Row ID",
      "position": 1,
      "render_type": "text"
    }
  ],
  "created_at": "2014-06-30T20:10:32Z",
  "custom_fields": {
    "General Information": {
      "Primary Dataset or View": "Primary",
      "Purpose": "To provide a list of issued building permits"
    },
    "Quality Indicators": {
      "Duplicates Removed": "Yes",
      "Verified for Accuracy": "Yes"
    },
    "Spatial": {
      "Coordinate System": "LL-WGS84",
      "Datum": "NAD 83"
    },
    "Time Frame": {
      "Automated or Manual": "Automated",
      "Period of Coverage": "January 1, 2009 to present",
      "Update Frequency": "Daily"
    }
  },
  "description": "List of issued building permits from the City of Edmonton - Urban Planning & Economy Department for the public to do construction or maintenance on a structu...",
  "display_type": "table",
  "download_count": 65097,
  "id": "24uj-dj8v",
  "license": {
    "id": "SEE_TERMS_OF_USE",
    "name": "See Terms of Use",
    "terms_link": null
  },
  "metadata_url": "https://data.edmonton.ca/api/views/24uj-dj8v.json",
  "name": "General Building Permits",
  "observed_at_ms": 1798473805101,
  "provenance": "official",
  "publication_date": "2026-05-19T15:03:51Z",
  "publishing_department": null,
  "publishing_frequency": null,
  "rows_updated_at": "2026-12-28T10:20:32Z",
  "source_url": "https://data.edmonton.ca/d/24uj-dj8v",
  "tags": [
    "building permits"
  ],
  "view_count": 221892,
  "view_last_modified": "2026-12-28T10:09:48Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique 4x4 alphanumeric identifier for the dataset. |
| `api_url` | The direct SODA API endpoint URL for querying the dataset's rows. |
| `source_url` | The web portal URL for the dataset landing page. |
| `column_count` | The total number of columns available in the dataset. |
| `columns[].field_name` | The technical SoQL column identifier used for querying data, which may differ from the display name. |
| `columns[].datatype` | The underlying data type for the column, such as text, number, calendar_date, or point. |
| `columns[].cached.count` | The total number of scanned row entries recorded for the column. |
| `columns[].cached.null_count` | The count of empty or null entries within the column. |
| `rows_updated_at` | The ISO 8601 UTC timestamp indicating when the underlying rows were last modified. |
| `custom_fields` | An object containing administrative, spatial, and update cadence metadata provided by the publishing team. |

### Notes

- The `dataset_id` parameter accepts a bare 4x4 ID (such as `24uj-dj8v`) or full portal URLs from `data.edmonton.ca`.
- Use the resolved `columns[].field_name` values when writing queries for [data-edmonton-ca/rows](rows.md), as display names may differ or be truncated.
- Invalid or missing identifiers return a not found error.
- Data comes from City of Edmonton Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-edmonton-ca/dataset.json`](../../../catalog/models/data-edmonton-ca/dataset.json) · Store page: https://www.sandbase.ai/model/data-edmonton-ca/dataset
