# Terabyteshop Search Products API: pricing, parameters and code examples

`terabyteshop-com-br/search-products` · data API · Terabyteshop · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/terabyteshop.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=terabyteshop-com-br%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find products by name, model or MPN and get their product_id and slug for get_product and get_product_reviews.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=terabyteshop-com-br%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=terabyteshop-com-br%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "terabyteshop-com-br/search-products", "query": "BX80768265F"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('terabyteshop-com-br/search-products', {'query': 'BX80768265F'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("terabyteshop-com-br/search-products", {
  "query": "BX80768265F"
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
	result, err := c.Run(ctx, "terabyteshop-com-br/search-products", sandbase.Params{
		"query": "BX80768265F",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/terabyteshop-com-br/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass next_page from the previous result.  |
| `limit` | number |  | Products per page (1-50; the API accepts up to 200 but outputs are kept small).  |
| `query` | string | yes | Free text, model name or MPN/GTIN, e.g. "core ultra 7 265f" or "BX80768265F".  |

## Details

Searches the Terabyteshop product catalog by text query, model name, or manufacturer part number (MPN). It returns a paginated list of matching products with current pricing, stock status, ratings, identifiers, and direct store URLs. It accepts a search query string along with optional pagination parameters.

### Use cases

- Locate specific hardware components by manufacturer part number (MPN) or model code.
- Retrieve product IDs and slugs required to query detailed product specifications or user reviews.
- Track current cash prices, discounts, and stock availability across catalog search results.
- Compare customer ratings and review counts for products matching a given keyword search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/terabyteshop-com-br/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "BX80768265F"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Products per page (1-50; the API accepts up to 200 but outputs are kept small). |
| `page` | number | No | 1-based page; pass next_page from the previous result. |
| `query` | string | Yes | Free text, model name or MPN/GTIN, e.g. "core ultra 7 265f" or "BX80768265F". |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "country": "BR",
  "currency": "BRL",
  "limit": 20,
  "matched_by_mpn": true,
  "next_page": null,
  "observed_at_ms": 1798474428833,
  "page": 1,
  "products": [
    {
      "brand": "Intel",
      "category": "Hardware > Processadores > INTEL",
      "currency": "BRL",
      "free_shipping": true,
      "gtin": null,
      "has_coupon": null,
      "image_url": "https://img.terabyteshop.com.br/produto/g/processador-intel-core-ultra-7-265f-24ghz-53ghz-turbo-serie-2-20-cores-20-threads-lga-1851-bx80768265f_238758.jpg",
      "in_stock": true,
      "installment_value": null,
      "installments": null,
      "is_promo": true,
      "mpn": "BX80768265F",
      "name": "Processador Intel Core Ultra 7 265F Otimizado para IA, 2.4Ghz (5.3Ghz Turbo), Série 2, 20-Cores 20-Threads, LGA 1851, BX80768265F",
      "old_price": 1929.4,
      "price": 1639.99,
      "product_id": "36287",
      "promo_discount": "54%",
      "rating": 4.8,
      "review_count": 49,
      "slug": "processador-intel-core-ultra-7-265f-24ghz-53ghz-turbo-serie-2-20-cores-20-threads-lga-1851-bx80768265f",
      "url": "https://www.terabyteshop.com.br/produto/36287/processador-intel-core-ultra-7-265f-24ghz-53ghz-turbo-serie-2-20-cores-20-threads-lga-1851-bx80768265f"
    }
  ],
  "query": "BX80768265F",
  "source_url": "https://search-api.terabyteshop.com.br/api/search/?q=BX80768265F&limit=20&page=1",
  "total": 1,
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matched_by_mpn` | Boolean flag indicating whether the query produced an exact match against a product manufacturer part number. |
| `products[].product_id` | Unique numeric string identifier for the product on the store. |
| `products[].mpn` | Manufacturer part number associated with the item. |
| `products[].price` | Current cash price in Brazilian Real (BRL). |
| `products[].old_price` | Previous listing price in Brazilian Real (BRL) prior to promotional discounting. |
| `products[].in_stock` | Boolean flag indicating if the product is currently available for purchase. |
| `products[].rating` | Average user rating score out of 5. |
| `products[].slug` | URL-friendly product name slug used for navigating store endpoints. |
| `next_page` | Page number to use for the next set of results, or null if on the last page. |

### Notes

- The search engine uses loose ranking and may return irrelevant items for broad or nonsensical queries; verify the `matched_by_mpn` flag or product titles directly.
- Pagination is 1-based using `page`, with `limit` supporting values between 1 and 50 items per request.
- Pass the returned `product_id` and `slug` to [terabyteshop-com-br/get-product](get-product.md) for full details or [terabyteshop-com-br/get-product-reviews](get-product-reviews.md) for customer feedback.
- To browse structured catalog sections without entering a search keyword, use [terabyteshop-com-br/list-category](list-category.md).
- Data comes from Terabyteshop and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/terabyteshop-com-br/search-products.json`](../../../catalog/models/terabyteshop-com-br/search-products.json) · Store page: https://www.sandbase.ai/model/terabyteshop-com-br/search-products
