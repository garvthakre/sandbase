# City of Edmonton Open Data Row Count API: pricing, parameters and code examples

`data-edmonton-ca/row-count` · data API · City of Edmonton Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-edmonton-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-edmonton-ca%2Frow-count#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Size a `rows` query before paging, or answer a pure how-many question.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Frow-count#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Frow-count#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-edmonton-ca/row-count", "dataset_id": "24uj-dj8v"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-edmonton-ca/row-count', {'dataset_id': '24uj-dj8v'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-edmonton-ca/row-count", {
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
	result, err := c.Run(ctx, "data-edmonton-ca/row-count", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-edmonton-ca/row-count` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | SoQL $q full-text search.  |
| `where` | string |  | SoQL $where predicate.  |
| `filters` | object |  | Bare equality filters sent as `field=value` query parameters.  |
| `dataset_id` | string | yes | 4x4 id or a data.edmonton.ca URL containing it.  |

## Details

This API returns the total number of rows in an Edmonton Open Data dataset matching optional filter criteria. It requires a dataset identifier and accepts optional query parameters including SoQL where clauses, full-text searches, and field-level equality filters. It is designed to evaluate dataset volume before downloading records or to answer direct count questions.

### Use cases

- Calculate total page counts before fetching full records using the rows endpoint.
- Check how many records match a specific full-text search keyword without downloading data.
- Verify whether a complex SoQL filter condition matches any rows before running downstream pipelines.
- Track record volume growth in frequently updated city datasets over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-edmonton-ca/row-count" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "24uj-dj8v"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | Yes | 4x4 id or a data.edmonton.ca URL containing it. |
| `filters` | object | No | Bare equality filters sent as `field=value` query parameters. |
| `q` | string | No | SoQL $q full-text search. |
| `where` | string | No | SoQL $where predicate. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 250447,
  "data_last_modified": "Mon, 28 Dec 2026 10:21:46 GMT",
  "dataset_id": "24uj-dj8v",
  "observed_at_ms": 1798473807702,
  "q": null,
  "source_url": "https://data.edmonton.ca/resource/24uj-dj8v.json?%24select=count%28*%29",
  "where": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Integer total of records in the dataset matching the query criteria. |
| `data_last_modified` | HTTP date string indicating when the dataset source was last updated. |
| `dataset_id` | The 4x4 alphanumeric identifier of the target dataset. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the count was evaluated. |
| `q` | The SoQL full-text search string evaluated, or null if omitted. |
| `source_url` | The complete upstream SODA endpoint URL queried, including URL-encoded parameters. |
| `where` | The SoQL where clause applied to the count, or null if omitted. |

### Notes

- The dataset_id parameter accepts either a standard 4x4 identifier (such as 24uj-dj8v) or a full data.edmonton.ca URL that contains the ID.
- An unrecognized dataset ID results in a not_found error, while syntax errors in the where parameter return invalid_input.
- Use this endpoint to size batch requests before retrieving row data from [data-edmonton-ca/rows](rows.md).
- Data comes from City of Edmonton Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-edmonton-ca/row-count.json`](../../../catalog/models/data-edmonton-ca/row-count.json) · Store page: https://www.sandbase.ai/model/data-edmonton-ca/row-count
