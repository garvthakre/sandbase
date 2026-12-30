# FINN.no Filter Values API: pricing, parameters and code examples

`finn-no/filter-values` · data API · FINN.no · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finn-no.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finn-no%2Ffilter-values#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Before a search that needs a code you do not have.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finn-no%2Ffilter-values#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finn-no%2Ffilter-values#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finn-no/filter-values", "filter": "locations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finn-no/filter-values', {'filter': 'locations'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finn-no/filter-values", {
  "filter": "locations"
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
	result, err := c.Run(ctx, "finn-no/filter-values", sandbase.Params{
		"filter": "locations",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finn-no/filter-values` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `filter` | string | yes | locations for every search; category and brands for search_goods; models for search_cars.  |
| `parent` | string |  | List the values directly under this code, e.g. 0.818 for Volvo models. Leave out for the top level. Not for brands.  |
| `contains` | string |  | Part of the Norwegian name, ignoring case, e.g. xc90. Not combinable with parent.  |

## Details

This API returns FINN's internal identifier codes, display names, hierarchical relationships, and active listing counts for search filters. It requires a filter type such as locations, categories, brands, or car models. You can navigate hierarchical levels using a parent code or search names across all levels using a text substring.

### Use cases

- Resolve county and municipality names to location codes before filtering property or vehicle searches.
- Build cascading dropdown menus for car makes and their corresponding models.
- Look up specific goods category codes using Norwegian keyword fragments.
- Compare active listing volumes across different Norwegian geographic regions or product categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finn-no/filter-values" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"filter": "locations"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contains` | string | No | Part of the Norwegian name, ignoring case, e.g. xc90. Not combinable with parent. |
| `filter` | string | Yes | locations for every search; category and brands for search_goods; models for search_cars. |
| `parent` | string | No | List the values directly under this code, e.g. 0.818 for Volvo models. Leave out for the top level. Not for brands. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 16,
  "matched_count": 16,
  "observed_at_ms": 1798436930057,
  "values": [
    {
      "code": "0.22042",
      "has_children": true,
      "listings": 322160,
      "name": "Agder",
      "parent": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of filter value objects returned in the values array. |
| `matched_count` | The total number of filter values that matched the query parameters. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the listing counts and values were recorded. |
| `values[].code` | The internal FINN code used as a query parameter in search endpoints. |
| `values[].has_children` | Boolean flag indicating whether further sub-items exist under this value. |
| `values[].listings` | The current number of active listings associated with this filter code. |
| `values[].name` | The display name of the filter entry in Norwegian. |
| `values[].parent` | The code of the immediate parent category or location, or null if the item is at the top level. |

### Notes

- The `contains` and `parent` parameters cannot be combined in the same request.
- Leave `parent` empty to retrieve top-level items; `parent` navigation is not supported when `filter` is set to `brands`.
- Use retrieved codes to construct targeted search queries in [finn-no/search-goods](search-goods.md) and [finn-no/search-cars](search-cars.md).
- Data comes from FINN.no and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finn-no/filter-values.json`](../../../catalog/models/finn-no/filter-values.json) · Store page: https://www.sandbase.ai/model/finn-no/filter-values
