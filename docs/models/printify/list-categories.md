# Printify POD Product & Catalog Categories API: pricing, parameters and code examples

`printify/list-categories` · data API · Printify POD Product & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printify-pod-product.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printify%2Flist-categories#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Browsing Printify apparel, accessories, and home-living catalog category paths.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printify%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printify%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printify/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printify/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printify/list-categories", {});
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
	result, err := c.Run(ctx, "printify/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printify/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum categories to return (default 50).  |
| `query` | string |  | Optional category or subcategory substring filter.  |

## Details

This API returns categories and subcategories from the Printify product catalog along with their parent slugs and paths. It accepts an optional search substring to filter categories and an optional limit to control the number of returned entries.

### Use cases

- Building category navigation menus for custom print-on-demand storefronts.
- Mapping external product catalog taxonomies to Printify category paths.
- Searching for available subcategories within apparel or home accessories.
- Resolving category URLs before querying catalog blueprints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printify/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum categories to return (default 50). |
| `query` | string | No | Optional category or subcategory substring filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "name": "Sweatshirts",
      "parent": "mens-clothing",
      "path": "mens-clothing/sweatshirts",
      "url": "https://printify.com/app/products/mens-clothing/sweatshirts"
    }
  ],
  "matched": 65,
  "returned": 50,
  "total": 65,
  "url": "https://printify.com/sitemaps/sitemap/sitemap-categories.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[]` | List of category and subcategory records. |
| `categories[].name` | Human-readable name of the category or subcategory. |
| `categories[].parent` | Slug identifier for the parent category. |
| `categories[].path` | Forward-slash separated hierarchical path for the category. |
| `categories[].url` | Direct URL to the category product listing page on Printify. |
| `matched` | Total number of categories matching the query filter. |
| `returned` | Number of category records returned in this response. |
| `total` | Total count of all categories available in the catalog. |
| `url` | URL of the category sitemap referenced for the catalog hierarchy. |

### Notes

- The `limit` parameter controls how many categories are returned, defaulting to 50.
- The `query` parameter performs a substring filter against category names and paths.
- Category paths retrieved here can be used to narrow product searches in [printify/search-blueprints](search-blueprints.md).
- Data comes from Printify POD Product & and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printify/list-categories.json`](../../../catalog/models/printify/list-categories.json) · Store page: https://www.sandbase.ai/model/printify/list-categories
