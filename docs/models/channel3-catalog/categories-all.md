# Channel3 Categories All API: pricing, parameters and code examples

`channel3-catalog/categories-all` · data API · Channel3 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/channel3.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=channel3-catalog%2Fcategories-all#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use to walk Channel3's category taxonomy, starting from the roots.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fcategories-all#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fcategories-all#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "channel3-catalog/categories-all"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('channel3-catalog/categories-all', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("channel3-catalog/categories-all", {});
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
	result, err := c.Run(ctx, "channel3-catalog/categories-all", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/channel3-catalog/categories-all` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `page_size` | number |  | Categories per page, 1 to 100. Default 20.  |
| `roots_only` | boolean |  | True for the top-level categories only.  |

## Details

This API retrieves Channel3's product taxonomy in paginated batches, including category titles, URL slugs, and hierarchy paths. It accepts optional parameters to filter for root categories only, navigate by page number, and set the batch size. It returns an array of category items alongside pagination metadata.

### Use cases

- Build category navigation menus and tree structures for an e-commerce storefront.
- Fetch top-level root categories to display broad shopping departments.
- Traverse the full catalog taxonomy to map external catalog categories to Channel3 categories.
- Extract category slugs and hierarchy breadcrumbs for URL routing and SEO metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/channel3-catalog/categories-all" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `roots_only` | boolean | No | True for the top-level categories only. |
| `page` | number | No | Page number, from 1. |
| `page_size` | number | No | Categories per page, 1 to 100. Default 20. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "has_children": true,
      "path": [
        {
          "slug": "animals-pet-supplies",
          "title": "Animals & Pet Supplies"
        }
      ],
      "slug": "animals-pet-supplies",
      "title": "Animals & Pet Supplies"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 11861
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | An array of product category objects returned for the requested page. |
| `items[].has_children` | A boolean indicating whether the category contains subcategories. |
| `items[].slug` | The unique, URL-safe string identifier for the category. |
| `items[].title` | The display name of the category. |
| `items[].path[]` | An ordered array of ancestor categories showing the hierarchical path from root to current category. |
| `items[].path[].slug` | The URL slug identifier for an individual category within the ancestry path. |
| `items[].path[].title` | The display title for an individual category within the ancestry path. |
| `page` | The current page number of the results, starting from 1. |
| `page_size` | The number of category items returned per page, defaulting to 20 with a maximum of 100. |
| `total` | The total number of categories available across all pages matching the query. |

### Notes

- Set `roots_only` to `true` to return only the top-level categories instead of the entire flattened hierarchy.
- Pagination uses `page` (starting at 1) and `page_size` (accepts values from 1 to 100, defaulting to 20).
- To search categories by keyword instead of paging the full taxonomy, use [channel3-catalog/categories-search](categories-search.md).
- For additional metadata on a specific category node, query [channel3-catalog/categories-details](categories-details.md).
- Data comes from Channel3 and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/channel3-catalog/categories-all.json`](../../../catalog/models/channel3-catalog/categories-all.json) · Store page: https://www.sandbase.ai/model/channel3-catalog/categories-all
