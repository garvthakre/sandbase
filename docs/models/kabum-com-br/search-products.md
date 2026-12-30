# KaBuM! Brazil Search Products API: pricing, parameters and code examples

`kabum-com-br/search-products` · data API · KaBuM! Brazil · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kabum-brazil.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kabum-com-br%2Fsearch-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching Brazilian hardware, PC components, peripherals, or electronics listings and pricing on KaBuM!

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kabum-com-br%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kabum-com-br%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kabum-com-br/search-products", "query": "ryzen 5 5600"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kabum-com-br/search-products', {'query': 'ryzen 5 5600'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kabum-com-br/search-products", {
  "query": "ryzen 5 5600"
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
	result, err := c.Run(ctx, "kabum-com-br/search-products", sandbase.Params{
		"query": "ryzen 5 5600",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kabum-com-br/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `query` | string | yes | Search keywords (for example 'ryzen 5 5600' or 'rtx 4060').  |
| `page_size` | number |  | Items per page (default 20, max 100).  |

## Details

This API searches KaBuM! Brazil for computer hardware, peripherals, and consumer electronics by keyword query. It returns a paginated list of matching products with BRL pricing, PIX or promotional discount prices, stock availability, ratings, and product URLs. Optional parameters allow setting the page number and number of items returned per page.

### Use cases

- Monitor BRL retail and discounted prices for specific PC components and electronics.
- Check real-time stock availability and marketplace seller status for target hardware models.
- Track customer review scores and rating counts for products sold on KaBuM!.
- Gather direct KaBuM! product URLs and product IDs for catalog matching.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kabum-com-br/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "ryzen 5 5600"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number (default 1). |
| `page_size` | number | No | Items per page (default 20, max 100). |
| `query` | string | Yes | Search keywords (for example 'ryzen 5 5600' or 'rtx 4060'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 19,
  "items": [
    {
      "available": true,
      "brand": "AMD",
      "category": "Hardware/Processadores/Processador AMD/Ryzen",
      "currency": "BRL",
      "discount_percentage": 0,
      "has_free_shipping": false,
      "id": "637698",
      "image_url": null,
      "is_marketplace": true,
      "old_price": null,
      "price": 799.9,
      "price_with_discount": 799.9,
      "rating_count": 0,
      "rating_score": null,
      "title": "Processador Ryzen 5 3600.",
      "url": "https://www.kabum.com.br/produto/637698/processador-ryzen-5-3600-",
      "warranty": "Sem Garantia"
    }
  ],
  "page": 1,
  "page_size": 20,
  "query": "ryzen 5 5600",
  "source_url": "https://servicespub.prod.api.aws.grupokabum.com.br/catalog/v2/products?query=ryzen+5+5600&page_number=1&page_size=20",
  "total_items": 19,
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of products returned in the current page response. |
| `total_items` | The total number of products matching the search query across all pages. |
| `items[].id` | The unique KaBuM! product identifier as a string. |
| `items[].price` | The standard listed product price in Brazilian Reais (BRL). |
| `items[].price_with_discount` | The discounted price in BRL, typically applied for payment methods like PIX. |
| `items[].discount_percentage` | The discount applied between the regular price and the discounted price as an integer percentage. |
| `items[].available` | Boolean indicating whether the product is currently in stock and available for purchase. |
| `items[].is_marketplace` | Boolean indicating if the listing is sold by a third-party marketplace vendor rather than directly by KaBuM!. |
| `items[].category` | The hierarchical category path of the product separated by forward slashes. |
| `items[].url` | The full canonical URL for the product page on kabum.com.br. |

### Notes

- Pagination is 1-based using the `page` parameter, with `page_size` supporting up to 100 items per request (defaults to 20).
- `image_url`, `old_price`, and `rating_score` may return `null` if the listing lacks images, previous pricing, or sufficient reviews.
- To retrieve full specifications and details for a specific product ID found in the search results, use the [kabum-com-br/get-product](get-product.md) API.
- Data comes from KaBuM! Brazil and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kabum-com-br/search-products.json`](../../../catalog/models/kabum-com-br/search-products.json) · Store page: https://www.sandbase.ai/model/kabum-com-br/search-products
