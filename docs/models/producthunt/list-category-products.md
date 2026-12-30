# Product Hunt List Category Products API: pricing, parameters and code examples

`producthunt/list-category-products` · data API · Product Hunt · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/product-hunt.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=producthunt%2Flist-category-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List products, review counts, and category metadata from Product Hunt by category slug or URL with optional sorting and pagination parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=producthunt%2Flist-category-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=producthunt%2Flist-category-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "producthunt/list-category-products", "category": "ai-meeting-notetakers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('producthunt/list-category-products', {'category': 'ai-meeting-notetakers'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("producthunt/list-category-products", {
  "category": "ai-meeting-notetakers"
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
	result, err := c.Run(ctx, "producthunt/list-category-products", sandbase.Params{
		"category": "ai-meeting-notetakers",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/producthunt/list-category-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `sort` | string |  | Sort.  |
| `category` | string | yes | Category slug like `ai-meeting-notetakers` or a https://www.producthunt.com/categories/... URL.  |

## Details

This API returns products listed under a specific Product Hunt category along with category metadata and the overall product count. It requires a category slug or category URL, and accepts optional parameters for pagination and sorting.

### Use cases

- List the highest-rated or most-followed tools within a software niche.
- Monitor recently launched or trending products in a specific industry vertical.
- Benchmark competitor review counts and ratings across product categories.
- Populate category directories or comparison pages with structured product data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/producthunt/list-category-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "ai-meeting-notetakers"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Category slug like `ai-meeting-notetakers` or a https://www.producthunt.com/categories/... URL. |
| `page` | number | No | Page. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": {
    "description": "AI notetakers capture meetings, calls, and voice memos, then transcribe, summarize, and extract tasks for teams, sellers, and learners across tools and langu...",
    "name": "AI notetakers",
    "parent": {
      "name": "Productivity",
      "slug": "productivity"
    },
    "slug": "ai-meeting-notetakers",
    "url": "https://www.producthunt.com/categories/ai-meeting-notetakers"
  },
  "observed_at_ms": 1798474170573,
  "page": 1,
  "products": [
    {
      "followers_count": 4094,
      "id": "471885",
      "logo_url": "https://ph-files.imgix.net/1d94b262-dcbf-444d-b187-f25fabb01d54.jpeg",
      "name": "Fathom",
      "no_longer_online": false,
      "rating": 4.95,
      "reviews_count": 316,
      "slug": "fathom",
      "tagline": "AI notetaking that is out of this world.",
      "url": "https://www.producthunt.com/products/fathom",
      "website_url": "https://www.fathom.ai/?utm_campaign=directories&utm_source=producthunt&utm_medium=referral&utm_content=mainlisting"
    }
  ],
  "sort": "best_rated",
  "total": 1379
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category.name` | Display name of the Product Hunt category. |
| `category.parent.slug` | URL slug of the broader parent category, such as productivity. |
| `total` | Total count of products cataloged in this category. |
| `products[].id` | Unique Product Hunt identifier for the product. |
| `products[].name` | Display name of the product. |
| `products[].rating` | Average user rating on a 5-point scale. |
| `products[].reviews_count` | Total number of reviews submitted for the product. |
| `products[].followers_count` | Number of Product Hunt users following the product. |
| `products[].no_longer_online` | Boolean flag indicating if the product has been marked as offline or discontinued. |
| `products[].website_url` | External URL linking to the product's official website. |

### Notes

- The category parameter accepts either a raw slug (e.g., `ai-meeting-notetakers`) or a full Product Hunt category URL.
- Results return 20 products per page; use the `page` parameter to navigate further results up to the value in `total`.
- Supported `sort` options include `best_rated`, `highest_rated`, `most_followed`, `most_recent`, `recent_launches`, `trending`, and `top_free`.
- To find items by keyword across all categories instead of filtering by category, use [producthunt/search-products](search-products.md).
- Data comes from Product Hunt and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/producthunt/list-category-products.json`](../../../catalog/models/producthunt/list-category-products.json) · Store page: https://www.sandbase.ai/model/producthunt/list-category-products
