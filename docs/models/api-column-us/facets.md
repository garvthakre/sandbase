# Column public notices Facets API: pricing, parameters and code examples

`api-column-us/facets` · data API · Column public notices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/column-public-notices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-column-us%2Ffacets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To enumerate states, notice types, papers or counties before segmenting.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-column-us%2Ffacets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-column-us%2Ffacets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-column-us/facets", "facet": "noticetype"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-column-us/facets', {'facet': 'noticetype'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-column-us/facets", {
  "facet": "noticetype"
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
	result, err := c.Run(ctx, "api-column-us/facets", sandbase.Params{
		"facet": "noticetype",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-column-us/facets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `facet` | string | yes | Facet.  |
| `state` | string |  | Restrict to one state (null = whole index).  |

## Details

This API returns the distinct index values available for a specified public notice facet, such as notice types, states, newspapers, or counties. Requests require a facet identifier and accept an optional state filter to scope the values to a single state. The returned values provide the exact category keys needed to segment and filter records in subsequent queries.

### Use cases

- Discover all valid notice type classifications across the public notices index.
- Enumerate all participating newspapers within a specific state before running targeted extraction jobs.
- List all available counties within a state to build localized query loops.
- Populate search filter options and dropdown menus in user interfaces.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-column-us/facets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facet": "noticetype"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `facet` | string | Yes | Facet. |
| `state` | string | No | Restrict to one state (null = whole index). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 327,
  "facet": "noticetype",
  "observed_at_ms": 1798473392585,
  "retrieved_at": "2026-12-28T15:56:32Z",
  "source_url": "https://api.column.us/v1/column/default/search/public-notices/facets",
  "state": null,
  "values": [
    "Legal Notice"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of distinct facet values returned in the array. |
| `facet` | The facet dimension that was queried, such as noticetype, state, newspapername, or county. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the facet data was captured. |
| `retrieved_at` | ISO 8601 UTC timestamp indicating when the response was generated. |
| `source_url` | The upstream endpoint URL used to fetch the facet data. |
| `state` | The state filter applied to the query, or null if the entire national index was queried. |
| `values[]` | A distinct string name or category indexed for the requested facet. |

### Notes

- Supported values for the `facet` parameter include `noticetype`, `state`, `newspapername`, and `county`.
- The response returns raw name labels only and does not include occurrence counts or frequency statistics.
- Facet values retrieved here serve as segment keys for queries in [api-column-us/records-list](records-list.md) and [api-column-us/source-status](source-status.md).
- Data comes from Column public notices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-column-us/facets.json`](../../../catalog/models/api-column-us/facets.json) · Store page: https://www.sandbase.ai/model/api-column-us/facets
