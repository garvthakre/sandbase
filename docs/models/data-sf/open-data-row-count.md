# DataSF open data portal Open Data Row Count API: pricing, parameters and code examples

`data-sf/open-data-row-count` · data API · DataSF open data portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/datasf-open-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-sf%2Fopen-data-row-count#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Size a `rows` query before paging, or answer a pure how-many question.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fopen-data-row-count#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fopen-data-row-count#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-sf/open-data-row-count", "dataset_id": "3i4a-hu95"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-sf/open-data-row-count', {'dataset_id': '3i4a-hu95'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-sf/open-data-row-count", {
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
	result, err := c.Run(ctx, "data-sf/open-data-row-count", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-sf/open-data-row-count` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | SoQL $q full-text search.  |
| `where` | string |  | SoQL $where predicate.  |
| `filters` | object |  | Bare equality filters sent as `field=value` query parameters.  |
| `dataset_id` | string | yes | 4x4 id or a data.sf.gov / data.sfgov.org URL containing it.  |

## Details

Returns the total row count for a specified DataSF dataset based on optional query filters. It requires a 4x4 dataset identifier or dataset URL and accepts optional full-text search terms, SoQL predicates, and column equality filters.

### Use cases

- Calculate the total number of pages needed before paginating through records with the rows endpoint.
- Count how many records match a specific date range or category without downloading full rows.
- Verify whether any records match a full-text search query before pulling results.
- Track dataset size and record growth over time across portal updates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-sf/open-data-row-count" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "3i4a-hu95"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | Yes | 4x4 id or a data.sf.gov / data.sfgov.org URL containing it. |
| `filters` | object | No | Bare equality filters sent as `field=value` query parameters. |
| `q` | string | No | SoQL $q full-text search. |
| `where` | string | No | SoQL $where predicate. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10617,
  "data_last_modified": "Mon, 28 Dec 2026 12:03:33 GMT",
  "dataset_id": "3i4a-hu95",
  "observed_at_ms": 1798473379502,
  "q": null,
  "source_url": "https://data.sf.gov/resource/3i4a-hu95.json?%24select=count%28*%29",
  "where": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total integer count of dataset rows matching the supplied query parameters. |
| `data_last_modified` | HTTP-formatted timestamp indicating when the dataset was last updated on the portal. |
| `dataset_id` | The 4x4 alphanumeric identifier of the target dataset. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the count query was executed. |
| `q` | The full-text search query string applied to the count, or null if omitted. |
| `source_url` | The full SODA endpoint URL and query parameters used to compute the count. |
| `where` | The SoQL $where clause applied to filter the count, or null if omitted. |

### Notes

- The `dataset_id` parameter accepts either a bare 4x4 identifier (such as `3i4a-hu95`) or a full URL from `data.sf.gov` or `data.sfgov.org`.
- Invalid SoQL syntax in `where` or invalid query parameters return an `invalid_input` error, while an unassigned dataset ID returns `not_found`.
- Use this endpoint before fetching complete records via [data-sf/open-data-rows](open-data-rows.md) to establish pagination bounds.
- Data comes from DataSF open data portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-sf/open-data-row-count.json`](../../../catalog/models/data-sf/open-data-row-count.json) · Store page: https://www.sandbase.ai/model/data-sf/open-data-row-count
