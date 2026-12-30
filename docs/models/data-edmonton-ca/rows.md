# City of Edmonton Open Data Rows API: pricing, parameters and code examples

`data-edmonton-ca/rows` · data API · City of Edmonton Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-edmonton-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-edmonton-ca%2Frows#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Any question that needs actual records from a Edmonton Open Data dataset.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Frows#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Frows#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-edmonton-ca/rows", "dataset_id": "24uj-dj8v"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-edmonton-ca/rows', {'dataset_id': '24uj-dj8v'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-edmonton-ca/rows", {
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
	result, err := c.Run(ctx, "data-edmonton-ca/rows", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-edmonton-ca/rows` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | SoQL $q full-text search across all text columns.  |
| `group` | string |  | SoQL $group; pair with aggregates in `select`.  |
| `limit` | number |  | Rows per page. The portal caps a request at 50000; wide datasets with geometry should use far less.  |
| `order` | string |  | SoQL $order, for example `issue_date DESC` or `count(*) DESC`. Default `:id` when no `group` is given.  |
| `where` | string |  | SoQL $where, for example `address like '%86 STREET NW'`, `issue_date between '2026-09-01T00:00:00' and '2026-09-30T23:59:59'`, `within_circle(geometry_point,53.5449,-113.4885,200)`.  |
| `cursor` | string |  | Row offset to start from: the `next_cursor` of the previous page. Pattern: ^[0-9]{1,12}$.  |
| `select` | string |  | SoQL $select, for example `address,construction_value` or `job_category,count(*)`. Default: all columns.  |
| `filters` | object |  | Bare equality filters sent as `field=value` query parameters (for example {"job_category": "Commercial Final"}); keys must be column field names, values strings.  |
| `dataset_id` | string | yes | 4x4 id (for example `24uj-dj8v`) or a data.edmonton.ca URL containing it.  |

## Details

Queries raw records from any City of Edmonton Open Data dataset using Socrata Query Language (SoQL). Requests require a 4x4 dataset identifier and support custom filtering, column selection, text searches, aggregations, and spatial predicates. The response returns an array of matching rows along with metadata describing the field types and pagination state.

### Use cases

- Retrieve historical building permit records within a specific Edmonton neighbourhood.
- Perform spatial radius searches around geographic coordinates using geospatial functions like within_circle.
- Calculate aggregated metrics such as permit counts grouped by construction work type.
- Full-text search dataset records for specific commercial business names or project descriptions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-edmonton-ca/rows" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "24uj-dj8v"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Row offset to start from: the `next_cursor` of the previous page. Pattern: ^[0-9]{1,12}$. |
| `dataset_id` | string | Yes | 4x4 id (for example `24uj-dj8v`) or a data.edmonton.ca URL containing it. |
| `filters` | object | No | Bare equality filters sent as `field=value` query parameters (for example {"job_category": "Commercial Final"}); keys must be column field names, values strings. |
| `group` | string | No | SoQL $group; pair with aggregates in `select`. |
| `limit` | number | No | Rows per page. The portal caps a request at 50000; wide datasets with geometry should use far less. |
| `order` | string | No | SoQL $order, for example `issue_date DESC` or `count(*) DESC`. Default `:id` when no `group` is given. |
| `q` | string | No | SoQL $q full-text search across all text columns. |
| `select` | string | No | SoQL $select, for example `address,construction_value` or `job_category,count(*)`. Default: all columns. |
| `where` | string | No | SoQL $where, for example `address like '%86 STREET NW'`, `issue_date between '2026-09-01T00:00:00' and '2026-09-30T23:59:59'`, `within_circle(geometry_point,53.5449,-113.4885,200)`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "columns": [
    {
      "datatype": "text",
      "field_name": "row_id"
    }
  ],
  "count": 100,
  "data_last_modified": "Mon, 28 Dec 2026 10:21:46 GMT",
  "dataset_id": "24uj-dj8v",
  "limit": 100,
  "next_cursor": "100",
  "observed_at_ms": 1798473807870,
  "offset": 0,
  "rows": [
    {
      "address": "128, 1 - KINGSWAY GARDEN MALL NW",
      "building_type": "Malls, Office/Retail (512)",
      "construction_value": "340000",
      "count": "1",
      "floor_area": "3400",
      "issue_date": "2009-03-23T00:00:00.000",
      "job_category": "Commercial Final",
      "job_description": "To construct interior alterations to a general retail, cru 128,  \"Aritzia\", Kingsway Garden Mall.",
      "legal_description": "Plan 1620578 Blk 7 Lot 277",
      "month_number": "3",
      "neighbourhood": "SPRUCE AVENUE",
      "neighbourhood_numberr": "1230",
      "permit_date": "2009-03-23T00:00:00.000",
      "row_id": "0-84781494",
      "units_added": "0",
      "work_type": "(03) Interior Alterations",
      "year": "2009"
    }
  ],
  "source_url": "https://data.edmonton.ca/resource/24uj-dj8v.json?%24order=%3Aid&%24limit=100"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset_id` | The 4x4 identifier of the queried Edmonton Open Data dataset. |
| `count` | The number of records returned in the current page. |
| `limit` | The maximum number of rows requested per page, capped at 50,000. |
| `offset` | The starting row index for the current page. |
| `next_cursor` | The row offset string to pass into cursor to retrieve the subsequent page of records. |
| `data_last_modified` | Timestamp indicating when the underlying dataset was last updated on the portal, in HTTP-date format. |
| `columns[].field_name` | The programmatic column name as defined in the dataset schema. |
| `columns[].datatype` | The Socrata data type for the column, such as text, number, or floating_timestamp. |
| `rows[]` | An object representing a single dataset record, where numeric and date values are formatted as strings and spatial fields return as GeoJSON. |
| `source_url` | The fully formed SODA 2.1 endpoint URL used to retrieve the data. |

### Notes

- Find valid 4x4 dataset identifiers using [data-edmonton-ca/datasets](datasets.md) and inspect available column names with [data-edmonton-ca/dataset](dataset.md).
- To size results before querying, check the total matching volume with [data-edmonton-ca/row-count](row-count.md).
- Pagination is handled using `cursor` (representing the row offset) and `limit`; when `order` and `group` are omitted, records are sorted by internal row ID `:id` for page stability.
- An invalid SoQL query or non-existent column name returns an `invalid_input` error containing the portal's diagnostic message, while empty search results return a successful response with a `count` of 0.
- Data comes from City of Edmonton Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-edmonton-ca/rows.json`](../../../catalog/models/data-edmonton-ca/rows.json) · Store page: https://www.sandbase.ai/model/data-edmonton-ca/rows
