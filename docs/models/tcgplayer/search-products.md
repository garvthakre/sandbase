# TCGplayer US Search Products API: pricing, parameters and code examples

`tcgplayer/search-products` · data API · TCGplayer US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tcgplayer-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tcgplayer%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find a productId by name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tcgplayer/search-products", "product_line": "pokemon", "query": "charizard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tcgplayer/search-products', {'product_line': 'pokemon', 'query': 'charizard'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tcgplayer/search-products", {
  "product_line": "pokemon",
  "query": "charizard"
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
	result, err := c.Run(ctx, "tcgplayer/search-products", sandbase.Params{
		"product_line": "pokemon",
		"query": "charizard",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tcgplayer/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `set` | string |  | Set url name from sets (url_name) or the setName facet, e.g. me-30th-celebration. Requires product_line. Pattern: ^[a-z0-9-]+$.  |
| `page` | number |  | 1-based page number; default 1.  |
| `size` | number |  | Products per page, 1-48; default 24 (what the site uses).  |
| `query` | string |  | Free-text search, 1-200 characters.  |
| `product_line` | string |  | Product line url name from product_lines or the productLineName facet, e.g. pokemon, magic, yugioh. Pattern: ^[a-z0-9-]+$.  |
| `product_type` | string |  | Restrict to single cards or sealed products.  |

## Details

This endpoint searches the TCGplayer US catalog by text query, game product line, set name, and product type. It returns matching products with current pricing metrics, listing counts, and filterable search facets. Requests require at least one search parameter: query, product_line, or set.

### Use cases

- Locate a specific card or product to retrieve its unique product_id.
- Monitor current market, median, and lowest available prices across matching products.
- Browse all cards or sealed items within a specific trading card game set.
- Inspect catalog facet counts such as card types, conditions, and energy types for a search query.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tcgplayer/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_line": "pokemon", "query": "charizard"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number; default 1. |
| `product_line` | string | No | Product line url name from product_lines or the productLineName facet, e.g. pokemon, magic, yugioh. Pattern: ^[a-z0-9-]+$. |
| `product_type` | string | No | Restrict to single cards or sealed products. |
| `query` | string | No | Free-text search, 1-200 characters. |
| `set` | string | No | Set url name from sets (url_name) or the setName facet, e.g. me-30th-celebration. Requires product_line. Pattern: ^[a-z0-9-]+$. |
| `size` | number | No | Products per page, 1-48; default 24 (what the site uses). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "algorithm": "sales_dismax",
  "country": "US",
  "currency": "USD",
  "facets": [
    {
      "name": "cardType",
      "options": [
        {
          "active": false,
          "count": 214,
          "url_value": "Pokemon",
          "value": "Pokemon"
        }
      ]
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798477189246,
  "page": 1,
  "product_line": "pokemon",
  "product_type": null,
  "products": [
    {
      "image_url": "https://tcgplayer-cdn.tcgplayer.com/product/654213_in_1000x1000.jpg",
      "lowest_price": 5.99,
      "lowest_price_with_shipping": 217.92,
      "market_price": 223.63,
      "max_fulfillable_quantity": 0,
      "median_price": 280,
      "name": "Mega Charizard X ex Ultra Premium Collection",
      "number": null,
      "product_id": 654213,
      "product_line_id": 3,
      "product_line_name": "Pokemon",
      "product_line_url_name": "Pokemon",
      "product_type_id": 0,
      "rarity": null,
      "release_date": null,
      "score": 33.010174,
      "sealed": false,
      "set_code": "MCAP",
      "set_id": 2374,
      "set_name": "Miscellaneous Cards & Products",
      "set_url_name": "Miscellaneous Cards and Products",
      "total_listings": 196,
      "url": "https://www.tcgplayer.com/product/654213"
    }
  ],
  "query": "charizard",
  "search_type": "strict",
  "set": null,
  "size": 24,
  "total_pages": 16,
  "total_results": 382
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].product_id` | Unique integer identifier for the product on TCGplayer. |
| `products[].name` | Full display name of the card or sealed product. |
| `products[].market_price` | Estimated market price for the item in USD. |
| `products[].median_price` | Median listing price for the item in USD. |
| `products[].lowest_price_with_shipping` | Lowest active listing price including shipping costs in USD. |
| `products[].total_listings` | Total count of active seller listings available for the product. |
| `products[].set_name` | Display name of the set or expansion the product belongs to. |
| `facets[].options[].url_value` | Slug or parameter value used to filter subsequent searches by this facet. |
| `total_results` | Total number of products matching the search parameters across all pages. |

### Notes

- Results default to 24 items per page and can be customized up to 48 using the size parameter.
- Filtering by set requires also providing the product_line parameter.
- Use the retrieved product_id with [tcgplayer/product](product.md) for full item details or [tcgplayer/listings](listings.md) to view specific seller offers.
- Data comes from TCGplayer US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tcgplayer/search-products.json`](../../../catalog/models/tcgplayer/search-products.json) · Store page: https://www.sandbase.ai/model/tcgplayer/search-products
