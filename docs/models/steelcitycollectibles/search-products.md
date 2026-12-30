# Steel City Collectibles Search Products API: pricing, parameters and code examples

`steelcitycollectibles/search-products` · data API · Steel City Collectibles · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/steel-city-collectibles.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=steelcitycollectibles%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for a product or set name ('2025 topps chrome baseball', 'pokemon prismatic evolutions').

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=steelcitycollectibles%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=steelcitycollectibles%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "steelcitycollectibles/search-products", "query": "topps chrome"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('steelcitycollectibles/search-products', {'query': 'topps chrome'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("steelcitycollectibles/search-products", {
  "query": "topps chrome"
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
	result, err := c.Run(ctx, "steelcitycollectibles/search-products", sandbase.Params{
		"query": "topps chrome",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/steelcitycollectibles/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted www.steelcitycollectibles.com/search?q=... URL; its q, sort, page and oos parameters are used. Mutually exclusive with `query`.  |
| `page` | number |  | Result page, 1-based. Use `next_page` from the previous output to continue.  |
| `sort` | string |  | Sort order (the site's keys). Omitted: the site's default order (relevance).  |
| `query` | string |  | Search words.  |
| `include_out_of_stock` | boolean |  | Include sold-out products (the site's oos=true). Default false: in-stock and presale only, like the site.  |

## Details

This API performs keyword searches across the Steel City Collectibles catalog, returning paginated lists of trading card products, memorabilia, and supplies along with availability flags and pricing details. It accepts either a search query string or a full site search URL, with optional filters for pagination, sorting, and sold-out items.

### Use cases

- Locate specific sealed card boxes, cases, or packs by set name and year.
- Monitor upcoming release dates and presale status for newly announced sports card products.
- Look up product slugs to fetch complete item details using the product endpoint.
- Track in-stock inventory changes for high-demand collectible sets across search results.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/steelcitycollectibles/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "topps chrome"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_out_of_stock` | boolean | No | Include sold-out products (the site's oos=true). Default false: in-stock and presale only, like the site. |
| `page` | number | No | Result page, 1-based. Use `next_page` from the previous output to continue. |
| `query` | string | No | Search words. |
| `sort` | string | No | Sort order (the site's keys). Omitted: the site's default order (relevance). |
| `url` | string | No | A pasted www.steelcitycollectibles.com/search?q=... URL; its q, sort, page and oos parameters are used. Mutually exclusive with `query`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "include_out_of_stock": false,
  "next_page": 2,
  "observed_at_ms": 1798477549518,
  "page": 1,
  "products": [
    {
      "available": 0,
      "break_date": null,
      "breaker": null,
      "category": null,
      "configuration": "box",
      "id": 445738,
      "image": "https://www.steelcitycollectibles.com/storage/img/uploads/products/medium/Image-Mockups-00672799088.jpeg",
      "in_stock": false,
      "is_clearance": false,
      "is_group_break": false,
      "is_new": false,
      "list_price": null,
      "on_sale": false,
      "presale": true,
      "price": null,
      "regular_price": null,
      "release_date": "TBD",
      "reward_redemption_only": false,
      "sale_price": null,
      "sale_start": null,
      "slug": "2026-topps-chrome-football-logofractor-edition-box",
      "sport": "football",
      "title": "2026 Topps Chrome Football Logofractor Edition Box",
      "url": "https://www.steelcitycollectibles.com/i/2026-topps-chrome-football-logofractor-edition-box"
    }
  ],
  "query": "topps chrome",
  "sort": null,
  "sort_options": [
    {
      "key": "new",
      "label": "Newest Releases"
    }
  ],
  "source_url": "https://www.steelcitycollectibles.com/search?q=topps+chrome",
  "total_pages": 25,
  "total_results": 582
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of product items returned on the current page. |
| `next_page` | The 1-based index of the next page of results, or null if on the last page. |
| `total_results` | The total number of matching products across all pages for the query. |
| `total_pages` | The total number of result pages available. |
| `products[].id` | The unique numerical identifier for the product. |
| `products[].title` | The display name of the product including year, brand, configuration, and edition details. |
| `products[].slug` | The URL slug identifier used to query item specifics via [steelcitycollectibles/get-product](get-product.md). |
| `products[].available` | The quantity of units currently available for purchase. |
| `products[].presale` | Boolean indicator showing whether the item is a presale product that has not yet released. |
| `products[].release_date` | The expected product release date formatted as YYYY-MM-DD, or 'TBD' if unannounced. |

### Notes

- The `query` and `url` parameters are mutually exclusive; provide either a search string or a direct search URL.
- Out-of-stock items are omitted by default unless `include_out_of_stock` is explicitly set to true.
- Use the `slug` value from any result in `products[]` to retrieve full listing data with [steelcitycollectibles/get-product](get-product.md).
- Data comes from Steel City Collectibles and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/steelcitycollectibles/search-products.json`](../../../catalog/models/steelcitycollectibles/search-products.json) · Store page: https://www.sandbase.ai/model/steelcitycollectibles/search-products
