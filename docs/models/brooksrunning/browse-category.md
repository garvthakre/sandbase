# Brooks Running Category Products API: pricing, parameters and code examples

`brooksrunning/browse-category` · data API · Brooks Running · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brooks-running.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brooksrunning%2Fbrowse-category#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a category id such as mens-shoes-road-running-shoes (the category URL path with slashes replaced by hyphens, or a group_id from search results).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Fbrowse-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Fbrowse-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brooksrunning/browse-category", "category_id": "mens-shoes-road-running-shoes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brooksrunning/browse-category', {'category_id': 'mens-shoes-road-running-shoes'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brooksrunning/browse-category", {
  "category_id": "mens-shoes-road-running-shoes"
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
	result, err := c.Run(ctx, "brooksrunning/browse-category", sandbase.Params{
		"category_id": "mens-shoes-road-running-shoes",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brooksrunning/browse-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `gender` | string |  | Optional facet filter (filters[gender]).  |
| `sort_by` | string |  | Sort key as listed by the site's sort menu.  |
| `per_page` | number |  | Per page.  |
| `sort_order` | string |  | Sort order.  |
| `category_id` | string | yes | SFCC category id (cgid) / Constructor group_id, e.g. mens-shoes-road-running-shoes. Pattern: ^[a-z0-9][a-z0-9-]{0,120}$.  |

## Details

Returns product listings, available facets, and child groups for a specific Brooks Running category in the United States catalog. It requires a category identifier, corresponding to the category URL path formatted with hyphens or a group ID, and supports optional filtering and pagination parameters.

### Use cases

- Populate an e-commerce category page with matching shoes and apparel.
- Extract category-level filter facets like shoe size, width, and color counts.
- Monitor inventory counts and product additions across specific running categories.
- Map category group hierarchies to external catalog taxonomies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brooksrunning/browse-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_id": "mens-shoes-road-running-shoes"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | string | Yes | SFCC category id (cgid) / Constructor group_id, e.g. mens-shoes-road-running-shoes. Pattern: ^[a-z0-9][a-z0-9-]{0,120}$. |
| `gender` | string | No | Optional facet filter (filters[gender]). |
| `page` | number | No | Page. |
| `per_page` | number | No | Per page. |
| `sort_by` | string | No | Sort key as listed by the site's sort menu. |
| `sort_order` | string | No | Sort order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": {
    "count": 23,
    "id": "mens-shoes-road-running-shoes",
    "name": "Men's road-running shoes"
  },
  "category_id": "mens-shoes-road-running-shoes",
  "count": 23,
  "currency": "USD",
  "exact_match_count": 23,
  "facets": [
    {
      "display_name": "Shoe Size",
      "name": "size_Shoe",
      "options": [
        {
          "count": 2,
          "display_name": "5.0",
          "value": "5.0"
        }
      ],
      "type": "multiple"
    }
  ],
  "groups": [],
  "market": "us",
  "next_page": null,
  "observed_at_ms": 1798474498119,
  "page": 1,
  "per_page": 24,
  "related_searches": [],
  "results": [
    {
      "description": "Our most trusted support shoe keeps you running and walking comfortably day after day. The Adrenaline GTS 26 features support technology, engineered to suppo...",
      "features": [
        {
          "name": "productFeatures",
          "values": [
            "locked-in fit"
          ]
        }
      ],
      "gender": "mens",
      "group_ids": [
        "featured-solutions"
      ],
      "image_url": "https://www.brooksrunning.com/on/demandware.static/-/Sites-brooks-master-catalog/default/dwb5bfb399/original/110509/110509-079-l-adrenaline-gts-26-mens-dynam...",
      "matched": true,
      "name": "Adrenaline GTS 26",
      "pid": "110509",
      "style_number": 110509,
      "url": "https://www.brooksrunning.com/en_us/mens/shoes/road-running-shoes/adrenaline-gts-26/1105091D079.110.html",
      "variation_count": 50,
      "variation_id": "1105091D079.110"
    }
  ],
  "sort_by": "relevance",
  "sort_options": [
    {
      "display_name": "Recommended for you",
      "selected": true,
      "sort_by": "relevance",
      "sort_order": "descending"
    }
  ],
  "sort_order": "descending",
  "total": 23
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category.id` | The category identifier matched to the requested browse category. |
| `count` | The total number of products returned for the active query and filters. |
| `facets[].name` | Machine-readable attribute key used to filter category results, such as size_Shoe or width. |
| `facets[].options[].count` | Total matching products available under the specific facet option value. |
| `results[].pid` | Unique master product identifier for the item. |
| `results[].features[].values` | Array of descriptive specification values associated with a feature key, such as surface or product type. |
| `results[].url` | Canonical web URL pointing to the product display page on Brooks Running. |
| `sort_options[].sort_by` | The sort key value that can be supplied in the sort_by request parameter. |

### Notes

- The category_id must match the pattern ^[a-z0-9][a-z0-9-]{0,120}$ and is derived from category URL paths by replacing slashes with hyphens.
- Pagination is handled with page and per_page parameters; next_page is null when no further results exist.
- If category identifiers are unknown, discover group_ids via [brooksrunning/search-products](search-products.md), or retrieve full individual item specs via [brooksrunning/product-detail](product-detail.md).
- Data comes from Brooks Running and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brooksrunning/browse-category.json`](../../../catalog/models/brooksrunning/browse-category.json) · Store page: https://www.sandbase.ai/model/brooksrunning/browse-category
