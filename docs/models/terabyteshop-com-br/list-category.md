# Terabyteshop Category Listings API: pricing, parameters and code examples

`terabyteshop-com-br/list-category` · data API · Terabyteshop · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/terabyteshop.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=terabyteshop-com-br%2Flist-category#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse a category or department when the caller has a category path or a pasted category URL rather than a search term.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=terabyteshop-com-br%2Flist-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=terabyteshop-com-br%2Flist-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "terabyteshop-com-br/list-category", "path": "hardware/processadores"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('terabyteshop-com-br/list-category', {'path': 'hardware/processadores'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("terabyteshop-com-br/list-category", {
  "path": "hardware/processadores"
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
	result, err := c.Run(ctx, "terabyteshop-com-br/list-category", sandbase.Params{
		"path": "hardware/processadores",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/terabyteshop-com-br/list-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A terabyteshop.com.br category URL.  |
| `path` | string |  | Category path such as "hardware/processadores" or "perifericos/mouse" (a department alone, e.g. "hardware", also works). Exactly one of path or url. Pattern: ^/?[a-z0-9-]+(/[a-z0-9-]+){0,3}/?$.  |
| `limit` | number |  | Products to return from this call.  |
| `cursor` | string |  | Opaque continuation from a previous result (next_cursor). Pattern: ^p[0-9]{1,4}o[0-9]{1,4}$.  |

## Details

Returns product cards, pricing, and faceted metadata from a Terabyteshop category or department page. It requires either a category path like "hardware/processadores" or a full terabyteshop.com.br category URL. Each item includes pricing, installment terms, stock availability, ratings, and promotional tags.

### Use cases

- Track price drops and current promotions across specific hardware categories.
- Monitor inventory and sold-out states for products in a target department.
- Aggregate brand availability and category-wide price minimums and maximums.
- Extract product URLs and identifiers to fetch detailed item data via [terabyteshop-com-br/get-product](get-product.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/terabyteshop-com-br/list-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "hardware/processadores"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque continuation from a previous result (next_cursor). Pattern: ^p[0-9]{1,4}o[0-9]{1,4}$. |
| `limit` | number | No | Products to return from this call. |
| `path` | string | No | Category path such as "hardware/processadores" or "perifericos/mouse" (a department alone, e.g. "hardware", also works). Exactly one of path or url. Pattern: ^/?[a-z0-9-]+(/[a-z0-9-]+){0,3}/?$. |
| `url` | string | No | A terabyteshop.com.br category URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brands": [
    {
      "brand_id": 17,
      "count": 57,
      "name": "AMD"
    }
  ],
  "count": 40,
  "country": "BR",
  "currency": "BRL",
  "name": "PROCESSADORES",
  "next_cursor": "p1o40",
  "observed_at_ms": 1798477429717,
  "offset": 0,
  "path": "hardware/processadores",
  "price_range": {
    "max": 30029.99,
    "min": 385.17
  },
  "products": [
    {
      "best_seller_label": null,
      "currency": "BRL",
      "free_shipping": true,
      "free_shipping_states": [
        "RS"
      ],
      "image_url": "https://img.terabyteshop.com.br/produto/p/processador-intel-core-i7-12700f-21ghz-49ghz-turbo-12-geracao-12-cores-20-threads-lga-1700-bx8071512700f_136290.jpg",
      "in_stock": true,
      "installments": {
        "count": 12,
        "interest_free": true,
        "value": 144.12
      },
      "name": "Processador Intel Core i7 12700F 2,1GHz (4.9GHz Turbo), 12ª Geração, 12-Cores 20-Threads, LGA 1700, Com Cooler, BX8071512700F",
      "old_price": 3102.56,
      "price": 1469.99,
      "product_id": "20216",
      "promo_label": "SEMANA DA VIRADA",
      "promo_percent": 53,
      "rating": 5,
      "review_count": 2,
      "slug": "processador-intel-core-i7-12700f-21ghz-49ghz-turbo-12-geracao-12-cores-20-threads-lga-1700-bx8071512700f",
      "url": "https://www.terabyteshop.com.br/produto/20216/processador-intel-core-i7-12700f-21ghz-49ghz-turbo-12-geracao-12-cores-20-threads-lga-1700-bx8071512700f"
    }
  ],
  "site_page": 1,
  "total": 148,
  "url": "https://www.terabyteshop.com.br/hardware/processadores"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of products available within the queried category or department. |
| `brands[].name` | Name of a manufacturer or brand present in the category. |
| `brands[].count` | Number of items associated with this brand in the category. |
| `price_range.min` | Lowest product cash price found across the category in Brazilian Real (BRL). |
| `products[].product_id` | Unique numeric store identifier for the product as a string. |
| `products[].price` | Current discounted cash price for the item in Brazilian Real (BRL). |
| `products[].old_price` | Previous or list price of the product before discounts in Brazilian Real (BRL). |
| `products[].installments.count` | Maximum number of installment payments offered for the product. |
| `products[].free_shipping_states[]` | Two-letter Brazilian state codes eligible for free shipping on the item. |
| `next_cursor` | Opaque pagination token to supply as cursor in the next request to fetch the subsequent page of products. |

### Notes

- Requests must specify exactly one of path or url; passing an invalid or unrecognized path returns a not_found error rather than falling back to a parent department.
- Pagination is handled by passing next_cursor into the cursor parameter alongside an optional limit.
- To search across the catalog using text queries instead of category browsing, use [terabyteshop-com-br/search-products](search-products.md).
- Data comes from Terabyteshop and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/terabyteshop-com-br/list-category.json`](../../../catalog/models/terabyteshop-com-br/list-category.json) · Store page: https://www.sandbase.ai/model/terabyteshop-com-br/list-category
