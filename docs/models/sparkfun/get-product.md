# SparkFun Electronics Catalog & Product Details API: pricing, parameters and code examples

`sparkfun/get-product` · data API · SparkFun Electronics Catalog & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sparkfun-electronics-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sparkfun%2Fget-product#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Looking up complete specifications, description, category hierarchy, price, and availability for a known SparkFun SKU or product page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sparkfun%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sparkfun%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sparkfun/get-product", "identifier": "WRL-20168"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sparkfun/get-product', {'identifier': 'WRL-20168'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sparkfun/get-product", {
  "identifier": "WRL-20168"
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
	result, err := c.Run(ctx, "sparkfun/get-product", sandbase.Params{
		"identifier": "WRL-20168",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sparkfun/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `identifier` | string | yes | SparkFun SKU (e.g. WRL-20168), URL key (e.g. sparkfun-thing-plus-esp32-wroom-usb-c), or full sparkfun.com product URL.  |

## Details

This API retrieves full product details, pricing, inventory status, and category taxonomy for items in the SparkFun Electronics catalog. It requires a single identifier parameter, which accepts a SparkFun SKU, a product URL slug, or a complete product page URL.

### Use cases

- Checking current stock availability and pricing for a specific SparkFun part number.
- Importing product descriptions, specifications, and primary image assets into an inventory management system.
- Mapping SparkFun catalog items to internal category trees using their category hierarchy.
- Resolving SparkFun product links or URL slugs into structured part data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sparkfun/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"identifier": "WRL-20168"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `identifier` | string | Yes | SparkFun SKU (e.g. WRL-20168), URL key (e.g. sparkfun-thing-plus-esp32-wroom-usb-c), or full sparkfun.com product URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "id": 925,
      "name": "IoT & Wireless",
      "url": "https://www.sparkfun.com/iot-wireless.html",
      "url_key": "iot-wireless",
      "url_path": "iot-wireless"
    }
  ],
  "currency": "USD",
  "description": "The SparkFun ESP32 Thing Plus (USB-C) takes a proven IoT development foundation and adds highly requested hardware features. Powered by the ESP32-WROOM modul...",
  "image_url": "https://www.sparkfun.com/media/catalog/product/2/0/20168Diagonal.jpg?optimize=low&bg-color=255,255,255&fit=bounds&height=&width=",
  "name": "SparkFun Thing Plus - ESP32 WROOM (USB-C)",
  "price": 29.95,
  "regular_price": 29.95,
  "short_description": "This Feather-compatible ESP32 board features dual-core processing, WiFi, Bluetooth, a microSD slot, a USB-C port, and a plug-and-play Qwiic connector.",
  "sku": "WRL-20168",
  "source_url": "https://www.sparkfun.com/graphql",
  "stock_status": "IN_STOCK",
  "url": "https://www.sparkfun.com/sparkfun-thing-plus-esp32-wroom-usb-c.html",
  "url_key": "sparkfun-thing-plus-esp32-wroom-usb-c"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sku` | The unique SparkFun catalog part number, such as WRL-20168. |
| `name` | The full commercial name of the product. |
| `stock_status` | The current inventory availability status, such as IN_STOCK. |
| `price` | The current selling price of the item as a numeric value. |
| `currency` | The three-letter ISO currency code for the price values, typically USD. |
| `description` | The full text description and hardware specifications for the product. |
| `image_url` | The direct URL to the primary catalog product image. |
| `categories[].id` | The numeric identifier for a category assigned to this product. |
| `categories[].name` | The display name of a category associated with the product. |
| `url` | The canonical product page URL on sparkfun.com. |

### Notes

- The identifier parameter accepts three distinct formats: a standard SKU (e.g., WRL-20168), a URL key slug, or a full sparkfun.com URL.
- To find SKUs or URL keys across the catalog before looking up details, use [sparkfun/search-products](search-products.md).
- Related educational materials and guides for compatible hardware can be queried through [sparkfun/list-tutorials](list-tutorials.md).
- Data comes from SparkFun Electronics Catalog & and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sparkfun/get-product.json`](../../../catalog/models/sparkfun/get-product.json) · Store page: https://www.sandbase.ai/model/sparkfun/get-product
