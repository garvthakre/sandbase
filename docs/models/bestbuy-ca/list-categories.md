# Best Buy Canada Product Categories API: pricing, parameters and code examples

`bestbuy-ca/list-categories` · data API · Best Buy Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/best-buy-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bestbuy-ca%2Flist-categories#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Getting the category_id for search_products.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bestbuy-ca%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bestbuy-ca%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bestbuy-ca/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bestbuy-ca/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bestbuy-ca/list-categories", {});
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
	result, err := c.Run(ctx, "bestbuy-ca/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bestbuy-ca/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `language` | string |  | Default en.  |
| `parent_id` | string |  | Category id, e.g. 20352 for laptops. Leave out for the departments.  |

## Details

This API retrieves top-level departments or child subcategories from Best Buy Canada. Each response returns category names, IDs, product counts, URLs, and hierarchical parent paths. It accepts an optional parent category ID to drill down into subcategories and an optional language parameter.

### Use cases

- Discovering valid category IDs to filter queries in product searches.
- Mapping and syncing the Best Buy Canada category taxonomy into an internal database.
- Tracking catalog size changes across departments using category product counts.
- Extracting localized category labels in either English or French.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bestbuy-ca/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Default en. |
| `parent_id` | string | No | Category id, e.g. 20352 for laptops. Leave out for the departments. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "category_id": "20001",
      "has_subcategories": true,
      "name": "Computers & Tablets",
      "product_count": 199450,
      "url": "https://www.bestbuy.ca/en-ca/category/computers-tablets/20001"
    }
  ],
  "category_id": "Departments",
  "count": 25,
  "language": "en",
  "name": "Departments",
  "observed_at_ms": 1798474224896,
  "parents": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_id` | Identifier or label of the queried category scope, such as 'Departments' for top-level listings. |
| `name` | Display name of the queried parent category or root level. |
| `count` | Total number of categories returned in the categories array. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the category information was captured. |
| `categories[].category_id` | Unique string identifier for the subcategory. |
| `categories[].name` | Localized display name of the subcategory. |
| `categories[].has_subcategories` | Boolean flag indicating whether further nested categories exist under this entry. |
| `categories[].product_count` | Total count of active products listed under this category. |
| `categories[].url` | Full canonical URL for the category page on bestbuy.ca. |

### Notes

- Omit parent_id to fetch top-level departments, or provide an existing category_id to inspect its child categories.
- Category identifiers from this endpoint can be passed directly to [bestbuy-ca/search-products](search-products.md) to narrow product searches.
- The language parameter accepts 'en' (default) or 'fr' to return names and URLs in English or French.
- Data comes from Best Buy Canada and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bestbuy-ca/list-categories.json`](../../../catalog/models/bestbuy-ca/list-categories.json) · Store page: https://www.sandbase.ai/model/bestbuy-ca/list-categories
