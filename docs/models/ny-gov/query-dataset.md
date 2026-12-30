# New York State Open Data (data.ny.gov) Query Dataset API: pricing, parameters and code examples

`ny-gov/query-dataset` · data API · New York State Open Data (data.ny.gov) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/new-york-state-open-data-data-ny-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ny-gov%2Fquery-dataset#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching structured tabular rows or aggregations from a known data.ny.gov dataset ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ny-gov%2Fquery-dataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ny-gov%2Fquery-dataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ny-gov/query-dataset", "id": "kwxv-fwze"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ny-gov/query-dataset', {'id': 'kwxv-fwze'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ny-gov/query-dataset", {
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
	result, err := c.Run(ctx, "ny-gov/query-dataset", sandbase.Params{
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

Same call via the path form: `POST /v1/api/ny-gov/query-dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Socrata 4x4 dataset ID (e.g. kwxv-fwze) or data.ny.gov URL.  |
| `group` | string |  | Optional SoQL $group clause.  |
| `limit` | number |  | Maximum rows per page (default 20, max 1000).  |
| `order` | string |  | Optional SoQL $order clause.  |
| `query` | string |  | Optional full-text $q filter.  |
| `where` | string |  | Optional SoQL $where filter expression.  |
| `offset` | number |  | Zero-based row offset (default 0).  |
| `select` | string |  | Optional SoQL $select expression.  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |

## Details

This API queries tabular rows and aggregations from a specified New York State Open Data dataset. It requires a Socrata dataset ID or URL, and supports optional filtering, grouping, ordering, and field selection via SoQL parameters.

### Use cases

- Retrieving the latest lottery winning numbers and draw dates from the New York State lottery dataset.
- Filtering public records by specific date ranges or geographic locations using custom SoQL where clauses.
- Calculating row counts and summary statistics across state agency datasets using group and select expressions.
- Paginating through large public datasets to export records into local analytics databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ny-gov/query-dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "kwxv-fwze"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `group` | string | No | Optional SoQL $group clause. |
| `id` | string | Yes | Socrata 4x4 dataset ID (e.g. kwxv-fwze) or data.ny.gov URL. |
| `limit` | number | No | Maximum rows per page (default 20, max 1000). |
| `offset` | number | No | Zero-based row offset (default 0). |
| `order` | string | No | Optional SoQL $order clause. |
| `query` | string | No | Optional full-text $q filter. |
| `select` | string | No | Optional SoQL $select expression. |
| `where` | string | No | Optional SoQL $where filter expression. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "dataset_id": "kwxv-fwze",
  "limit": 20,
  "offset": 0,
  "rows": [
    {
      "cash_ball": "04",
      "draw_date": "2026-02-21T00:00:00.000",
      "winning_numbers": "20 25 30 52 55"
    }
  ],
  "source_url": "https://data.ny.gov/resource/kwxv-fwze.json?%24limit=20&%24offset=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of records returned in the current response page. |
| `dataset_id` | The Socrata 4x4 identifier of the queried dataset, such as 'kwxv-fwze'. |
| `limit` | The maximum number of rows requested per page. |
| `offset` | The zero-based row offset applied to the query. |
| `rows` | An array containing the structured data records matching the query. |
| `rows[].cash_ball` | A dataset-specific column representing the bonus ball number as a zero-padded string. |
| `rows[].draw_date` | The drawing date and time represented as an ISO 8601 timestamp string. |
| `rows[].winning_numbers` | A space-separated string listing the primary winning numbers drawn. |
| `source_url` | The upstream SODA 2.1 API endpoint URL constructed to execute the query. |

### Notes

- Use [ny-gov/search-datasets](search-datasets.md) to discover available dataset IDs before running queries.
- The 'id' parameter accepts either a 4x4 Socrata identifier (e.g., 'kwxv-fwze') or a complete data.ny.gov dataset URL.
- Pagination is controlled using 'limit' (default 20, maximum 1000), 'offset', or an opaque 'continuation' token from a previous response.
- Advanced filtering, aggregations, and sorting can be performed using SoQL parameters including 'select', 'where', 'group', and 'order'.
- Data comes from New York State Open Data (data.ny.gov) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ny-gov/query-dataset.json`](../../../catalog/models/ny-gov/query-dataset.json) · Store page: https://www.sandbase.ai/model/ny-gov/query-dataset
