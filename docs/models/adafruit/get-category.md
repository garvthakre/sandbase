# Adafruit Open Hardware Catalog Category Details API: pricing, parameters and code examples

`adafruit/get-category` · data API · Adafruit Open Hardware Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/adafruit-open-hardware-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adafruit%2Fget-category#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Browsing products and subcategories within an Adafruit hardware category such as Arduino (17), Sensors (35), or Feather (943).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adafruit%2Fget-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adafruit%2Fget-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adafruit/get-category", "category_id": "17"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adafruit/get-category', {'category_id': '17'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adafruit/get-category", {
  "category_id": "17"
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
	result, err := c.Run(ctx, "adafruit/get-category", sandbase.Params{
		"category_id": "17",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adafruit/get-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full Adafruit category URL (e.g. https://www.adafruit.com/category/17).  |
| `limit` | number |  | Maximum number of products to return (default 20).  |
| `offset` | number |  | Zero-based product pagination offset (default 0).  |
| `category_id` | string |  | Numeric Adafruit category ID (e.g. 17 for Arduino, 35 for Sensors).  |

## Details

This API retrieves an Adafruit product category along with its associated subcategories and product listings. Requests accept either a numeric category ID or a full Adafruit category URL, with optional pagination controls for limiting and offsetting product items. It returns category metadata, an array of child categories, and a list of matching hardware products.

### Use cases

- Displaying a hardware catalog taxonomy with nested subcategories and their respective product counts.
- Listing products within a specific category alongside pricing and stock availability.
- Paginating through large component directories such as Sensors or Feather boards.
- Extracting product IDs and MPNs within a category for automated inventory tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adafruit/get-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_id": "17"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | string | No | Numeric Adafruit category ID (e.g. 17 for Arduino, 35 for Sensors). |
| `limit` | number | No | Maximum number of products to return (default 20). |
| `offset` | number | No | Zero-based product pagination offset (default 0). |
| `url` | string | No | Full Adafruit category URL (e.g. https://www.adafruit.com/category/17). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category_id": "17",
  "description": "Arduino is the popular open-source electronics prototyping platform based on easy-to-use hardware and software. It's intended for artists, designers, hobbyis...",
  "name": "Arduino",
  "products": [
    {
      "image_url": "https://cdn-shop.adafruit.com/640x480/64-06.jpg",
      "in_stock": false,
      "manufacturer": null,
      "mpn": "ADA64",
      "name": "Half Sized Premium Breadboard - 400 Tie Points",
      "price": 4.95,
      "product_id": "64",
      "stock": 0,
      "url": "https://www.adafruit.com/product/64"
    }
  ],
  "products_count": 18,
  "returned_count": 20,
  "source_url": "https://www.adafruit.com/api/category/17",
  "subcategories": [
    {
      "category_id": "22",
      "name": "Accessories",
      "products_count": 16
    }
  ],
  "total_products": 232,
  "url": "https://www.adafruit.com/categories/17"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_id` | The unique numeric identifier for the queried category as a string. |
| `name` | The display name of the retrieved category. |
| `description` | A text description summarizing the scope and hardware associated with the category. |
| `total_products` | The total number of products across this category, including all nested subcategories. |
| `subcategories[].category_id` | The numeric identifier string for the subcategory. |
| `subcategories[].products_count` | The number of products directly listed within the subcategory. |
| `products[].product_id` | The unique numeric ID string identifying the product. |
| `products[].price` | The item price in USD as a floating-point number. |
| `products[].in_stock` | Boolean flag indicating whether the item is currently available for purchase. |
| `products[].stock` | The quantity of units in stock, or null when specific unit quantities are not disclosed. |

### Notes

- You can specify the category using either `category_id` (e.g., '17') or the full web address in `url`.
- Product results support pagination via the `limit` (default 20) and `offset` (default 0) numeric query parameters.
- To retrieve comprehensive details for any returned item, use the `products[].product_id` with [adafruit/get-product](get-product.md).
- Data comes from Adafruit Open Hardware Catalog and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adafruit/get-category.json`](../../../catalog/models/adafruit/get-category.json) · Store page: https://www.sandbase.ai/model/adafruit/get-category
