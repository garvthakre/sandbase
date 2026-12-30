# Prisjakt Sweden Search Products API: pricing, parameters and code examples

`prisjakt-nu/search-products` · data API · Prisjakt Sweden · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjakt-sweden.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjakt-nu%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding Swedish products and their lowest prices by keyword, model code or EAN; take `product_id` from `product` items into get_product (specifications, offers), get_price_history and get_product_reviews.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjakt-nu/search-products", "query": "iphone 15"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjakt-nu/search-products', {'query': 'iphone 15'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjakt-nu/search-products", {
  "query": "iphone 15"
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
	result, err := c.Run(ctx, "prisjakt-nu/search-products", sandbase.Params{
		"query": "iphone 15",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjakt-nu/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 24 hits; at most 42.  |
| `sort` | string |  | `relevance` (site default), `price_asc` or `price_desc` by lowest price.  |
| `query` | string | yes | Search text (Swedish or English product names, brands, model numbers).  |

## Details

This API performs a full-text search for products and store offers on Prisjakt Sweden. It requires a text query (such as a product name, model code, or EAN/GTIN) and accepts optional page and sort parameters. Responses return up to 24 items per page alongside matching categories, brands, shops, and keyword suggestions.

### Use cases

- Look up Prisjakt product IDs and lowest market prices using product names, model numbers, or EAN codes.
- Discover matching product categories and active merchant brands associated with a search term.
- Sort Swedish retail products by lowest or highest price for price comparison workflows.
- Retrieve search term suggestions and category counts for consumer electronics and retail goods.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjakt-nu/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "iphone 15"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page of 24 hits; at most 42. |
| `query` | string | Yes | Search text (Swedish or English product names, brands, model numbers). |
| `sort` | string | No | `relevance` (site default), `price_asc` or `price_desc` by lowest price. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brands": [
    {
      "id": 142,
      "name": "Apple",
      "url": "https://www.prisjakt.nu/tillverkare.php?t=142"
    }
  ],
  "categories": [
    {
      "id": "103",
      "name": "Mobiltelefoner",
      "product_count": 15,
      "type": "productCollection",
      "url": "https://www.prisjakt.nu/c/mobiltelefoner"
    }
  ],
  "count": 24,
  "country": "SE",
  "currency": "SEK",
  "did_you_mean": [],
  "has_more": true,
  "items": [
    {
      "category_path": [
        {
          "id": "298",
          "name": "Mobil & GPS"
        }
      ],
      "clickout_url": null,
      "deal_percentage": null,
      "expert_top_rated": false,
      "image": "https://media.pji.nu/c44168eb-dc42-4336-b89c-39d9237fc517.webp?height=280&width=280",
      "kind": "product",
      "name": "Apple iPhone 15 128GB",
      "offer_id": null,
      "offer_price": null,
      "price": {
        "alternative": 7957,
        "lowest": 7957,
        "offer_count": 20
      },
      "product_id": 12105524,
      "rating": {
        "count": 2,
        "score": 3.17
      },
      "store": null,
      "url": "https://www.prisjakt.nu/produkt.php?p=12105524"
    }
  ],
  "keyword_suggestions": [
    "iphone 15"
  ],
  "next_page": 2,
  "observed_at_ms": 1798474102711,
  "offset": 0,
  "page": 1,
  "page_size": 24,
  "pages": 42,
  "query": "iphone 15",
  "shops": [
    {
      "id": 6896,
      "name": "iPhoneButiken",
      "url": "https://www.prisjakt.nu/butiksinfo.php?f=6896"
    }
  ],
  "sort": "relevance",
  "total": 1000,
  "total_capped": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].product_id` | Unique Prisjakt product identifier, used to query product details, reviews, and historical pricing. |
| `items[].kind` | Type of hit returned, such as 'product' for multi-store comparisons. |
| `items[].name` | Full title or name of the product or single-store offer. |
| `items[].price.lowest` | Lowest available offer price among listed retailers, denominated in SEK. |
| `items[].price.offer_count` | Total number of store offers currently listed for this product. |
| `items[].rating.score` | Average user review score out of 5. |
| `categories[].product_count` | Total number of products matching the query inside the specific category. |
| `total_capped` | Boolean indicating whether search results reached the site limit of 1,000 items. |

### Notes

- Pagination uses 1-based indexing with 24 hits per page, capped at page 42 (1,000 total items).
- Queries accept Swedish or English product titles, manufacturer part numbers (e.g., MLY33KS/A), or 13-digit EAN/GTIN barcodes.
- Search items provide price summaries and ratings but omit technical attributes; pass `product_id` to [prisjakt-nu/get-product](get-product.md) to retrieve full specifications.
- Data comes from Prisjakt Sweden and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjakt-nu/search-products.json`](../../../catalog/models/prisjakt-nu/search-products.json) · Store page: https://www.sandbase.ai/model/prisjakt-nu/search-products
