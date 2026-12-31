# Aritzia US Product Search API: pricing, parameters and code examples

`aritzia/search` · data API · Aritzia US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aritzia-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aritzia%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Aritzia US products and facets by query, category, brand, size, or color. Get color-level records with in-stock sizes, pricing, and image links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aritzia%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aritzia%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aritzia/search", "query": "dress"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aritzia/search', {'query': 'dress'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aritzia/search", {
  "query": "dress"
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
	result, err := c.Run(ctx, "aritzia/search", sandbase.Params{
		"query": "dress",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aritzia/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page; return next_page from a previous result.  |
| `size` | string |  | Size run facet value, e.g. 4, M, 27.  |
| `brand` | string |  | Brand facet value exactly as the site spells it, e.g. Babaton, Wilfred, Tna.  |
| `color` | string |  | Refinement color facet value, e.g. Black, Purple, Neutral.  |
| `query` | string |  | Search text, e.g. satin dress. Omit to browse a category.  |
| `country` | string |  | Country.  |
| `on_sale` | boolean |  | true restricts to marked-down products.  |
| `category` | string |  | Algolia categories facet id, e.g. dresses, sweaters, t-babaton. Same as the last path segment of a category URL. Pattern: ^[a-z0-9][a-z0-9-]{0,80}$.  |
| `language` | string |  | Language.  |
| `hits_per_page` | number |  | Hits per page.  |

## Details

This API searches and browses products on the Aritzia US catalog and returns paginated, color-level product records along with facet counts. It accepts text search queries, category slugs, and structured filters for brand, color, size, and markdown status. Each result includes pricing ranges, in-stock sizes, image links, and customer review scores.

### Use cases

- Search for clothing items using text queries such as 'satin dress'.
- Browse product categories like 'sweaters' or 'dresses' filtered by brand and size.
- List on-sale inventory across specific colors and product categories.
- Collect master product IDs to fetch detailed product specifications from [aritzia/product](product.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aritzia/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "dress"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand` | string | No | Brand facet value exactly as the site spells it, e.g. Babaton, Wilfred, Tna. |
| `category` | string | No | Algolia categories facet id, e.g. dresses, sweaters, t-babaton. Same as the last path segment of a category URL. Pattern: ^[a-z0-9][a-z0-9-]{0,80}$. |
| `color` | string | No | Refinement color facet value, e.g. Black, Purple, Neutral. |
| `country` | string | No | Country. |
| `hits_per_page` | number | No | Hits per page. |
| `language` | string | No | Language. |
| `on_sale` | boolean | No | true restricts to marked-down products. |
| `page` | number | No | 0-based page; return next_page from a previous result. |
| `query` | string | No | Search text, e.g. satin dress. Omit to browse a category. |
| `size` | string | No | Size run facet value, e.g. 4, M, 27. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 24,
  "country": "US",
  "facets": {
    "brands": [
      {
        "count": 1459,
        "value": "Aritzia"
      }
    ],
    "categories": [
      {
        "count": 2245,
        "value": "sale"
      }
    ],
    "colors": [
      {
        "count": 423,
        "value": "Blue"
      }
    ],
    "on_sale": [
      {
        "count": 2204,
        "value": "true"
      }
    ],
    "sizes": [
      {
        "count": 196,
        "value": "XL"
      }
    ]
  },
  "filters": {
    "brand": null,
    "color": null,
    "on_sale": null,
    "size": null
  },
  "hits_per_page": 24,
  "language": "en",
  "next_page": 1,
  "observed_at_ms": 1798477525727,
  "page": 0,
  "query": "dress",
  "results": [
    {
      "brand": "Aritzia",
      "categories": [
        "printed-dresses"
      ],
      "color_id": "37627",
      "color_name": "CACAO NIB BROWN",
      "image_url": "https://assets.aritzia.com/image/upload/q_auto,f_auto,dpr_auto,w_1920/f26_a08_131185_37627_off_a",
      "master_id": "131185",
      "name": "Refine Shine™ Audience Mini Halter Dress",
      "object_id": "131185-37627",
      "on_sale": true,
      "orderable": true,
      "price": {
        "currency": "USD",
        "current_max": 138,
        "current_min": 54.99,
        "discount_percent": 60
      },
      "rating": 4,
      "review_count": 81,
      "size_run": [
        "00"
      ],
      "sizes_in_stock": [
        "00"
      ],
      "url": "https://www.aritzia.com/us/en/product/refine-shine%E2%84%A2-audience-mini-halter-dress/131185.html?color=37627"
    }
  ],
  "total_hits": 391,
  "total_pages": 17
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_hits` | Total number of matching product variants found for the query and filters. |
| `results[].master_id` | Identifier for the parent product style. |
| `results[].color_id` | Numeric code identifying the specific color variant. |
| `results[].price.current_min` | Lowest active selling price for the item in USD. |
| `results[].price.discount_percent` | Markdown percentage relative to the original price. |
| `results[].sizes_in_stock` | List of size labels currently available to purchase. |
| `results[].rating` | Average customer review rating on a 5-point scale. |
| `facets.brands[].value` | Brand name available as a filter value. |

### Notes

- Pagination is zero-based; pass the value of `next_page` into the `page` parameter to fetch subsequent results.
- Omit the `query` parameter when browsing directly by a `category` slug.
- Query suggestions can be retrieved prior to search using [aritzia/suggest](suggest.md).
- Use the `master_id` field with [aritzia/product](product.md) to fetch complete item details, materials, and care instructions.
- Data comes from Aritzia US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aritzia/search.json`](../../../catalog/models/aritzia/search.json) · Store page: https://www.sandbase.ai/model/aritzia/search
