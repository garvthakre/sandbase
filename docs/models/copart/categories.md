# Copart Categories API: pricing, parameters and code examples

`copart/categories` · data API · Copart · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/copart.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=copart%2Fcategories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what is on sale at a glance, to get the exact vehicle-type codes and make spellings Copart uses, or to build raw_filters for search_lots.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=copart%2Fcategories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=copart%2Fcategories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "copart/categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('copart/categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("copart/categories", {});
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
	result, err := c.Run(ctx, "copart/categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/copart/categories` with the body above minus `model`.

## Details

This endpoint returns live inventory lot counts grouped by vehicle type, manufacturer make, and featured category. Each category entry includes the exact facet key and query string needed to replicate the filter in lot searches. The endpoint requires an empty JSON body and accepts no parameters.

### Use cases

- Populate category browsing menus and navigation links with active lot counts.
- Retrieve exact vehicle type codes and make descriptions to construct search parameters for [copart/search-lots](search-lots.md).
- Monitor high-level Copart inventory volumes across different vehicle classes over time.
- Identify available featured subsets such as clean title, salvage, or buy-it-now inventory.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/copart/categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "featured": [
    {
      "count": 27508,
      "filter_key": "FETI",
      "filter_query": "buy_it_now_code:B1",
      "name": "Buy It Now Vehicles",
      "uri": "buyitnow"
    }
  ],
  "makes": [
    {
      "count": 4895,
      "filter_key": "MAKE",
      "filter_query": "lot_make_desc:ACURA",
      "name": "Acura",
      "uri": "acura"
    }
  ],
  "observed_at_ms": 1798478634445,
  "vehicle_types": [
    {
      "count": 1580,
      "filter_key": "VEHT",
      "filter_query": "vehicle_type_code:VEHTYPE_A",
      "name": "ATVs",
      "uri": "atvs"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds representing when the category counts were sampled. |
| `featured[].name` | Human-readable label for the featured category, such as 'Buy It Now Vehicles'. |
| `featured[].count` | Total number of available lots matching this featured category. |
| `featured[].filter_key` | Copart facet code corresponding to the category (for example, 'FETI'). |
| `featured[].filter_query` | Solr search expression used to filter by this category in search endpoints. |
| `featured[].uri` | URL-friendly slug representing the featured category path. |
| `makes[].name` | Vehicle manufacturer name. |
| `makes[].count` | Total number of available lots for the specified vehicle make. |
| `vehicle_types[].name` | Name of the vehicle class, such as 'Automobiles' or 'ATVs'. |
| `vehicle_types[].filter_query` | Solr search expression defining the vehicle type (for example, 'vehicle_type_code:VEHTYPE_V'). |

### Notes

- The request takes an empty JSON object with no parameters.
- Values from `filter_key` and `filter_query` can be directly supplied to the `raw_filters` parameter in [copart/search-lots](search-lots.md).
- The response returns the complete set of categories in a single payload without pagination.
- Data comes from Copart and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/copart/categories.json`](../../../catalog/models/copart/categories.json) · Store page: https://www.sandbase.ai/model/copart/categories
