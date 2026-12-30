# Ravenol Shop Related Products API: pricing, parameters and code examples

`ravenol-shop-de/related-products` · data API · Ravenol Shop · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ravenol-shop.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ravenol-shop-de%2Frelated-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Alternatives or companions for a product you already have the detail URL of (same category or often-bought-together items).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Frelated-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Frelated-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ravenol-shop-de/related-products", "url": "https://www.ravenol-shop.de/oil_finder/productList/type/3e146219df00e5f8"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ravenol-shop-de/related-products', {'url': 'https://www.ravenol-shop.de/oil_finder/productList/type/3e146219df00e5f8'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ravenol-shop-de/related-products", {
  "url": "https://www.ravenol-shop.de/oil_finder/productList/type/3e146219df00e5f8"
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
	result, err := c.Run(ctx, "ravenol-shop-de/related-products", sandbase.Params{
		"url": "https://www.ravenol-shop.de/oil_finder/productList/type/3e146219df00e5f8",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ravenol-shop-de/related-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Product detail URL on ravenol-shop.de, e.g. https://www.ravenol-shop.de/turbinenoel/ravenol-turbo-oil-t46.  |

## Details

This API returns recommended and companion products associated with a specific Ravenol Shop product page, delivering up to 10 matching product items. It requires the target product page URL on ravenol-shop.de as an input parameter.

### Use cases

- Display frequently bought together accessories or companion fluids on a product detail view.
- Recommend alternative products when a primary item is low on inventory or out of stock.
- Build cross-selling modules within automotive parts checkout flows.
- Enrich catalog browsing experiences with category-related recommendations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ravenol-shop-de/related-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.ravenol-shop.de/oil_finder/productList/type/3e146219df00e5f8"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Product detail URL on ravenol-shop.de, e.g. https://www.ravenol-shop.de/turbinenoel/ravenol-turbo-oil-t46. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "observed_at_ms": 1798474273631,
  "products": [
    {
      "approvals": null,
      "article_id": 748,
      "availability": "in stock",
      "best_price": 15.49,
      "brand": "RAVENOL",
      "categories": [
        "PKW > Autopflege & Reiniger"
      ],
      "currency": "EUR",
      "description": "Das RAVENOL Mikrofasertücher Autopflege Set bietet alles für die gründliche Autopflege. Die Tücher sind für verschiedene Anwendungen entwickelt. Die praktisc...",
      "gtin": "4014835892026",
      "image_url": "https://www.ravenol-shop.de/media/image/73/e8/47/1530538-Mikrofasertuecher-Pflegeset_600x600.jpg",
      "mpn": "1530538-001-00-000",
      "ordernumber": "1530538-001",
      "price": 15.49,
      "title": "RAVENOL Mikrofasertücher Autopflegeset",
      "url": "https://www.ravenol-shop.de/fahrzeugpflege/mikrofasertuch-set"
    }
  ],
  "url": "https://www.ravenol-shop.de/oil_finder/productList/type/3e146219df00e5f8"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of recommended products returned in the response. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the recommendation data was collected. |
| `url` | The input product URL on ravenol-shop.de that was queried. |
| `products[].article_id` | The internal numeric identifier of the recommended product. |
| `products[].title` | The full display name or title of the recommended product. |
| `products[].price` | The standard selling price of the item as a float in EUR. |
| `products[].availability` | The current stock status string, such as 'in stock'. |
| `products[].categories[]` | A hierarchical category string indicating where the product is categorized on the store. |
| `products[].gtin` | The Global Trade Item Number (barcode) string for the recommended item. |
| `products[].url` | The canonical product page URL on ravenol-shop.de for the recommended item. |

### Notes

- Requires a full ravenol-shop.de URL passed in the 'url' request body field.
- Returns up to 10 product items using the same document schema as [ravenol-shop-de/search-products](search-products.md).
- If no recommendations exist for the provided URL, 'products' is an empty list and 'count' is 0.
- To retrieve comprehensive metadata for a specific item found in recommendations, query [ravenol-shop-de/get-product](get-product.md).
- Data comes from Ravenol Shop and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ravenol-shop-de/related-products.json`](../../../catalog/models/ravenol-shop-de/related-products.json) · Store page: https://www.sandbase.ai/model/ravenol-shop-de/related-products
