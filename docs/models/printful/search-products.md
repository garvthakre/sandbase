# Printful Print-on-Demand Catalog Search Products API: pricing, parameters and code examples

`printful/search-products` · data API · Printful Print-on-Demand Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printful-print-on-demand-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printful%2Fsearch-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Printful product IDs, brands, models, techniques, and variant counts by keyword, category, brand, or product type.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printful%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printful%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printful/search-products"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printful/search-products', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printful/search-products", {});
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
	result, err := c.Run(ctx, "printful/search-products", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printful/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `brand` | string |  | Optional brand substring filter (e.g. Bella + Canvas, Gildan).  |
| `limit` | number |  | Maximum products to return (default 20).  |
| `query` | string |  | Optional keyword filter across title, brand, model, type, and description.  |
| `category_id` | number |  | Optional main_category_id filter.  |
| `product_type` | string |  | Optional product type filter (e.g. T-SHIRT, MUG, POSTER).  |

## Details

This API searches Printful's print-on-demand product catalog and returns matching items with their IDs, brands, models, printing techniques, and variant counts. It accepts optional filter parameters such as search keywords, brand name, category ID, product type, and result limit. If no parameters are provided, it returns the standard catalog list up to the configured limit.

### Use cases

- Find specific Printful product IDs by searching titles or model numbers.
- Filter available blanks by category ID to populate an e-commerce store catalog.
- Browse products from specific blank apparel manufacturers like Gildan or Bella + Canvas.
- Inspect supported printing techniques and variant counts for catalog items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printful/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand` | string | No | Optional brand substring filter (e.g. Bella + Canvas, Gildan). |
| `category_id` | number | No | Optional main_category_id filter. |
| `limit` | number | No | Maximum products to return (default 20). |
| `product_type` | string | No | Optional product type filter (e.g. T-SHIRT, MUG, POSTER). |
| `query` | string | No | Optional keyword filter across title, brand, model, type, and description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "matched": 611,
  "products": [
    {
      "brand": null,
      "currency": "USD",
      "id": 938,
      "image": "https://files.cdn.printful.com/o/upload/product-catalog-img/04/04f318b62ba2242360baeb2fcc89fe2c_l",
      "is_discontinued": false,
      "main_category_id": 229,
      "model": "Tag | Luggage",
      "origin_country": null,
      "techniques": [],
      "title": "Luggage Tag",
      "type": "DECOR",
      "type_name": "Tag | Luggage",
      "variant_count": 1
    }
  ],
  "returned": 20,
  "total": 611,
  "url": "https://api.printful.com/products"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matched` | Total number of products in the catalog that match the provided search criteria. |
| `returned` | Number of product records included in the current response. |
| `products[].id` | Unique numerical identifier for the Printful product. |
| `products[].title` | Full title and model description of the blank item. |
| `products[].brand` | Brand or manufacturer name of the blank product, or null if unbranded. |
| `products[].main_category_id` | Numerical ID representing the primary catalog category. |
| `products[].type` | Product classification code, such as DECOR or DTFILM. |
| `products[].techniques[]` | Printing and decoration methods supported for the item, such as SUBLIMATION or DTFILM. |
| `products[].variant_count` | Total count of color and size variants available for the product. |
| `products[].is_discontinued` | Boolean flag indicating if the product has been retired from the catalog. |

### Notes

- All request filters are optional; providing an empty object returns the default list of products with a default limit of 20 items.
- Valid category IDs can be retrieved beforehand using [printful/list-categories](list-categories.md).
- To retrieve individual variant details and print specifications for an item, pass `products[].id` to [printful/get-product](get-product.md).
- Data comes from Printful Print-on-Demand Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printful/search-products.json`](../../../catalog/models/printful/search-products.json) · Store page: https://www.sandbase.ai/model/printful/search-products
