# Channel3 Categories Details API: pricing, parameters and code examples

`channel3-catalog/categories-details` · data API · Channel3 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/channel3.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=channel3-catalog%2Fcategories-details#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use to read a category's children and the attributes its products carry.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fcategories-details#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fcategories-details#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "channel3-catalog/categories-details", "slug": "sofas"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('channel3-catalog/categories-details', {'slug': 'sofas'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("channel3-catalog/categories-details", {
  "slug": "sofas"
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
	result, err := c.Run(ctx, "channel3-catalog/categories-details", sandbase.Params{
		"slug": "sofas",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/channel3-catalog/categories-details` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Category slug, from categories/search.  |

## Details

This API retrieves metadata for a single product category using its unique slug identifier. It returns the category's full taxonomic path from the root, its immediate child categories, and the specific product attributes associated with it.

### Use cases

- Render breadcrumb navigation and subcategory listings on an e-commerce catalog page.
- Construct faceted search filter controls using the category's allowed attribute values.
- Map internal product attributes against standardized category specifications during inventory ingestion.
- Inspect available subcategories to guide automated product taxonomy classification.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/channel3-catalog/categories-details" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "sofas"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Category slug, from categories/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attributes": [
    {
      "name": "Assembly required",
      "slug": "assembly-required",
      "subtype": null,
      "type": "enum",
      "units": null,
      "values": [
        "No"
      ]
    }
  ],
  "children": [
    {
      "slug": "chaise-longue-sofas",
      "title": "Chaise Longue Sofas"
    }
  ],
  "description": "Upholstered seating furniture designed to comfortably seat multiple people, typically found in living rooms or reception areas. Includes various styles like ...",
  "has_children": true,
  "path": [
    {
      "slug": "furniture",
      "title": "Furniture"
    }
  ],
  "slug": "sofas",
  "title": "Sofas"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `slug` | The unique identifier string for the requested category. |
| `title` | The human-readable display name of the category. |
| `description` | A text summary describing what types of products belong to the category. |
| `has_children` | A boolean indicating whether subcategories exist directly beneath this category. |
| `path[].slug` | The slug identifier of an ancestor category in the hierarchical breadcrumb path. |
| `path[].title` | The display name of an ancestor category in the hierarchical breadcrumb path. |
| `children[].slug` | The slug identifier of an immediate child subcategory. |
| `attributes[].name` | The display label of a product specification attribute applicable to this category. |
| `attributes[].type` | The data type of the attribute, such as enum. |
| `attributes[].values[]` | An allowed predefined value for an enumerated category attribute. |

### Notes

- Requires a valid category slug, which can be discovered using [channel3-catalog/categories-search](categories-search.md).
- If has_children is false, the children array will be empty.
- Attribute fields such as subtype and units can be null when not applicable to the attribute type.
- To retrieve the entire category tree structure in a single request, use [channel3-catalog/categories-all](categories-all.md).
- Data comes from Channel3 and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/channel3-catalog/categories-details.json`](../../../catalog/models/channel3-catalog/categories-details.json) · Store page: https://www.sandbase.ai/model/channel3-catalog/categories-details
