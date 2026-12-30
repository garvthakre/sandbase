# Adafruit Open Hardware Catalog Search Products API: pricing, parameters and code examples

`adafruit/search-products` · data API · Adafruit Open Hardware Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/adafruit-open-hardware-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adafruit%2Fsearch-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding microcontrollers, sensors, breakout boards, Feather/QT Py boards, or maker electronics on adafruit.com.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adafruit%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adafruit%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adafruit/search-products", "query": "esp32"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adafruit/search-products', {'query': 'esp32'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adafruit/search-products", {
  "query": "esp32"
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
	result, err := c.Run(ctx, "adafruit/search-products", sandbase.Params{
		"query": "esp32",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adafruit/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page number (default 1).  |
| `limit` | number |  | Maximum number of products to return (default 20).  |
| `query` | string | yes | Search keyword (e.g. esp32, bme280, feather, neopixel).  |
| `category_id` | number |  | Optional Adafruit category ID to narrow results.  |

## Details

This API searches the Adafruit product catalog by keyword and returns matching products with pricing, stock status, and product identifiers. Requests require a search query and optionally accept pagination controls and an Adafruit category ID filter.

### Use cases

- Find compatible development boards and sensors using hardware model names like ESP32 or BME280.
- Check live inventory availability and pricing for specific electronic components.
- Filter maker electronics and breakout boards within a specific category ID.
- Retrieve direct store links and product IDs to look up item details via related catalog endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adafruit/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "esp32"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | number | No | Optional Adafruit category ID to narrow results. |
| `limit` | number | No | Maximum number of products to return (default 20). |
| `page` | number | No | 1-based results page number (default 1). |
| `query` | string | Yes | Search keyword (e.g. esp32, bme280, feather, neopixel). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "availability": "Out of stock",
      "currency": "USD",
      "image_url": "https://cdn-shop.adafruit.com/310x233/5672-00.jpg",
      "in_stock": false,
      "name": "ESP32-C6-DevKitC-1-N8 - 8MB SPI Flash",
      "price": 9.95,
      "product_id": "5672",
      "url": "https://www.adafruit.com/product/5672"
    }
  ],
  "page": 1,
  "query": "esp32",
  "source_url": "https://www.adafruit.com/search?q=esp32"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of product items returned on the current page. |
| `page` | The current 1-based page number of the search results. |
| `query` | The search keyword string used to query the catalog. |
| `source_url` | The direct Adafruit web search URL corresponding to the query. |
| `items[].product_id` | The unique Adafruit product identifier string. |
| `items[].name` | The full title and brief specifications of the product. |
| `items[].price` | The product price as a decimal number. |
| `items[].currency` | The three-letter currency code for the item price, such as USD. |
| `items[].in_stock` | Boolean flag indicating whether the item is currently available for purchase. |
| `items[].availability` | A human-readable stock description, stating either 'Out of stock' or the quantity remaining. |

### Notes

- Pagination is controlled using the 1-based `page` parameter alongside `limit`, which defaults to 20.
- Use `category_id` to restrict search results to items within a specific category, or browse categories with [adafruit/get-category](get-category.md).
- The returned `product_id` can be used to retrieve full item specifications with [adafruit/get-product](get-product.md).
- Data comes from Adafruit Open Hardware Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adafruit/search-products.json`](../../../catalog/models/adafruit/search-products.json) · Store page: https://www.sandbase.ai/model/adafruit/search-products
