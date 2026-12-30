# FCC Open Data Rows API: pricing, parameters and code examples

`fcc/open-data-rows` · data API · FCC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fcc%2Fopen-data-rows#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull records from an FCC dataset such as consumer complaints (`3xyp-aqkj`) filtered and ordered with SoQL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fopen-data-rows#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fopen-data-rows#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fcc/open-data-rows", "dataset_id": "3xyp-aqkj"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fcc/open-data-rows', {'dataset_id': '3xyp-aqkj'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fcc/open-data-rows", {
  "dataset_id": "3xyp-aqkj"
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
	result, err := c.Run(ctx, "fcc/open-data-rows", sandbase.Params{
		"dataset_id": "3xyp-aqkj",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fcc/open-data-rows` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `order` | string |  | SoQL `$order`, e.g. `ticket_created DESC`.  |
| `where` | string |  | SoQL `$where`, e.g. `state = 'AZ'`.  |
| `offset` | number |  | Offset.  |
| `select` | string |  | SoQL `$select`, e.g. `id, state, issue`.  |
| `dataset_id` | string | yes | Socrata 4x4 dataset id, e.g. `3xyp-aqkj`. Pattern: ^[a-z0-9]{4}-[a-z0-9]{4}$.  |

## Details

This API retrieves tabular records from a specific FCC open dataset using Socrata Open Data API (SODA) queries. It requires a 4x4 dataset identifier and supports standard SoQL clauses to select columns, filter values, order rows, and paginate results.

### Use cases

- Query consumer complaint records filtered by specific states or issue types.
- Track telemarketing and robocall caller IDs reported to the FCC over a specific date range.
- Export geographical coordinates of broadband or broadcast service complaints for mapping.
- Monitor newly submitted public complaints by sorting records descending by creation timestamp.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fcc/open-data-rows" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "3xyp-aqkj"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | Yes | Socrata 4x4 dataset id, e.g. `3xyp-aqkj`. Pattern: ^[a-z0-9]{4}-[a-z0-9]{4}$. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `order` | string | No | SoQL `$order`, e.g. `ticket_created DESC`. |
| `select` | string | No | SoQL `$select`, e.g. `id, state, issue`. |
| `where` | string | No | SoQL `$where`, e.g. `state = 'AZ'`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dataset_id": "3xyp-aqkj",
  "dataset_url": "https://opendata.fcc.gov/d/3xyp-aqkj",
  "next_offset": 25,
  "observed_at_ms": 1798473610312,
  "offset": 0,
  "query_url": "https://opendata.fcc.gov/resource/3xyp-aqkj.json?%24limit=25&%24offset=0",
  "row_count": 25,
  "rows": [
    {
      ":@computed_region_5ic8_3ue4": "26",
      "advertiser_business_phone_number": "None",
      "caller_id_number": "None",
      "city": "Wenhan",
      "date_created": "2021-07-26T00:00:00.000",
      "id": "4923410",
      "issue": "Billing",
      "issue_time": "",
      "issue_type": "TV",
      "location_1": {
        "human_address": "{\"address\": \"\", \"city\": \"MA\", \"state\": \"\", \"zip\": \"01984\"}",
        "latitude": "42.59996",
        "longitude": "-70.881083"
      },
      "method": "Cable",
      "state": "MA",
      "ticket_created": "2021-07-26T21:59:38.000Z",
      "type_of_call_or_messge": "",
      "type_of_property_goods_or_services": "None",
      "zip": "01984"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset_id` | The four-by-four alphanumeric identifier of the requested FCC dataset. |
| `dataset_url` | The public web URL for viewing the dataset catalog entry. |
| `offset` | The zero-based starting row index used for the current page of results. |
| `next_offset` | The row index to supply as the offset parameter for the next page of results. |
| `row_count` | The number of records returned in the current response. |
| `query_url` | The encoded SODA endpoint URL constructed from the query parameters. |
| `rows[]` | An array of row objects containing field values defined by the dataset's schema. |
| `rows[].id` | The unique record identifier assigned within the specific dataset. |
| `rows[].ticket_created` | The ISO 8601 UTC timestamp indicating when the complaint or ticket was recorded. |
| `rows[].location_1.latitude` | The geographic latitude coordinate associated with the record as a decimal string. |

### Notes

- The dataset_id must match the format ^[a-z0-9]{4}-[a-z0-9]{4}$; to find valid identifiers and field schemas, query [fcc/open-data-datasets](open-data-datasets.md).
- Pagination is controlled using the limit and offset numeric parameters, with next_offset indicating the next page start.
- Queries that match no records return a 200 status code with an empty rows list, while malformed SoQL clauses return an invalid_input error.
- Data comes from FCC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fcc/open-data-rows.json`](../../../catalog/models/fcc/open-data-rows.json) · Store page: https://www.sandbase.ai/model/fcc/open-data-rows
