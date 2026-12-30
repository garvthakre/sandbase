# Brooks Running Search Products API: pricing, parameters and code examples

`brooksrunning/search-products` · data API · Brooks Running · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brooks-running.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brooksrunning%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for a free-text query such as 'ghost' or 'trail shoes'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brooksrunning/search-products", "query": "ghost"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brooksrunning/search-products', {'query': 'ghost'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brooksrunning/search-products", {
  "query": "ghost"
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
	result, err := c.Run(ctx, "brooksrunning/search-products", sandbase.Params{
		"query": "ghost",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brooksrunning/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Search text, 1-200 characters.  |
| `gender` | string |  | Optional facet filter (filters[gender]).  |
| `sort_by` | string |  | Sort key as listed by the site's sort menu.  |
| `per_page` | number |  | Per page.  |
| `sort_order` | string |  | Sort order.  |

## Details

This API executes text queries across the Brooks Running product catalog. It accepts a search query string along with optional pagination, sorting, and gender facet filters. The response returns matching products, available facet counts, related search terms, and category group mappings.

### Use cases

- Building an e-commerce catalog search bar for footwear and running apparel.
- Collecting product identifiers to query detailed specifications and stock status.
- Displaying dynamic search filters such as shoe sizes, product types, and genders.
- Discovering related search queries to suggest alternative terms to shoppers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brooksrunning/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "ghost"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `gender` | string | No | Optional facet filter (filters[gender]). |
| `page` | number | No | Page. |
| `per_page` | number | No | Per page. |
| `query` | string | Yes | Search text, 1-200 characters. |
| `sort_by` | string | No | Sort key as listed by the site's sort menu. |
| `sort_order` | string | No | Sort order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "currency": "USD",
  "exact_match_count": 27,
  "facets": [
    {
      "display_name": "Product gender",
      "name": "gender",
      "options": [
        {
          "count": 10,
          "display_name": "Women",
          "value": "womens"
        }
      ],
      "type": "multiple"
    }
  ],
  "groups": [
    {
      "count": 27,
      "id": "global-search",
      "name": "Global Search Hidden"
    }
  ],
  "market": "us",
  "next_page": 2,
  "observed_at_ms": 1798474500638,
  "page": 1,
  "per_page": 24,
  "query": "ghost",
  "related_searches": [
    "adrenaline"
  ],
  "results": [
    {
      "description": "The Ghost 18 is perfect for beginner or experienced runners who want a reliable, comfortable shoe for daily use. Get in the zone on long runs, recovery runs,...",
      "features": [
        {
          "name": "productFeatures",
          "values": [
            "lightweight feel"
          ]
        }
      ],
      "gender": "womens",
      "group_ids": [
        "featured-color-story"
      ],
      "image_url": "https://www.brooksrunning.com/on/demandware.static/-/Sites-brooks-master-catalog/default/dw5f4c1d87/original/120482/120482-087-l-ghost-18-womens-road-shoes.png",
      "matched": true,
      "name": "Ghost 18",
      "pid": "120482",
      "style_number": 120482,
      "url": "https://www.brooksrunning.com/en_us/womens/shoes/road-running-shoes/ghost-18/1204821B087.085.html",
      "variation_count": 50,
      "variation_id": "1204821B087.085"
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
  "total": 27
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of products matching the search query across all pages. |
| `results[].pid` | Unique product identifier string used to request product details, reviews, or questions. |
| `results[].name` | Full name of the product. |
| `results[].image_url` | Direct URL to the main product image asset. |
| `results[].group_ids` | List of category identifiers associated with the product. |
| `facets[].options[].count` | Total number of matching products that fit the specific facet filter value. |
| `related_searches` | Array of alternative or suggested search terms related to the current query. |
| `next_page` | Integer indicating the next page number, or null when viewing the final page. |

### Notes

- The search query string must be between 1 and 200 characters.
- Product entries in the search response do not contain price information; use the returned pid with [brooksrunning/product-detail](product-detail.md) to retrieve pricing.
- Pagination is configured via the page and per_page parameters, with next_page signaling if additional records exist.
- Category values in group_ids can be queried using [brooksrunning/browse-category](browse-category.md) to retrieve full category listings.
- Data comes from Brooks Running and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brooksrunning/search-products.json`](../../../catalog/models/brooksrunning/search-products.json) · Store page: https://www.sandbase.ai/model/brooksrunning/search-products
