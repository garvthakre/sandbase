# Chicago Data Portal Rows API: pricing, parameters and code examples

`data-cityofchicago/rows` · data API · Chicago Data Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chicago-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofchicago%2Frows#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Any question that needs actual records from a Chicago Data Portal dataset.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofchicago%2Frows#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofchicago%2Frows#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofchicago/rows", "dataset_id": "v6vf-nfxy"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofchicago/rows', {'dataset_id': 'v6vf-nfxy'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofchicago/rows", {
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
	result, err := c.Run(ctx, "data-cityofchicago/rows", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-cityofchicago/rows` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | SoQL $q full-text search across all text columns.  |
| `group` | string |  | SoQL $group; pair with aggregates in `select`.  |
| `limit` | number |  | Rows per page. The portal caps a request at 50000; wide datasets with geometry should use far less.  |
| `order` | string |  | SoQL $order, for example `created_date DESC` or `n DESC` for an aliased aggregate. Default `:id` when no `group` is given.  |
| `where` | string |  | SoQL $where, for example `status='Open' AND sr_type='Pothole in Street Complaint'`, `created_date between '2026-09-01T00:00:00' and '2026-09-02T00:00:00'`, `within_circle(location,41.8781,-87.6298,500)`. Timestamps are…  |
| `cursor` | string |  | Row offset to start from: the `next_cursor` of the previous page. Pattern: ^[0-9]{1,12}$.  |
| `select` | string |  | SoQL $select, for example `sr_number,sr_type,status,created_date` or `sr_type,count(*) as n`. Default: all columns.  |
| `filters` | object |  | Bare equality filters sent as `field=value` query parameters (for example {"sr_number": "SR26-01969475"}); keys must be column field names, values strings.  |
| `dataset_id` | string | yes | 4x4 id (for example `v6vf-nfxy`) or a data.cityofchicago.org URL containing it.  |

## Details

This endpoint queries and returns raw records from any Chicago Data Portal dataset using SODA 2.1 and SoQL query parameters. It requires a 4x4 dataset identifier or portal URL, and accepts optional parameters for filtering, column selection, aggregation, ordering, and pagination. Numbers and dates are returned as strings, and spatial fields are formatted as GeoJSON.

### Use cases

- Retrieve the latest 311 service request records with filtering on status and department.
- Perform geographic radius searches for municipal incidents around a specific latitude and longitude.
- Aggregate and count occurrences of specific complaint types grouped by category using SoQL expressions.
- Page through complete tabular records using cursor offsets for local database syncing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofchicago/rows" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "v6vf-nfxy"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Row offset to start from: the `next_cursor` of the previous page. Pattern: ^[0-9]{1,12}$. |
| `dataset_id` | string | Yes | 4x4 id (for example `v6vf-nfxy`) or a data.cityofchicago.org URL containing it. |
| `filters` | object | No | Bare equality filters sent as `field=value` query parameters (for example {"sr_number": "SR26-01969475"}); keys must be column field names, values strings. |
| `group` | string | No | SoQL $group; pair with aggregates in `select`. |
| `limit` | number | No | Rows per page. The portal caps a request at 50000; wide datasets with geometry should use far less. |
| `order` | string | No | SoQL $order, for example `created_date DESC` or `n DESC` for an aliased aggregate. Default `:id` when no `group` is given. |
| `q` | string | No | SoQL $q full-text search across all text columns. |
| `select` | string | No | SoQL $select, for example `sr_number,sr_type,status,created_date` or `sr_type,count(*) as n`. Default: all columns. |
| `where` | string | No | SoQL $where, for example `status='Open' AND sr_type='Pothole in Street Complaint'`, `created_date between '2026-09-01T00:00:00' and '2026-09-02T00:00:00'`, `within_circle(location,41.8781,-87.6298,500)`. Timestamps are Chicago local time without offset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "columns": [
    {
      "datatype": "text",
      "field_name": "sr_number"
    }
  ],
  "count": 100,
  "data_last_modified": "Mon, 28 Dec 2026 15:22:24 GMT",
  "dataset_id": "v6vf-nfxy",
  "limit": 100,
  "next_cursor": "100",
  "observed_at_ms": 1798473436894,
  "offset": 0,
  "rows": [
    {
      "closed_date": "2020-01-07T07:51:40.000",
      "community_area": "69",
      "created_date": "2020-01-05T18:26:12.000",
      "created_day_of_week": "1",
      "created_department": "311 City Services",
      "created_hour": "18",
      "created_month": "1",
      "duplicate": true,
      "electricity_grid": "Q040",
      "last_modified_date": "2020-01-07T07:51:40.000",
      "latitude": "41.754682788774886",
      "legacy_record": false,
      "location": {
        "latitude": "41.754682788774886",
        "longitude": "-87.61507959138466"
      },
      "longitude": "-87.61507959138466",
      "origin": "Phone Call",
      "owner_department": "CDOT - Department of Transportation",
      "parent_sr_number": "SR18-00252472",
      "police_beat": "0623",
      "police_district": "06",
      "police_sector": "2",
      "precinct": "35",
      "sr_number": "SR20-03261443",
      "sr_short_code": "SFD",
      "sr_type": "Street Light Out Complaint",
      "status": "Completed",
      "street_address": "7700 S DR MARTIN LUTHER KING JR DR",
      "street_direction": "S",
      "street_name": "DR MARTIN LUTHER KING JR",
      "street_number": "7700",
      "street_type": "DR",
      "ward": "6",
      "x_coordinate": "1180230.753605",
      "y_coordinate": "1854012.580523",
      "zip_code": "60619"
    }
  ],
  "source_url": "https://data.cityofchicago.org/resource/v6vf-nfxy.json?%24order=%3Aid&%24limit=100"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset_id` | The 4x4 alphanumeric identifier of the queried Chicago portal dataset. |
| `count` | The number of row records returned in the current response page. |
| `limit` | The requested or applied maximum row limit for the current page. |
| `offset` | The starting row index of the current page. |
| `next_cursor` | The cursor offset value to pass into subsequent requests to retrieve the next page of results. |
| `data_last_modified` | The timestamp string indicating when the source dataset was last updated on the portal. |
| `columns[].field_name` | The technical column name as defined in the dataset schema. |
| `columns[].datatype` | The Socrata column data type, such as text, number, or calendar_date. |
| `rows[].sr_number` | The unique tracking identifier assigned to a municipal service request. |
| `rows[].location.latitude` | The decimal latitude coordinate of the record location represented as a string. |

### Notes

- Page through datasets using `cursor` with the `next_cursor` value from the previous response, with `limit` capped at 50,000 rows.
- When `order` and `group` are omitted, results are automatically ordered by the internal row ID `:id` to ensure stable pagination.
- Filter queries can use SoQL clauses (`select`, `where`, `group`, `order`, `q`) or simple key-value matching via `filters`; find valid columns first using [data-cityofchicago/dataset](dataset.md).
- To check dataset size before paginating large queries, check total records with [data-cityofchicago/row-count](row-count.md).
- Data comes from Chicago Data Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofchicago/rows.json`](../../../catalog/models/data-cityofchicago/rows.json) · Store page: https://www.sandbase.ai/model/data-cityofchicago/rows
