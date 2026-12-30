# Joongna Categories API: pricing, parameters and code examples

`web-joongna/categories` · data API · Joongna · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/joongna.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=web-joongna%2Fcategories#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Finding the category_id for search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=web-joongna%2Fcategories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=web-joongna%2Fcategories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "web-joongna/categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('web-joongna/categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("web-joongna/categories", {});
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
	result, err := c.Run(ctx, "web-joongna/categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/web-joongna/categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `contains` | string |  | Part of a Korean name, e.g. 스마트폰. Not combinable with parent_id.  |
| `parent_id` | number |  | List the categories directly under this one, e.g. 6 for phones and tablets. Leave out for the top level.  |

## Details

This API returns Joongna's product category hierarchy, including category IDs, Korean names, and hierarchy paths. It accepts either an optional parent category ID to fetch immediate child categories or a partial Korean text query to search category names.

### Use cases

- Look up category IDs required for filtering queries in the search API.
- Traverse the top-level and subcategory taxonomy tree of the marketplace.
- Find relevant category IDs by searching for keywords in Korean.
- Map category breadcrumb paths for catalog navigation and display.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/web-joongna/categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contains` | string | No | Part of a Korean name, e.g. 스마트폰. Not combinable with parent_id. |
| `parent_id` | number | No | List the categories directly under this one, e.g. 6 for phones and tablets. Leave out for the top level. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "has_children": true,
      "id": 1,
      "name": "수입명품",
      "path": [
        "수입명품"
      ]
    }
  ],
  "count": 22
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[]` | List of category records matching the query or hierarchy level. |
| `categories[].has_children` | Boolean indicating whether this category contains nested subcategories. |
| `categories[].id` | Integer identifier for the category, used as category_id in search filters. |
| `categories[].name` | Korean display name of the category. |
| `categories[].path` | Array of strings showing the full hierarchical category path from root to the current category. |
| `count` | Total number of category objects returned in the response array. |

### Notes

- The 'contains' and 'parent_id' parameters cannot be combined in the same request.
- Omitting both parameters returns the complete list of top-level root categories.
- Pass retrieved category IDs to [web-joongna/search](search.md) to restrict item searches to specific categories.
- Data comes from Joongna and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/web-joongna/categories.json`](../../../catalog/models/web-joongna/categories.json) · Store page: https://www.sandbase.ai/model/web-joongna/categories
