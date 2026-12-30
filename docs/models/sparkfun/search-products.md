# SparkFun Electronics Catalog & Search Products API: pricing, parameters and code examples

`sparkfun/search-products` · data API · SparkFun Electronics Catalog & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sparkfun-electronics-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sparkfun%2Fsearch-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding SparkFun electronics components, development boards, sensors, kits, or robotics parts with live pricing and stock status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sparkfun%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sparkfun%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sparkfun/search-products", "query": "Arduino"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sparkfun/search-products', {'query': 'Arduino'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sparkfun/search-products", {
  "query": "Arduino"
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
	result, err := c.Run(ctx, "sparkfun/search-products", sandbase.Params{
		"query": "Arduino",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sparkfun/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Number of products per page (default 10, max 50).  |
| `query` | string | yes | Search query (e.g. ESP32, Qwiic, IMU, Arduino).  |
| `continuation` | string |  | Opaque continuation token from a prior page.  |

## Details

This API searches the SparkFun Electronics product catalog by keyword and returns matching products with current stock status, pricing, and identifiers. It requires a text query and accepts optional pagination settings including page number, result limit, and continuation tokens.

### Use cases

- Checking component availability and pricing across SparkFun inventory for bill of materials planning.
- Searching for development boards and microcontrollers matching specific processor or interface keywords.
- Locating Qwiic sensors, breakout boards, and modules by part name or category term.
- Retrieving product SKUs and URL slugs to fetch detailed specifications via [sparkfun/get-product](get-product.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sparkfun/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Arduino"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque continuation token from a prior page. |
| `limit` | number | No | Number of products per page (default 10, max 50). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | Yes | Search query (e.g. ESP32, Qwiic, IMU, Arduino). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "currency": "USD",
      "image_url": "https://www.sparkfun.com/media/catalog/product/1/1/11021-01.jpg?optimize=low&bg-color=255,255,255&fit=bounds&height=&width=",
      "name": "Arduino Uno - R3",
      "price": 27.6,
      "regular_price": 27.6,
      "short_description": null,
      "sku": "DEV-11021",
      "stock_status": "IN_STOCK",
      "url": "https://www.sparkfun.com/arduino-uno-r3.html",
      "url_key": "arduino-uno-r3"
    }
  ],
  "page": 1,
  "query": "Arduino",
  "source_url": "https://www.sparkfun.com/graphql",
  "total_count": 493,
  "total_pages": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of product items returned in the current response page. |
| `items[].name` | The full title of the product as displayed on the catalog. |
| `items[].sku` | The SparkFun unique catalog identifier for the product, typically starting with a category prefix like DEV. |
| `items[].price` | The current selling price of the item as a floating-point number in the specified currency. |
| `items[].currency` | Three-letter ISO currency code for the item price, such as USD. |
| `items[].stock_status` | The inventory availability state for the item, such as IN_STOCK. |
| `items[].image_url` | The direct web URL to the primary product thumbnail image. |
| `items[].url_key` | The URL-friendly path segment representing the product page slug. |
| `total_count` | The total number of products matching the search query across all pages. |
| `total_pages` | The total number of pages available based on the total matching count and page size. |

### Notes

- Pagination is 1-based using the 'page' parameter and supports setting page size via 'limit' (default 10, maximum 50).
- Subsequent pages can also be traversed using an opaque 'continuation' string returned from previous calls.
- Product identifiers from these results can be passed directly to [sparkfun/get-product](get-product.md) to view full technical specifications and documentation.
- Data comes from SparkFun Electronics Catalog & and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sparkfun/search-products.json`](../../../catalog/models/sparkfun/search-products.json) · Store page: https://www.sandbase.ai/model/sparkfun/search-products
