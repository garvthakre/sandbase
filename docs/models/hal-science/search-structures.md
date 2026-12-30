# HAL Open Archive Search Structures API: pricing, parameters and code examples

`hal-science/search-structures` · data API · HAL Open Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hal-open-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hal-science%2Fsearch-structures#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when looking up research organizations, French/international labs, acronyms, or ROR IDs in HAL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hal-science%2Fsearch-structures#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hal-science%2Fsearch-structures#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hal-science/search-structures", "query": "Lecun"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hal-science/search-structures', {'query': 'Lecun'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hal-science/search-structures", {
  "query": "Lecun"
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
	result, err := c.Run(ctx, "hal-science/search-structures", sandbase.Params{
		"query": "Lecun",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hal-science/search-structures` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of structure records to return (1-50). Defaults to 10.  |
| `query` | string | yes | Organization or laboratory name/acronym query.  |
| `start` | number |  | Zero-based offset. Defaults to 0.  |
| `country` | string |  | Optional two-letter ISO country code filter (e.g. fr, us, gb).  |
| `structure_type` | string |  | Optional HAL structure type filter.  |

## Details

This API searches authority records for research organizations, universities, and laboratories indexed in the HAL Open Archive. It takes an organization name, acronym, or identifier query along with optional filters for country and structure type. The response returns a list of matching institution records and search pagination metadata.

### Use cases

- Resolve research institution acronyms to standardized HAL structure records.
- Filter universities and laboratories by two-letter ISO country codes.
- Retrieve HAL organization IDs to map affiliations for authors and publications.
- Verify official laboratory names and department structures when normalizing affiliation data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hal-science/search-structures" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Lecun"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Optional two-letter ISO country code filter (e.g. fr, us, gb). |
| `limit` | number | No | Maximum number of structure records to return (1-50). Defaults to 10. |
| `query` | string | Yes | Organization or laboratory name/acronym query. |
| `start` | number | No | Zero-based offset. Defaults to 0. |
| `structure_type` | string | No | Optional HAL structure type filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": null,
  "items": [],
  "limit": 10,
  "query": "Lecun",
  "start": 0,
  "total_found": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | Cursor token for retrieving the next page of results, or null if no further page is available. |
| `items` | List of matching research institution and laboratory authority records. |
| `limit` | The maximum number of structure records requested per page. |
| `query` | The search term submitted for matching organization names, acronyms, or IDs. |
| `start` | Zero-based offset indicating the starting record index of the returned page. |
| `total_found` | Total count of structure records matching the query and filter criteria. |

### Notes

- Pagination is configured using `start` for the zero-based record offset and `limit` for page size, which accepts values from 1 to 50.
- Results can be narrowed using the optional two-letter ISO `country` filter (e.g., 'fr', 'us') or by specifying a `structure_type`.
- To find researchers or works affiliated with these organizations, pair this with [hal-science/search-authors](search-authors.md) and [hal-science/search-documents](search-documents.md).
- Data comes from HAL Open Archive and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hal-science/search-structures.json`](../../../catalog/models/hal-science/search-structures.json) · Store page: https://www.sandbase.ai/model/hal-science/search-structures
