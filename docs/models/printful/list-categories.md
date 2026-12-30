# Printful Print-on-Demand Catalog List Categories API: pricing, parameters and code examples

`printful/list-categories` · data API · Printful Print-on-Demand Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printful-print-on-demand-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printful%2Flist-categories#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering top-level and sub-category IDs in Printful's print-on-demand catalog.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printful%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printful%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printful/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printful/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printful/list-categories", {});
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
	result, err := c.Run(ctx, "printful/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printful/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum categories to return (default 50).  |
| `query` | string |  | Optional case-insensitive title substring filter.  |
| `parent_id` | number |  | Optional parent category ID (0 for top-level categories).  |

## Details

This API returns a list of product categories from the Printful print-on-demand catalog, including category IDs, parent-child relationships, and image URLs. It accepts optional filter parameters such as a parent category ID, a title search string, and a result limit. All inputs are optional, and an empty request returns the default set of catalog categories.

### Use cases

- Building a multi-level e-commerce storefront navigation menu using parent and child category IDs.
- Retrieving category IDs to target product queries in [printful/search-products](search-products.md).
- Displaying category banner images and titles on a custom catalog browse screen.
- Searching for specific merchandise groupings using keyword title filters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printful/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum categories to return (default 50). |
| `parent_id` | number | No | Optional parent category ID (0 for top-level categories). |
| `query` | string | No | Optional case-insensitive title substring filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "catalog_position": 1,
      "id": 1,
      "image_url": "https://files.cdn.printful.com/o/upload/catalog_category/fb/fbf0cf796a5603666e85713ece1708a1_t?v=1764596927",
      "parent_id": 0,
      "title": "Men's clothing"
    }
  ],
  "matched": 179,
  "returned": 50,
  "total": 179,
  "url": "https://api.printful.com/categories"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[]` | List of category objects matching the request criteria. |
| `categories[].id` | Unique integer identifier for the catalog category. |
| `categories[].parent_id` | Integer identifier of the parent category, where 0 indicates a root-level category. |
| `categories[].title` | Plain text name of the category. |
| `categories[].image_url` | HTTPS URL pointing to the category thumbnail image. |
| `categories[].catalog_position` | Integer defining the display order of the category within the catalog. |
| `matched` | Total number of categories that matched the applied filter criteria. |
| `returned` | Count of category records returned in the current response. |
| `total` | Total number of categories available across the entire catalog. |

### Notes

- Set parent_id to 0 to fetch only top-level categories, or provide a category ID to fetch direct subcategories.
- The default response size is 50 categories, which can be modified using the limit parameter.
- The query parameter performs a case-insensitive substring search across category titles.
- Data comes from Printful Print-on-Demand Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printful/list-categories.json`](../../../catalog/models/printful/list-categories.json) · Store page: https://www.sandbase.ai/model/printful/list-categories
