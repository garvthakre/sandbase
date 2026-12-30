# KaBuM! Brazil List Category Products API: pricing, parameters and code examples

`kabum-com-br/list-category-products` · data API · KaBuM! Brazil · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kabum-brazil.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kabum-com-br%2Flist-category-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing products in a specific KaBuM!

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kabum-com-br%2Flist-category-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kabum-com-br%2Flist-category-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kabum-com-br/list-category-products", "category": "hardware"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kabum-com-br/list-category-products', {'category': 'hardware'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kabum-com-br/list-category-products", {
  "category": "hardware"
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
	result, err := c.Run(ctx, "kabum-com-br/list-category-products", sandbase.Params{
		"category": "hardware",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kabum-com-br/list-category-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `category` | string | yes | KaBuM! category slug (for example 'hardware', 'perifericos', 'computadores', 'gamer').  |
| `page_size` | number |  | Items per page (default 20, max 100).  |

## Details

This API retrieves paginated product listings from KaBuM! Brazil by category slug. It requires a category identifier, such as 'hardware' or 'perifericos', with optional parameters to control pagination and page size. Responses include detailed catalog item data, current BRL pricing, and overall pagination totals.

### Use cases

- Monitor catalog updates and inventory availability across specific KaBuM! product categories.
- Track retail prices and promotional discounts in Brazilian Reais (BRL) over time.
- Identify marketplace third-party sellers versus direct retailer listings within a hardware segment.
- Collect product IDs and URLs in bulk for downstream ingestion into pricing databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kabum-com-br/list-category-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "hardware"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | KaBuM! category slug (for example 'hardware', 'perifericos', 'computadores', 'gamer'). |
| `page` | number | No | 1-based page number (default 1). |
| `page_size` | number | No | Items per page (default 20, max 100). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "hardware",
  "category_name": "Hardware",
  "item_count": 20,
  "items": [
    {
      "available": true,
      "brand": "Outros",
      "category": "Hardware/Coolers/FAN/120 mm",
      "currency": "BRL",
      "discount_percentage": 0,
      "has_free_shipping": false,
      "id": "989110",
      "image_url": "https://images.kabum.com.br/produtos/fotos/sync_mirakl/989110/xlarge/Ventoinha-LED-Fan-RGB-Cooler-Para-Gabinete-Super-Silencioso_1770928875.jpg",
      "is_marketplace": true,
      "old_price": null,
      "price": 29.9,
      "price_with_discount": 29.9,
      "rating_count": 0,
      "rating_score": null,
      "title": "Ventoinha LED Fan RGB Cooler Para Gabinete Super Silencioso",
      "url": "https://www.kabum.com.br/produto/989110/ventoinha-led-fan-rgb-cooler-para-gabinete-super-silencioso",
      "warranty": "Sem Garantia"
    }
  ],
  "page": 1,
  "page_size": 20,
  "source_url": "https://servicespub.prod.api.aws.grupokabum.com.br/catalog/v2/products-by-category/hardware?page_number=1&page_size=20",
  "total_items": 6910,
  "total_pages": 346
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The requested category slug identifier. |
| `category_name` | The human-readable display name of the category. |
| `total_items` | The total number of products available within the specified category. |
| `total_pages` | The total number of pages available based on the total items and current page size. |
| `items[].id` | The unique product identifier assigned by KaBuM!. |
| `items[].price` | The standard listing price of the item in BRL. |
| `items[].price_with_discount` | The purchase price in BRL after applying eligible discounts. |
| `items[].available` | Boolean flag indicating whether the product is currently in stock. |
| `items[].is_marketplace` | Boolean indicating if the product is sold by a third-party marketplace seller. |
| `items[].warranty` | Warranty status or duration text associated with the product listing. |

### Notes

- The page parameter uses 1-based indexing, and page_size defaults to 20 with a maximum limit of 100 items per request.
- To retrieve comprehensive product specifications or individual seller details, use the [kabum-com-br/get-product](get-product.md) endpoint with the returned item ID.
- For keyword-based product discovery instead of category browsing, use the [kabum-com-br/search-products](search-products.md) endpoint.
- Data comes from KaBuM! Brazil and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kabum-com-br/list-category-products.json`](../../../catalog/models/kabum-com-br/list-category-products.json) · Store page: https://www.sandbase.ai/model/kabum-com-br/list-category-products
