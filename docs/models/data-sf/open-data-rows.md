# DataSF open data portal Open Data Rows API: pricing, parameters and code examples

`data-sf/open-data-rows` · data API · DataSF open data portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/datasf-open-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-sf%2Fopen-data-rows#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Any question that needs actual records from a DataSF dataset.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fopen-data-rows#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fopen-data-rows#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-sf/open-data-rows", "dataset_id": "3i4a-hu95"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-sf/open-data-rows', {'dataset_id': '3i4a-hu95'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-sf/open-data-rows", {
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
	result, err := c.Run(ctx, "data-sf/open-data-rows", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-sf/open-data-rows` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | SoQL $q full-text search across all text columns.  |
| `group` | string |  | SoQL $group; pair with aggregates in `select`.  |
| `limit` | number |  | Rows per page. The portal caps a request at 50000; wide datasets with geometry should use far less.  |
| `order` | string |  | SoQL $order, for example `filed_date DESC` or `count(*) DESC`. Default `:id` when no `group` is given.  |
| `where` | string |  | SoQL $where, for example `zoning_sim like 'RH-1%'`, `filed_date between '2026-09-01T00:00:00' and '2026-09-02T00:00:00'`, `intersects(the_geom,'POINT(-122.3966 37.7897)')`, `within_circle(point,37.7897,-122.3966,50)`.  |
| `cursor` | string |  | Row offset to start from: the `next_cursor` of the previous page. Pattern: ^[0-9]{1,12}$.  |
| `select` | string |  | SoQL $select, for example `zoning_sim,districtna` or `zoning_sim,count(*)`. Default: all columns.  |
| `filters` | object |  | Bare equality filters sent as `field=value` query parameters (for example {"blklot": "3720009"}); keys must be column field names, values strings.  |
| `dataset_id` | string | yes | 4x4 id (for example `3i4a-hu95`) or a data.sf.gov / data.sfgov.org URL containing it.  |

## Details

Queries and retrieves record rows from any DataSF dataset via SODA 2.1 SoQL expressions. It requires a 4x4 dataset identifier and accepts optional filtering, sorting, grouping, and spatial query parameters. Results return published data rows alongside column metadata and pagination cursors.

### Use cases

- Retrieve zoning district records matching a specific neighborhood code.
- Execute spatial bounding box or circle radius queries on datasets containing geographical coordinates.
- Perform aggregate calculations like record counts grouped by category across dataset columns.
- Page through large city datasets in batches of up to 50,000 records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-sf/open-data-rows" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "3i4a-hu95"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Row offset to start from: the `next_cursor` of the previous page. Pattern: ^[0-9]{1,12}$. |
| `dataset_id` | string | Yes | 4x4 id (for example `3i4a-hu95`) or a data.sf.gov / data.sfgov.org URL containing it. |
| `filters` | object | No | Bare equality filters sent as `field=value` query parameters (for example {"blklot": "3720009"}); keys must be column field names, values strings. |
| `group` | string | No | SoQL $group; pair with aggregates in `select`. |
| `limit` | number | No | Rows per page. The portal caps a request at 50000; wide datasets with geometry should use far less. |
| `order` | string | No | SoQL $order, for example `filed_date DESC` or `count(*) DESC`. Default `:id` when no `group` is given. |
| `q` | string | No | SoQL $q full-text search across all text columns. |
| `select` | string | No | SoQL $select, for example `zoning_sim,districtna` or `zoning_sim,count(*)`. Default: all columns. |
| `where` | string | No | SoQL $where, for example `zoning_sim like 'RH-1%'`, `filed_date between '2026-09-01T00:00:00' and '2026-09-02T00:00:00'`, `intersects(the_geom,'POINT(-122.3966 37.7897)')`, `within_circle(point,37.7897,-122.3966,50)`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "columns": [
    {
      "datatype": "multipolygon",
      "field_name": "the_geom"
    }
  ],
  "count": 100,
  "data_last_modified": "Mon, 28 Dec 2026 12:03:33 GMT",
  "dataset_id": "3i4a-hu95",
  "limit": 100,
  "next_cursor": "100",
  "observed_at_ms": 1798473381798,
  "offset": 0,
  "rows": [
    {
      "codesectio": "752",
      "districtna": "MODERATE SCALE NEIGHBORHOOD COMMERCIAL TRANSIT DISTRICT",
      "gen": "Mixed Use",
      "the_geom": {
        "coordinates": [
          [
            [
              [
                -122.42288118674028
              ]
            ]
          ]
        ],
        "type": "MultiPolygon"
      },
      "url": "https://codelibrary.amlegal.com/codes/san_francisco/latest/sf_planning/0-0-0-25360#rid-0-0-0-57664",
      "zoning": "NCT-3",
      "zoning_sim": "NCT-3"
    }
  ],
  "source_url": "https://data.sf.gov/resource/3i4a-hu95.json?%24order=%3Aid&%24limit=100"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset_id` | The 4x4 alphanumeric identifier of the queried DataSF dataset. |
| `count` | The number of rows returned in the current response page. |
| `data_last_modified` | HTTP date string showing when the dataset was last updated on the portal. |
| `columns[].field_name` | The column field identifier as defined in the source dataset schema. |
| `columns[].datatype` | The Socrata data type for the column, such as text, number, or multipolygon. |
| `rows[]` | Array of record objects returned as published, with numbers and dates as strings and geometry as GeoJSON. |
| `next_cursor` | String offset identifier to pass into the cursor parameter for fetching the next page. |
| `source_url` | The generated SODA endpoint URL including encoded query parameters used to fetch the data. |

### Notes

- To discover available 4x4 identifiers and column names before querying, use [data-sf/open-data-datasets](open-data-datasets.md) and [data-sf/open-data-dataset](open-data-dataset.md).
- Pagination is handled via limit (default 100, max 50,000) and cursor, which takes the next_cursor offset string from the previous response.
- When order is omitted and no group clause is present, records default to sorting by the internal :id column to ensure stable pagination.
- Check dataset dimensions prior to deep pagination by querying [data-sf/open-data-row-count](open-data-row-count.md).
- Data comes from DataSF open data portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-sf/open-data-rows.json`](../../../catalog/models/data-sf/open-data-rows.json) · Store page: https://www.sandbase.ai/model/data-sf/open-data-rows
