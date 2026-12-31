# Terabyteshop Product Details API: pricing, parameters and code examples

`terabyteshop-com-br/get-product` · data API · Terabyteshop · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/terabyteshop.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=terabyteshop-com-br%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Current price and stock of a known product by product_id (from search_products or list_category) or by pasted terabyteshop.com.br/produto/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=terabyteshop-com-br%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=terabyteshop-com-br%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "terabyteshop-com-br/get-product", "product_id": "36287"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('terabyteshop-com-br/get-product', {'product_id': '36287'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("terabyteshop-com-br/get-product", {
  "product_id": "36287"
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
	result, err := c.Run(ctx, "terabyteshop-com-br/get-product", sandbase.Params{
		"product_id": "36287",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/terabyteshop-com-br/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A terabyteshop.com.br/produto/{id}/{slug} URL.  |
| `product_id` | string |  | Numeric store product id, e.g. "36287". Exactly one of product_id or url. Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves detailed product information from Terabyteshop, including cash and card pricing, stock levels, installment terms, technical specifications, and initial reviews. It requires exactly one input: either a numeric product ID or a full Terabyteshop product URL.

### Use cases

- Track cash prices, card prices, and installment payment structures for computer hardware.
- Monitor stock status and immediate dispatch readiness before placing purchase orders.
- Extract technical specifications, MPNs, and GTINs to standardize product catalog data.
- Inspect aggregate ratings and embedded customer reviews for competitive analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/terabyteshop-com-br/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "36287"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | No | Numeric store product id, e.g. "36287". Exactly one of product_id or url. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A terabyteshop.com.br/produto/{id}/{slug} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": "InStock",
  "brand": "Intel",
  "card_price": 1929.4,
  "category_path": [
    {
      "name": "HARDWARE",
      "url": "https://www.terabyteshop.com.br/hardware"
    }
  ],
  "condition": "NewCondition",
  "country": "BR",
  "currency": "BRL",
  "description": "Processador Intel Core Ultra 7 265F com 20 núcleos e clock turbo de 5.3GHz. Arquitetura Série 2 com IA integrada para máxima potência em jogos. Garanta o seu!",
  "discount_badge": "61% OFF",
  "free_shipping_states": [
    "RS"
  ],
  "gtin": "5032037282734",
  "image_url": "https://img.terabyteshop.com.br/produto/p/processador-intel-core-ultra-7-265f-24ghz-53ghz-turbo-serie-2-20-cores-20-threads-lga-1851-bx80768265f_238758.jpg",
  "in_stock": true,
  "installments": {
    "count": 12,
    "interest_free": true,
    "value": 160.78
  },
  "list_price": 4155.82,
  "mpn": "BX80768265F",
  "name": "Processador Intel Core Ultra 7 265F Otimizado para IA, 2.4Ghz (5.3Ghz Turbo), Série 2, 20-Cores 20-Threads, LGA 1851, BX80768265F",
  "observed_at_ms": 1798477423325,
  "price": 1639.99,
  "price_valid_until": "2027-05-22T11:11:00-03:00",
  "product_id": "36287",
  "rating": {
    "count": 49,
    "value": 4.8
  },
  "ready_to_ship": true,
  "reviews": [
    {
      "author": "Talita",
      "date": "2026-05-02T07:59:08-03:00",
      "rating": 4,
      "text": ""
    }
  ],
  "reviews_next_offset": 5,
  "seo_title": "Processador Intel Core Ultra 7 265F 5.3GHz 20 Cores LGA 1851 | Terabyte",
  "slug": "processador-intel-core-ultra-7-265f-24ghz-53ghz-turbo-serie-2-20-cores-20-threads-lga-1851-bx80768265f",
  "specifications": "Especificações principais\nLinhaCore Ultra 7\nNúcleos20\nSoqueteLGA1851\n**Processador não possui vídeo integrado, necessita placa de vídeo.\nMarca:\nIntel\nModelo:...",
  "url": "https://www.terabyteshop.com.br/produto/36287/processador-intel-core-ultra-7-265f-24ghz-53ghz-turbo-serie-2-20-cores-20-threads-lga-1851-bx80768265f",
  "warranty": "12 meses de garantia"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price` | The discounted cash price in Brazilian Real (BRL). |
| `card_price` | The total purchase price when paying by credit card in BRL. |
| `installments.count` | The maximum number of credit card installments offered. |
| `installments.value` | The value of each installment payment in BRL. |
| `in_stock` | Boolean flag indicating whether the item is currently available to buy. |
| `ready_to_ship` | Boolean flag indicating if the product is in stock for immediate dispatch. |
| `free_shipping_states[]` | Brazilian two-letter state code eligible for free delivery. |
| `category_path[].name` | Name of a category level in the product's breadcrumb hierarchy. |
| `specifications` | Raw plain-text description of the hardware specifications and features. |
| `reviews_next_offset` | The starting offset index to use when fetching the next batch of reviews. |

### Notes

- Provide exactly one lookup parameter: a numeric `product_id` (1 to 12 digits) or a canonical `url`.
- To find product identifiers, use [terabyteshop-com-br/search-products](search-products.md) or [terabyteshop-com-br/list-category](list-category.md).
- Only initial reviews are included in this response; fetch the remainder by passing `reviews_next_offset` to [terabyteshop-com-br/get-product-reviews](get-product-reviews.md).
- Passing an unrecognized product ID or URL returns a not found error.
- Data comes from Terabyteshop and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/terabyteshop-com-br/get-product.json`](../../../catalog/models/terabyteshop-com-br/get-product.json) · Store page: https://www.sandbase.ai/model/terabyteshop-com-br/get-product
