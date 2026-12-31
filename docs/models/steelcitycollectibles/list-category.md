# Steel City Collectibles Category Listings API: pricing, parameters and code examples

`steelcitycollectibles/list-category` · data API · Steel City Collectibles · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/steel-city-collectibles.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=steelcitycollectibles%2Flist-category#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse a department instead of searching: 'all 2025 baseball boxes and cases, cheapest first'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=steelcitycollectibles%2Flist-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=steelcitycollectibles%2Flist-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "steelcitycollectibles/list-category", "category": "baseball-cards"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('steelcitycollectibles/list-category', {'category': 'baseball-cards'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("steelcitycollectibles/list-category", {
  "category": "baseball-cards"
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
	result, err := c.Run(ctx, "steelcitycollectibles/list-category", sandbase.Params{
		"category": "baseball-cards",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/steelcitycollectibles/list-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted www.steelcitycollectibles.com/c/... URL; its filter, sort and page parameters are used. Mutually exclusive with `category`.  |
| `page` | number |  | Result page, 1-based. Use `next_page` from the previous output to continue.  |
| `sort` | string |  | Sort order (the site's keys). Omitted: the site's default order.  |
| `filters` | object |  | Filter key -> option code(s), as the page's `filters` reports them (year: '2025', configuration: ['box','case'], availability: 'in_stock', game: 'pokemon', price: '50-150'). Multiple codes for one key are OR-ed. Values…  |
| `category` | string |  | Category slug from /c/{category} (baseball-cards, basketball-cards, football-cards, hockey-cards, gaming-cards, non-sport-cards, other-sports-cards, autographs, supplies, ...), optionally with a /{subcategory} segment.…  |

## Details

This API retrieves a single page of product listings from a Steel City Collectibles category or subcategory, along with pricing, stock status, and available search filters. Requests require either a category slug such as 'baseball-cards' or a complete site category URL. You can also supply filter parameters, sort options, and page numbers to refine the returned collection.

### Use cases

- List all available boxes and cases within a specific trading card department.
- Filter sports cards by release year and availability status to monitor preorders.
- Sort trading card gaming categories by price to identify budget items.
- Extract available department-level filter options and codes to power dynamic navigation menus.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/steelcitycollectibles/list-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "baseball-cards"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category slug from /c/{category} (baseball-cards, basketball-cards, football-cards, hockey-cards, gaming-cards, non-sport-cards, other-sports-cards, autographs, supplies, ...), optionally with a /{subcategory} segment. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*(/[a-z0-9]+(-[a-z0-9]+)*)?$. |
| `filters` | object | No | Filter key -> option code(s), as the page's `filters` reports them (year: '2025', configuration: ['box','case'], availability: 'in_stock', game: 'pokemon', price: '50-150'). Multiple codes for one key are OR-ed. Values must be strings or arrays of strings. |
| `page` | number | No | Result page, 1-based. Use `next_page` from the previous output to continue. |
| `sort` | string | No | Sort order (the site's keys). Omitted: the site's default order. |
| `url` | string | No | A pasted www.steelcitycollectibles.com/c/... URL; its filter, sort and page parameters are used. Mutually exclusive with `category`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "applied_filters": {},
  "category": "baseball-cards",
  "count": 36,
  "filters": [
    {
      "key": "year",
      "name": "Year",
      "options": [
        {
          "active": false,
          "code": "2026",
          "name": "2026"
        }
      ]
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798477545086,
  "page": 1,
  "products": [
    {
      "available": 1,
      "break_date": null,
      "breaker": null,
      "category": null,
      "configuration": "case",
      "id": 447873,
      "image": "https://www.steelcitycollectibles.com/storage/img/uploads/products/medium/Single-Image-Editor-00211301735.jpeg",
      "in_stock": true,
      "is_clearance": false,
      "is_group_break": false,
      "is_new": false,
      "list_price": null,
      "on_sale": false,
      "presale": true,
      "price": 2699.95,
      "regular_price": 2699.95,
      "release_date": "2027-01-20",
      "reward_redemption_only": false,
      "sale_price": null,
      "sale_start": null,
      "slug": "2026-panini-select-baseball-hobby-12-box-case",
      "sport": "baseball",
      "title": "2026 Panini Select Baseball Hobby 12-Box Case",
      "url": "https://www.steelcitycollectibles.com/i/2026-panini-select-baseball-hobby-12-box-case"
    }
  ],
  "sort": null,
  "sort_options": [
    {
      "key": "new",
      "label": "Newest Releases"
    }
  ],
  "source_url": "https://www.steelcitycollectibles.com/c/baseball-cards",
  "title": "Baseball Cards",
  "total_pages": 16,
  "total_results": 572
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The category or subcategory slug matching the site path. |
| `count` | The number of products returned on the current response page. |
| `total_results` | The total number of products matching the category and active filters across all pages. |
| `next_page` | The integer for the subsequent results page, or null if on the last page. |
| `filters[].key` | The internal attribute key used to pass this filter into subsequent requests. |
| `filters[].options[].code` | The exact value code to provide inside the filters object for this option. |
| `products[].id` | The unique integer identifier for the product on Steel City Collectibles. |
| `products[].price` | The current selling price of the item in USD. |
| `products[].available` | The quantity of units currently available for purchase. |
| `products[].release_date` | The scheduled or actual release date of the product in YYYY-MM-DD format. |

### Notes

- Provide either `category` or a full category `url`, as the two parameters are mutually exclusive.
- Pagination is 1-based; advance through the category by supplying the integer returned in `next_page` to the `page` request parameter.
- The `filters` map accepts single string codes or arrays of strings, which are evaluated as an OR query for that specific attribute key.
- Use [steelcitycollectibles/get-product](get-product.md) to fetch complete item details using the item's `id` or `slug`.
- Data comes from Steel City Collectibles and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/steelcitycollectibles/list-category.json`](../../../catalog/models/steelcitycollectibles/list-category.json) · Store page: https://www.sandbase.ai/model/steelcitycollectibles/list-category
