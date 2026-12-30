# idealo Germany Categories API: pricing, parameters and code examples

`idealo-de/categories` · data API · idealo Germany · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/idealo-germany.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=idealo-de%2Fcategories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse or resolve category ids for search_products.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=idealo-de%2Fcategories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=idealo-de%2Fcategories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "idealo-de/categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('idealo-de/categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("idealo-de/categories", {});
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
	result, err := c.Run(ctx, "idealo-de/categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/idealo-de/categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `parent_id` | string |  | Category id whose children to list. Omit for the top level. Pattern: ^[0-9]{1,10}$.  |

## Details

The idealo Germany Categories API retrieves the category navigation tree from idealo.de, returning either top-level categories or the direct subcategories of a specified parent. It accepts an optional numeric parent category ID to drill down into the taxonomy hierarchy.

### Use cases

- Discover valid category identifiers to filter queries in product search endpoints.
- Build a localized category navigation menu for an e-commerce catalog.
- Traverse the full idealo.de catalog structure from root departments down to leaf nodes.
- Map internal product taxonomies to idealo.de category IDs and URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/idealo-de/categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `parent_id` | string | No | Category id whose children to list. Omit for the top level. Pattern: ^[0-9]{1,10}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "child_count": 50,
      "id": "30311",
      "name": "Elektroartikel",
      "url": "https://www.idealo.de/preisvergleich/SubProductCategory/30311.html"
    }
  ],
  "country": "DE",
  "locale": "de_DE",
  "observed_at_ms": 1798473885631,
  "parent": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[]` | List of categories directly under the requested parent category, or top-level categories if no parent was specified. |
| `categories[].id` | Unique numerical identifier for the category as a string. |
| `categories[].name` | Display name of the category in German. |
| `categories[].child_count` | The total number of direct subcategories belonging to this category. |
| `categories[].url` | The canonical idealo.de web URL for the category page. |
| `country` | Two-letter ISO country code representing the marketplace region (e.g., 'DE'). |
| `locale` | Locale code indicating the language and regional format of the category data (e.g., 'de_DE'). |
| `observed_at_ms` | Timestamp in milliseconds since Unix epoch when the category snapshot was recorded. |
| `parent` | Metadata of the parent category requested, or null when viewing top-level categories. |

### Notes

- The `parent_id` parameter accepts a string of 1 to 10 digits; omit the parameter entirely to fetch root categories.
- The response returns only direct descendants rather than a fully expanded tree, requiring iterative calls to traverse multiple levels.
- Category IDs retrieved here can be passed as category filters into [idealo-de/search-products](search-products.md).
- Data comes from idealo Germany and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/idealo-de/categories.json`](../../../catalog/models/idealo-de/categories.json) · Store page: https://www.sandbase.ai/model/idealo-de/categories
