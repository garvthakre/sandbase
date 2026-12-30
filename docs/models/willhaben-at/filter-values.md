# willhaben Filter Values API: pricing, parameters and code examples

`willhaben-at/filter-values` · data API · willhaben · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/willhaben.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=willhaben-at%2Ffilter-values#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Before a search that needs a code you do not have.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=willhaben-at%2Ffilter-values#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=willhaben-at%2Ffilter-values#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "willhaben-at/filter-values", "filter": "locations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('willhaben-at/filter-values', {'filter': 'locations'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("willhaben-at/filter-values", {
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
	result, err := c.Run(ctx, "willhaben-at/filter-values", sandbase.Params{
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

Same call via the path form: `POST /v1/api/willhaben-at/filter-values` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `filter` | string | yes | locations: states, then districts. goods_categories: up to five levels. goods_attributes: brand, size and so on for one category.  |
| `parent` | string |  | locations: a state code. goods_categories: the category above. goods_attributes: the category, required. car_models: the make, required. Not for makes.  |
| `contains` | string |  | Keep only names on this level containing this text, ignoring case, e.g. lenovo.  |

## Details

This API retrieves internal willhaben filter codes, display names, and listing counts for locations, categories, goods attributes, and vehicle specifications. It requires specifying the target filter type and supports an optional parent code to browse nested hierarchies level by level.

### Use cases

- Find valid Austrian state and district codes before querying location-based search endpoints.
- Explore multi-level marketplace category hierarchies down to specific subcategories.
- Lookup available attribute options such as brand or size for a specific product category.
- Retrieve car model codes associated with a specific vehicle manufacturer.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/willhaben-at/filter-values" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"filter": "locations"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contains` | string | No | Keep only names on this level containing this text, ignoring case, e.g. lenovo. |
| `filter` | string | Yes | locations: states, then districts. goods_categories: up to five levels. goods_attributes: brand, size and so on for one category. |
| `parent` | string | No | locations: a state code. goods_categories: the category above. goods_attributes: the category, required. car_models: the make, required. Not for makes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "matched_count": 10,
  "observed_at_ms": 1798473059844,
  "values": [
    {
      "code": "1",
      "group": "Bundesland",
      "listings": null,
      "name": "Burgenland",
      "parent": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of filter entries returned in the values array. |
| `matched_count` | The total number of filter values that match the search or filter criteria. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the filter data was observed. |
| `values[].code` | The identifier string used by willhaben search filters to represent this item. |
| `values[].group` | The classification or administrative level of the entry, such as Bundesland for states. |
| `values[].listings` | The current count of active listings associated with this filter value, or null if uncounted. |
| `values[].name` | The human-readable label of the filter option, such as the state or category name. |
| `values[].parent` | The code of the enclosing parent node, or null if the item is at the top level of the hierarchy. |

### Notes

- Traversing hierarchical filters requires multiple requests: omit parent to view top-level items, then supply an item's code in parent to load the next level.
- The contains parameter filters results on the requested level by substring matching against item names, ignoring case.
- Use the obtained filter codes as input parameters in sibling search endpoints such as [willhaben-at/search-goods](search-goods.md) and [willhaben-at/search-vehicles](search-vehicles.md).
- Data comes from willhaben and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/willhaben-at/filter-values.json`](../../../catalog/models/willhaben-at/filter-values.json) · Store page: https://www.sandbase.ai/model/willhaben-at/filter-values
