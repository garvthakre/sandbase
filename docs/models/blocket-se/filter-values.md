# Blocket Filter Values API: pricing, parameters and code examples

`blocket-se/filter-values` · data API · Blocket · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/blocket.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=blocket-se%2Ffilter-values#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Before a search that needs a code you do not have.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=blocket-se%2Ffilter-values#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=blocket-se%2Ffilter-values#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "blocket-se/filter-values", "filter": "locations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('blocket-se/filter-values', {'filter': 'locations'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("blocket-se/filter-values", {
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
	result, err := c.Run(ctx, "blocket-se/filter-values", sandbase.Params{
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

Same call via the path form: `POST /v1/api/blocket-se/filter-values` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `filter` | string | yes | locations for every search; category and brands for search_goods; models for search_cars.  |
| `parent` | string |  | List the values directly under this code, e.g. 0.818 for the Volvo series. Leave out for the top level. Not for brands.  |
| `contains` | string |  | Part of the Swedish name, ignoring case, e.g. v60. Not combinable with parent.  |

## Details

This API retrieves internal Blocket filter codes, names, listing counts, and hierarchy relationships for search criteria such as locations, categories, brands, and vehicle models. It requires specifying the target filter type and optionally accepts a parent code to drill down a specific branch or a text substring to search by name.

### Use cases

- Look up regional location codes before running a filtered listing search.
- Retrieve the specific model code for a vehicle make to pass into the car search endpoint.
- Display category trees with live listing counts for browse interfaces.
- Search for partial brand or model names to resolve their internal platform identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/blocket-se/filter-values" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"filter": "locations"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contains` | string | No | Part of the Swedish name, ignoring case, e.g. v60. Not combinable with parent. |
| `filter` | string | Yes | locations for every search; category and brands for search_goods; models for search_cars. |
| `parent` | string | No | List the values directly under this code, e.g. 0.818 for the Volvo series. Leave out for the top level. Not for brands. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 21,
  "matched_count": 21,
  "observed_at_ms": 1798473085453,
  "values": [
    {
      "code": "0.300010",
      "has_children": true,
      "listings": 10303,
      "name": "Blekinge",
      "parent": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of filter values returned in the current response array. |
| `matched_count` | The total number of filter values that match the requested criteria. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the filter data was observed. |
| `values[]` | An array containing the matched filter value objects. |
| `values[].code` | The unique identifier string for the filter item used in search queries. |
| `values[].has_children` | A boolean indicating whether this filter item has subordinate levels below it. |
| `values[].listings` | The current count of active listings associated with this filter value. |
| `values[].name` | The human-readable Swedish name of the filter item. |
| `values[].parent` | The identifier of the parent filter item, or null if the item is at the top level. |

### Notes

- The `contains` and `parent` query parameters are mutually exclusive and cannot be combined in the same request.
- The `filter` parameter accepts `locations` for any search, `category` and `brands` for [blocket-se/search-goods](search-goods.md), and `models` for [blocket-se/search-cars](search-cars.md).
- Omit the `parent` parameter to list top-level values; `parent` cannot be used when `filter` is set to `brands`.
- Data comes from Blocket and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/blocket-se/filter-values.json`](../../../catalog/models/blocket-se/filter-values.json) · Store page: https://www.sandbase.ai/model/blocket-se/filter-values
