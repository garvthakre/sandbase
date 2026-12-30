# New York State Open Data (data.ny.gov) Get Dataset API: pricing, parameters and code examples

`ny-gov/get-dataset` · data API · New York State Open Data (data.ny.gov) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/new-york-state-open-data-data-ny-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ny-gov%2Fget-dataset#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Inspecting column field names, data types, attribution, and change timestamps before querying rows.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ny-gov%2Fget-dataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ny-gov%2Fget-dataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ny-gov/get-dataset", "id": "kwxv-fwze"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ny-gov/get-dataset', {'id': 'kwxv-fwze'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ny-gov/get-dataset", {
  "id": "kwxv-fwze"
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
	result, err := c.Run(ctx, "ny-gov/get-dataset", sandbase.Params{
		"id": "kwxv-fwze",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ny-gov/get-dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Socrata 4x4 dataset ID (e.g. kwxv-fwze) or data.ny.gov URL.  |

## Details

This API returns the full metadata and column schema for a specified New York State Open Data dataset. It requires a single `id` parameter containing either an 8-character Socrata 4x4 identifier or a full data.ny.gov URL. The response details table columns, data types, attribution, update timestamps, and resource URLs.

### Use cases

- Inspect column names and data types before executing SQL-like queries on table rows.
- Check when a dataset was last modified by inspecting the Unix epoch update timestamp.
- Extract dataset descriptions, categories, and tags to populate an internal data catalog.
- Locate the direct API resource URL for downstream data extraction pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ny-gov/get-dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "kwxv-fwze"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Socrata 4x4 dataset ID (e.g. kwxv-fwze) or data.ny.gov URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://data.ny.gov/resource/kwxv-fwze.json",
  "attribution": "New York State Gaming Commission",
  "category": "Government & Finance",
  "columns": [
    {
      "data_type": "calendar_date",
      "description": "Draw date",
      "field_name": "draw_date",
      "name": "Draw Date"
    }
  ],
  "description": "Go to http://on.ny.gov/1xRIvPz on the New York Lottery website for past Cash 4 Life results and payouts.",
  "download_count": 284770,
  "id": "kwxv-fwze",
  "license": null,
  "name": "Lottery Cash 4 Life Winning Numbers: 2014 - 2026 (Retired Game)",
  "rows_updated_at": 1790792791,
  "source_url": "https://data.ny.gov/api/views/kwxv-fwze.json",
  "tags": [
    "cash 4 life"
  ],
  "url": "https://data.ny.gov/d/kwxv-fwze"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The 4x4 alphanumeric Socrata identifier for the dataset. |
| `name` | The formal display title of the dataset. |
| `category` | The primary subject category assigned to the dataset. |
| `columns[].field_name` | The machine-readable column identifier used for filtering and querying rows. |
| `columns[].data_type` | The data format for the column, such as text or calendar_date. |
| `columns[].description` | A brief explanation of what the specific column represents. |
| `rows_updated_at` | The timestamp indicating when the dataset rows were last modified, expressed as seconds since the Unix epoch. |
| `download_count` | The cumulative number of times the dataset has been downloaded. |
| `api_url` | The direct HTTPS endpoint for retrieving dataset rows in JSON format. |
| `tags[]` | Descriptive keyword tags associated with the dataset. |

### Notes

- The `id` parameter accepts both standard 4x4 IDs (such as `kwxv-fwze`) and complete `data.ny.gov` dataset URLs.
- Use the values in `columns[].field_name` to construct select, where, and group-by clauses when querying data via [ny-gov/query-dataset](query-dataset.md).
- To find 4x4 IDs for relevant topics before calling this endpoint, search the catalog with [ny-gov/search-datasets](search-datasets.md).
- Data comes from New York State Open Data (data.ny.gov) and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ny-gov/get-dataset.json`](../../../catalog/models/ny-gov/get-dataset.json) · Store page: https://www.sandbase.ai/model/ny-gov/get-dataset
