# Chicago Data Portal Row Count API: pricing, parameters and code examples

`data-cityofchicago/row-count` · data API · Chicago Data Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chicago-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofchicago%2Frow-count#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Size a `rows` query before paging, or answer a pure how-many question.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofchicago%2Frow-count#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofchicago%2Frow-count#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofchicago/row-count", "dataset_id": "v6vf-nfxy"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofchicago/row-count', {'dataset_id': 'v6vf-nfxy'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofchicago/row-count", {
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
	result, err := c.Run(ctx, "data-cityofchicago/row-count", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-cityofchicago/row-count` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | SoQL $q full-text search.  |
| `where` | string |  | SoQL $where predicate.  |
| `filters` | object |  | Bare equality filters sent as `field=value` query parameters.  |
| `dataset_id` | string | yes | 4x4 id or a data.cityofchicago.org URL containing it.  |

## Details

Returns the total number of rows in a Chicago Data Portal dataset matching optional search and filter criteria. It requires a four-by-four dataset identifier or dataset URL, and accepts optional SoQL query parameters such as `where`, `q`, and field equality filters.

### Use cases

- Determine the total record count before configuring pagination offsets for [data-cityofchicago/rows](rows.md).
- Calculate the total number of city records matching a specific full-text search string.
- Monitor dataset growth by tracking row counts over time alongside modification timestamps.
- Verify the volume of records satisfying a specific conditional SoQL `$where` clause without downloading the data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofchicago/row-count" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "v6vf-nfxy"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | Yes | 4x4 id or a data.cityofchicago.org URL containing it. |
| `filters` | object | No | Bare equality filters sent as `field=value` query parameters. |
| `q` | string | No | SoQL $q full-text search. |
| `where` | string | No | SoQL $where predicate. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 15181336,
  "data_last_modified": "Mon, 28 Dec 2026 15:22:24 GMT",
  "dataset_id": "v6vf-nfxy",
  "observed_at_ms": 1798473439295,
  "q": null,
  "source_url": "https://data.cityofchicago.org/resource/v6vf-nfxy.json?%24select=count%28*%29",
  "where": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total integer number of rows matching the query criteria. |
| `data_last_modified` | The last modified timestamp of the underlying dataset, formatted as an HTTP date string (GMT). |
| `dataset_id` | The four-by-four alphanumeric identifier of the queried dataset. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the count was observed. |
| `q` | The full-text search query string applied, or null if none was provided. |
| `source_url` | The exact SODA endpoint URL and query string used to retrieve the count. |
| `where` | The SoQL `$where` predicate string applied to filter rows, or null if none was provided. |

### Notes

- The `dataset_id` parameter accepts either a bare 4x4 identifier (such as `v6vf-nfxy`) or a full Chicago Data Portal dataset URL.
- Providing an invalid or unrecognized `dataset_id` results in a `not_found` error, while malformed SoQL in `where` results in an `invalid_input` error.
- Use equality filters within the `filters` object to match specific field values alongside or in place of `where` and `q`.
- Data comes from Chicago Data Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofchicago/row-count.json`](../../../catalog/models/data-cityofchicago/row-count.json) · Store page: https://www.sandbase.ai/model/data-cityofchicago/row-count
