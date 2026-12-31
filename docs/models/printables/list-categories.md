# Printables Category Directory API: pricing, parameters and code examples

`printables/list-categories` · data API · Printables · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printables.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printables%2Flist-categories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find a category id before browsing with list_models, or to map a model's category into the tree.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printables%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printables%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printables/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printables/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printables/list-categories", {});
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
	result, err := c.Run(ctx, "printables/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printables/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `language` | string |  | Language of names and descriptions (sent as accept-language).  |
| `include_descriptions` | boolean |  | Include each category's description text (roughly doubles the response).  |

## Details

This API returns the full Printables category tree, including root categories, child categories, and their breadcrumb paths. It accepts optional parameters to toggle extended category descriptions and select the language for names and text. The category IDs returned by this endpoint are used for filtering models in catalog queries.

### Use cases

- Look up category IDs to use as filtering parameters in [printables/list-models](list-models.md).
- Construct a hierarchical category navigation menu or tree view in a 3D printing catalog.
- Resolve a model's assigned category ID to its complete root-to-leaf breadcrumb path.
- Retrieve localized category names and descriptions for English or Czech interfaces.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printables/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_descriptions` | boolean | No | Include each category's description text (roughly doubles the response). |
| `language` | string | No | Language of names and descriptions (sent as accept-language). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "children": [
        {
          "id": "134",
          "name": "Prusa Parts & Upgrades"
        }
      ],
      "id": "1",
      "name": "3D Printers",
      "parent_id": null,
      "path": [
        {
          "id": "1",
          "name": "3D Printers"
        }
      ]
    }
  ],
  "count": 89,
  "language": "en",
  "observed_at_ms": 1798474063475
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[]` | List of category records representing nodes in the hierarchy. |
| `categories[].id` | Unique identifier for the category, represented as a numeric string. |
| `categories[].name` | Display name of the category in the requested language. |
| `categories[].parent_id` | Identifier of the parent category, or null for root-level categories. |
| `categories[].children[]` | List of direct child subcategories under this category. |
| `categories[].path[]` | Ordered list of categories tracing the breadcrumb trail from the root category down to this category. |
| `count` | Total number of categories returned in the response array. |
| `language` | Two-letter language code of the returned category names and descriptions. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the category data was generated. |

### Notes

- The entire category tree is returned in a single response without pagination.
- Top-level root categories have `parent_id` set to `null`, while leaf categories return an empty array for `children`.
- Setting `include_descriptions` to true adds description text fields to each category, substantially increasing the response payload size.
- Retrieved category IDs can be used to filter model listings in [printables/list-models](list-models.md).
- Data comes from Printables and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printables/list-categories.json`](../../../catalog/models/printables/list-categories.json) · Store page: https://www.sandbase.ai/model/printables/list-categories
