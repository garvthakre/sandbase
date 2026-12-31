# KaBuM! Brazil Product Details API: pricing, parameters and code examples

`kabum-com-br/get-product` · data API · KaBuM! Brazil · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kabum-brazil.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kabum-com-br%2Fget-product#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading a specific KaBuM!

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kabum-com-br%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kabum-com-br%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kabum-com-br/get-product", "product": "520368"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kabum-com-br/get-product', {'product': '520368'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kabum-com-br/get-product", {
  "product": "520368"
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
	result, err := c.Run(ctx, "kabum-com-br/get-product", sandbase.Params{
		"product": "520368",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kabum-com-br/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `product` | string | yes | Numeric KaBuM! product ID (for example '520368') or full kabum.com.br/produto/<id>/... URL.  |

## Details

This API retrieves detailed product data from KaBuM! Brazil, including current pricing, stock availability, category breadcrumbs, customer ratings, and media. It requires a single parameter containing either a numeric product ID or a full KaBuM! product URL.

### Use cases

- Checking real-time stock availability and active listing status for catalog maintenance.
- Tracking standard and discounted PIX prices for hardware items in Brazilian Real (BRL).
- Ingesting product specifications, warranty terms, and HTML descriptions into an inventory system.
- Displaying customer rating aggregates and official product image galleries in price comparison tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kabum-com-br/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product": "520368"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product` | string | Yes | Numeric KaBuM! product ID (for example '520368') or full kabum.com.br/produto/<id>/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active": true,
  "available": false,
  "brand": "AMD",
  "categories": [
    "Hardware"
  ],
  "category": "Hardware/Processadores/Processador AMD",
  "currency": "BRL",
  "description": "Processador AMD Ryzen 5 5600GT &nbsp; Desempenho para jogos Baseado na arquitetura Zen 3 da AMD , que oferece um aumento de desempenho significativo em rela&...",
  "discount_percentage": 15,
  "id": "520368",
  "images": [
    "https://images8.kabum.com.br/produtos/fotos/520368/processador-amd-ryzen-5-5600gt-3-6-ghz-4-6ghz-max-turbo-cache-4mb-6-nucleos-12-threads-am4-100-100001488bo..."
  ],
  "old_price": null,
  "price": 1529.4,
  "price_with_discount": 1299.99,
  "rating_count": 1193,
  "rating_score": 5,
  "seller": null,
  "source_url": "https://servicespub.prod.api.aws.grupokabum.com.br/descricao/v2/descricao/produto/520368",
  "title": "Processador AMD Ryzen 5 5600GT, 3.6 GHz (4.6GHz Max Turbo), Cache 4MB, 6 Núcleos, 12 Threads, AM4, Com Vídeo Integrado - 100-100001488BOX",
  "url": "https://www.kabum.com.br/produto/520368",
  "warranty": "36 meses de garantia"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier of the product on KaBuM!. |
| `available` | Boolean flag indicating whether the item is currently in stock and purchasable. |
| `price` | Standard listed price in Brazilian Real (BRL). |
| `price_with_discount` | Cash or one-off discounted price in BRL, typically applied for PIX payments. |
| `discount_percentage` | Percentage reduction between the standard price and the discounted cash price. |
| `categories[]` | Ordered list of category breadcrumb names from top-level section down to specific product subcategory. |
| `rating_score` | Average user review score, given as an integer or float up to 5. |
| `rating_count` | Total count of submitted customer ratings for the product. |
| `images[]` | Array of URLs pointing to hosted product photographs. |
| `warranty` | Text description of the product warranty period in Portuguese. |

### Notes

- The input field `product` accepts either a standalone numeric ID (e.g., "520368") or a full URL beginning with "https://www.kabum.com.br/produto/".
- Pricing values like `price` and `price_with_discount` are numeric floats denominated in BRL as designated by `currency`.
- To find product IDs by keyword or department, use [kabum-com-br/search-products](search-products.md) or [kabum-com-br/list-category-products](list-category-products.md).
- Data comes from KaBuM! Brazil and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kabum-com-br/get-product.json`](../../../catalog/models/kabum-com-br/get-product.json) · Store page: https://www.sandbase.ai/model/kabum-com-br/get-product
