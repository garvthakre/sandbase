# Hemköp Get Category Tree API: pricing, parameters and code examples

`hemkop-se/get-category-tree` · data API · Hemköp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hemk-p.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hemkop-se%2Fget-category-tree#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover category paths for list_category_products when you do not have one from a product breadcrumb.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fget-category-tree#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fget-category-tree#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hemkop-se/get-category-tree"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hemkop-se/get-category-tree', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hemkop-se/get-category-tree", {});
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
	result, err := c.Run(ctx, "hemkop-se/get-category-tree", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hemkop-se/get-category-tree` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `max_depth` | number |  | How many levels to include; default 1 (top-level departments only). 3 returns the whole tree (several hundred rows).  |

## Details

This API returns Hemköp's category navigation hierarchy as a flattened list of category objects with their parent-child relationships, URL paths, and depth levels. It accepts an optional parameter to set the maximum depth of the category tree to traverse.

### Use cases

- Find valid category paths to use as input parameters for the category product listing endpoint.
- Replicate Hemköp's store aisle navigation and department menu structure in your own application.
- Map internal product taxonomies to Hemköp's category structure for catalog synchronization.
- Track newly introduced categories or structural taxonomy changes over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hemkop-se/get-category-tree" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_depth` | number | No | How many levels to include; default 1 (top-level departments only). 3 returns the whole tree (several hundred rows). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "child_count": 5,
      "depth": 1,
      "id": "N01",
      "parent_id": null,
      "path": "kott-fagel-och-chark",
      "title": "Kött, fågel & chark",
      "url": "https://www.hemkop.se/sortiment/kott-fagel-och-chark"
    }
  ],
  "count": 20,
  "country": "SE",
  "currency": "SEK",
  "language": "sv",
  "max_depth": 1,
  "observed_at_ms": 1798474471053,
  "root": {
    "id": "N00",
    "title": "Alla varor"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].id` | Unique alphanumeric identifier for the category, such as 'N01'. |
| `categories[].title` | Display name of the category in Swedish. |
| `categories[].path` | URL slug representing the category path, used for category-based product queries. |
| `categories[].depth` | Hierarchy depth of the category as an integer, where 1 indicates top-level departments. |
| `categories[].parent_id` | Identifier of the parent category, or null if the category is at the root department level. |
| `categories[].child_count` | Number of direct subcategories under this category. |
| `categories[].url` | Full web URL to the category page on Hemköp. |
| `max_depth` | The hierarchy depth level applied to this query. |
| `count` | Total number of category entries returned in the categories array. |
| `observed_at_ms` | Unix timestamp in milliseconds when the category data was recorded. |

### Notes

- The max_depth parameter defaults to 1 (top-level departments only); set it to 3 to fetch the entire category tree.
- Category slugs from categories[].path can be passed directly to [hemkop-se/list-category-products](list-category-products.md) to browse items in that department.
- Root-level categories have a depth of 1 and their parent_id is always null.
- Data comes from Hemköp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hemkop-se/get-category-tree.json`](../../../catalog/models/hemkop-se/get-category-tree.json) · Store page: https://www.sandbase.ai/model/hemkop-se/get-category-tree
