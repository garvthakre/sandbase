# RockAuto parts catalog List Catalog Children API: pricing, parameters and code examples

`rockauto/list-catalog-children` · data API · RockAuto parts catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rockauto-parts-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rockauto%2Flist-catalog-children#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Traverse make -> year -> model -> engine (carcode) -> category -> part type; then call list_parts with carcode and parttype.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rockauto%2Flist-catalog-children#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rockauto%2Flist-catalog-children#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rockauto/list-catalog-children"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rockauto/list-catalog-children', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rockauto/list-catalog-children", {});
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
	result, err := c.Run(ctx, "rockauto/list-catalog-children", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rockauto/list-catalog-children` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string |  | Make exactly as the site lists it (case-insensitive), e.g. `TOYOTA`.  |
| `year` | string |  | Model year, e.g. `2015`. Requires `make`. Pattern: ^[0-9]{4}$.  |
| `carcode` | string |  | Vehicle id from suggest_vehicle or an engine child. When present, make/year/model are not needed. Pattern: ^[0-9]{1,10}$.  |
| `category` | string |  | Part category label as listed, e.g. `Brake & Wheel Hub`. Requires `carcode`.  |
| `model_param` | string |  | Model as listed, e.g. `CAMRY`. Requires `make` and `year`.  |

## Details

This endpoint returns one level of the RockAuto parts catalog tree, descending from vehicle makes down to specific part types. Providing no parameters returns all available vehicle makes, while supplying values such as make, year, model, vehicle carcode, and category returns corresponding child nodes. Each child entry provides the identifiers needed to query the next step in the catalog hierarchy.

### Use cases

- Populating dynamic cascading dropdowns for vehicle make, year, model, and engine selection.
- Resolving a specific vehicle configuration to its numeric carcode identifier.
- Browsing available replacement part categories and component types for a selected vehicle.
- Extracting the parttype ID required to fetch catalog inventory items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rockauto/list-catalog-children" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `carcode` | string | No | Vehicle id from suggest_vehicle or an engine child. When present, make/year/model are not needed. Pattern: ^[0-9]{1,10}$. |
| `category` | string | No | Part category label as listed, e.g. `Brake & Wheel Hub`. Requires `carcode`. |
| `make` | string | No | Make exactly as the site lists it (case-insensitive), e.g. `TOYOTA`. |
| `model_param` | string | No | Model as listed, e.g. `CAMRY`. Requires `make` and `year`. |
| `year` | string | No | Model year, e.g. `2015`. Requires `make`. Pattern: ^[0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "children": [
    {
      "carcode": null,
      "category": null,
      "engine": null,
      "label": "ABARTH",
      "make": "ABARTH",
      "markets": [
        "US"
      ],
      "model": null,
      "nodetype": "make",
      "parttype": null,
      "url": "https://www.rockauto.com/en/catalog/abarth",
      "year": null
    }
  ],
  "count": 304,
  "level": "makes",
  "observed_at_ms": 1798474283711,
  "parent": {
    "carcode": null,
    "category": null,
    "engine": null,
    "make": null,
    "model": null,
    "year": null
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `children[]` | List of catalog nodes available under the queried hierarchy level. |
| `children[].label` | Display text for the node, such as a manufacturer name, model year, or part category. |
| `children[].nodetype` | Classification of the node in the catalog hierarchy, such as make, model, or parttype. |
| `children[].markets[]` | Country codes representing regions where this catalog entry applies, such as US, CA, or MX. |
| `children[].url` | Direct catalog URL on the RockAuto website for this node. |
| `count` | Total number of child items returned in the current response. |
| `level` | Name of the current hierarchy depth being viewed, such as makes. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the catalog data was captured. |
| `parent` | Object containing the parent parameters and identifiers used to query the current level. |

### Notes

- Traverse the hierarchy step-by-step: empty request returns makes, `make` returns years, `make` plus `year` returns models, adding `model_param` returns engines with their `carcode`, `carcode` returns categories, and `carcode` plus `category` returns part types.
- Supplying `carcode` bypasses make, year, and model parameters; you can also look up a vehicle ID directly using [rockauto/suggest-vehicle](suggest-vehicle.md).
- After traversing to the final level and retrieving a `carcode` and `parttype`, call [rockauto/list-parts](list-parts.md) to view individual part listings.
- Data comes from RockAuto parts catalog and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rockauto/list-catalog-children.json`](../../../catalog/models/rockauto/list-catalog-children.json) · Store page: https://www.sandbase.ai/model/rockauto/list-catalog-children
