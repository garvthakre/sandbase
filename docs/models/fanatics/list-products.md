# Fanatics US Product Catalog API: pricing, parameters and code examples

`fanatics/list-products` · data API · Fanatics US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fanatics-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fanatics%2Flist-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use when the user wants a team's or league's gear or a department within it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fanatics%2Flist-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fanatics%2Flist-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fanatics/list-products", "url": "https://www.fanatics.com/nba/atlanta-hawks/sweatshirts/o-9192+t-69708339+d-0844238+z-8-1169713792"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fanatics/list-products', {'url': 'https://www.fanatics.com/nba/atlanta-hawks/sweatshirts/o-9192+t-69708339+d-0844238+z-8-1169713792'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fanatics/list-products", {
  "url": "https://www.fanatics.com/nba/atlanta-hawks/sweatshirts/o-9192+t-69708339+d-0844238+z-8-1169713792"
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
	result, err := c.Run(ctx, "fanatics/list-products", sandbase.Params{
		"url": "https://www.fanatics.com/nba/atlanta-hawks/sweatshirts/o-9192+t-69708339+d-0844238+z-8-1169713792",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fanatics/list-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.fanatics.com listing URL or path (from a facet option, breadcrumb or the address bar). Mutually exclusive with the id inputs.  |
| `page` | number |  | 1-based page number (the site's pageNumber).  |
| `sort` | string |  | Sort order (the site's sortOption values).  |
| `team_id` | number |  | Fanatics team id (the t- segment), e.g. 3356 = Atlanta Hawks; from list_teams.  |
| `league_id` | number |  | Fanatics league/org id (the o- segment), e.g. 23 = NBA, 25 = NFL, 19 = MLB, 5 = College.  |
| `page_size` | number |  | Products per page (the site's pageSize). The storefront UI offers 24, 48, 72 and 96.  |
| `department_id` | number |  | Fanatics department id (the d- segment), e.g. 8019 = Sweatshirts; from a facet option of type d.  |
| `include_facets` | boolean |  | Include the site's facet groups (leagues, departments, players, brands, price bands) with their option URLs. Set false for a smaller result when only the products matter.  |

## Details

This API retrieves a single page of product listings from Fanatics US along with active filter selections, breadcrumb navigation, and available facets. It accepts either a direct Fanatics listing URL or a combination of site identifiers including league, team, and department IDs. Responses include product metadata, images, and USD pricing.

### Use cases

- Listing all available merchandise for a specific team or league.
- Drilling down into department-specific catalogs like team sweatshirts or jerseys.
- Following facet URLs returned by search results to apply sub-department and gender filters.
- Monitoring markdown percentages and sale prices across a team's inventory.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fanatics/list-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.fanatics.com/nba/atlanta-hawks/sweatshirts/o-9192+t-69708339+d-0844238+z-8-1169713792"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `department_id` | number | No | Fanatics department id (the d- segment), e.g. 8019 = Sweatshirts; from a facet option of type d. |
| `include_facets` | boolean | No | Include the site's facet groups (leagues, departments, players, brands, price bands) with their option URLs. Set false for a smaller result when only the products matter. |
| `league_id` | number | No | Fanatics league/org id (the o- segment), e.g. 23 = NBA, 25 = NFL, 19 = MLB, 5 = College. |
| `page` | number | No | 1-based page number (the site's pageNumber). |
| `page_size` | number | No | Products per page (the site's pageSize). The storefront UI offers 24, 48, 72 and 96. |
| `sort` | string | No | Sort order (the site's sortOption values). |
| `team_id` | number | No | Fanatics team id (the t- segment), e.g. 3356 = Atlanta Hawks; from list_teams. |
| `url` | string | No | A www.fanatics.com listing URL or path (from a facet option, breadcrumb or the address bar). Mutually exclusive with the id inputs. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumb": [
    {
      "key": "o",
      "name": "NBA",
      "url": "https://www.fanatics.com/nba/o-1370+z-938737729-293541727"
    }
  ],
  "canonical_url": "https://www.fanatics.com/nba/atlanta-hawks/sweatshirts/o-9192+t-69708339+d-0844238+z-8-1169713792",
  "count": 24,
  "country": "US",
  "currency": "USD",
  "facets": [
    {
      "options": [],
      "title": "Sizes",
      "type": null
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798477563756,
  "page": 1,
  "page_size": 24,
  "page_type": "DLP",
  "products": [
    {
      "brand": "Nike",
      "categories": [
        "Sweatshirts"
      ],
      "colors": [],
      "few_left": false,
      "image_url": "https://fanatics.frgimages.com/atlanta-hawks/mens-nike-black-atlanta-hawks-2026/27-specter-edition-standard-issue-fleece-hoodie_ss5_p-203909737+u-8vri23k08ut...",
      "is_customized": false,
      "price": {
        "clearance": 114.99,
        "discount": 114.99,
        "label": "NONE",
        "markdown_percent": 0,
        "regular": 114.99,
        "sale": 114.99
      },
      "product_id": "203909737",
      "product_tags": [
        "2026 NBA Nike Specter"
      ],
      "ready_to_ship": true,
      "title": "Atlanta Hawks Nike 2026/27 Specter Edition Standard Issue Fleece Hoodie - Black",
      "url": "https://www.fanatics.com/nba/atlanta-hawks/-atlanta-hawks-nike-2026/27-specter-edition-standard-issue-fleece-hoodie-black/o-5714+t-58473895+p-131158414166+z-...",
      "web_go_live_date": "2026-11-30"
    }
  ],
  "query": null,
  "selections": [
    {
      "id": "23",
      "key": "o",
      "name": "NBA"
    }
  ],
  "sort": "TopSellers",
  "total_count": 162,
  "total_count_capped": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].product_id` | Fanatics catalog identifier for the product. |
| `products[].price.sale` | Current checkout price in USD. |
| `products[].price.markdown_percent` | Discount percentage calculated against the regular retail price. |
| `products[].ready_to_ship` | Boolean flag indicating if the product is in stock and available for immediate dispatch. |
| `facets[].options[].url` | Filter URL string that can be passed directly back into the url parameter to apply that facet. |
| `selections[].id` | Site identifier string for an actively applied category, team, or league filter. |
| `breadcrumb[].name` | Display name of a category or hierarchy level in the current navigation path. |
| `total_count` | Total number of products available under the current category and facet selections. |
| `next_page` | Next 1-based page number, or null if no further results exist. |

### Notes

- The url parameter is mutually exclusive with individual id parameters; team IDs can be obtained using [fanatics/list-teams](list-teams.md).
- Pagination is 1-based, and page_size supports values corresponding to storefront defaults (24, 48, 72, and 96).
- Set include_facets to false to reduce payload size when filter options are not required.
- Individual product identifiers from products[].product_id can be queried in [fanatics/get-product](get-product.md) for complete item details.
- Data comes from Fanatics US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fanatics/list-products.json`](../../../catalog/models/fanatics/list-products.json) · Store page: https://www.sandbase.ai/model/fanatics/list-products
