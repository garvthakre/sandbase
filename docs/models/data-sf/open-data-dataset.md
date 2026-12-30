# DataSF open data portal Open Data Dataset API: pricing, parameters and code examples

`data-sf/open-data-dataset` · data API · DataSF open data portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/datasf-open-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-sf%2Fopen-data-dataset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before `rows`: column field names and datatypes must come from here, not be guessed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fopen-data-dataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fopen-data-dataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-sf/open-data-dataset", "dataset_id": "3i4a-hu95"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-sf/open-data-dataset', {'dataset_id': '3i4a-hu95'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-sf/open-data-dataset", {
  "dataset_id": "3i4a-hu95"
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
	result, err := c.Run(ctx, "data-sf/open-data-dataset", sandbase.Params{
		"dataset_id": "3i4a-hu95",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-sf/open-data-dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset_id` | string | yes | 4x4 id (for example `3i4a-hu95`) or a portal URL containing it: https://data.sf.gov/d/<id>, .../<Category>/<Name>/<id>, .../resource/<id>.json (data.sfgov.org accepted).  |

## Details

This API retrieves metadata, schema definitions, and column statistics for a specific DataSF dataset. It requires a 4x4 dataset identifier or a supported DataSF portal URL. Use it to inspect exact SoQL field names, data types, and update frequencies before querying actual records.

### Use cases

- Look up valid SoQL column names and data types prior to executing filtered queries.
- Check cached value distributions and cardinality to identify valid filter parameters.
- Verify data freshness using row update timestamps and scheduled publishing frequencies.
- Inspect licensing terms, attribution requirements, and source department details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-sf/open-data-dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "3i4a-hu95"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | Yes | 4x4 id (for example `3i4a-hu95`) or a portal URL containing it: https://data.sf.gov/d/<id>, .../<Category>/<Name>/<id>, .../resource/<id>.json (data.sfgov.org accepted). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://data.sf.gov/resource/3i4a-hu95.json",
  "asset_type": "dataset",
  "attribution": "City and County of San Francisco Planning Department",
  "attribution_link": "https://sfplanning.org/zoning",
  "category": "Geographic Locations and Boundaries",
  "column_count": 7,
  "columns": [
    {
      "cached": null,
      "datatype": "multipolygon",
      "description": "the_geom",
      "field_name": "the_geom",
      "name": "the_geom",
      "position": 1,
      "render_type": "multipolygon"
    }
  ],
  "created_at": "2019-12-26T19:04:34Z",
  "custom_fields": {
    "Department Metrics": {
      "Publishing Department": "Planning"
    },
    "Geospatial API Pre-release": {
      "Enabled": "true"
    },
    "Internal Management": {
      "Inventory ID": "CPC-0009"
    },
    "Publishing Details": {
      "Data change frequency": "Quarterly",
      "Geographic unit": "",
      "Program link": "",
      "Publishing frequency": "Quarterly"
    }
  },
  "description": "The Zoning Districts are a component of the Zoning Map which in turn is a key component of the San Francisco Planning Code. More information can be found her...",
  "display_type": "table",
  "download_count": 3827,
  "id": "3i4a-hu95",
  "license": {
    "id": "PDDL",
    "name": "Open Data Commons Public Domain Dedication and License",
    "terms_link": "http://opendatacommons.org/licenses/pddl/1.0/"
  },
  "metadata_url": "https://data.sf.gov/api/views/3i4a-hu95.json",
  "name": "Zoning Map - Zoning Districts",
  "observed_at_ms": 1798473379397,
  "provenance": "official",
  "publication_date": "2019-12-26T19:07:58Z",
  "publishing_department": "Planning",
  "publishing_frequency": "Quarterly",
  "rows_updated_at": "2026-12-28T12:03:59Z",
  "source_url": "https://data.sf.gov/d/3i4a-hu95",
  "tags": [
    "planning"
  ],
  "view_count": 20357,
  "view_last_modified": "2026-12-28T12:03:32Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The 4x4 alphanumeric identifier of the dataset. |
| `api_url` | The direct SODA API endpoint URL used to query raw rows from this dataset. |
| `columns[].field_name` | The API column identifier used in queries, which may differ from the display name or be truncated. |
| `columns[].datatype` | The storage data type of the column, such as text, number, or multipolygon. |
| `columns[].cached.cardinality` | The number of distinct values recorded for the column. |
| `columns[].cached.top[]` | A list of the most frequent values for the column along with their occurrence counts. |
| `publishing_frequency` | The scheduled interval at which the publishing department updates the dataset. |
| `rows_updated_at` | An ISO 8601 UTC timestamp indicating when the underlying rows were last modified. |
| `license.name` | The formal name of the data license applied to the dataset. |

### Notes

- Accepts either a 4x4 identifier (such as `3i4a-hu95`) or full data.sf.gov/data.sfgov.org portal URLs.
- Always inspect `columns[].field_name` before fetching data with [data-sf/open-data-rows](open-data-rows.md), as API field names can differ from display names.
- If the provided dataset identifier does not exist or is unrecognized, the request returns a not_found error.
- Data comes from DataSF open data portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-sf/open-data-dataset.json`](../../../catalog/models/data-sf/open-data-dataset.json) · Store page: https://www.sandbase.ai/model/data-sf/open-data-dataset
