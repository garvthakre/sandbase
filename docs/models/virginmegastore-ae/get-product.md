# Virgin Megastore UAE Product Details API: pricing, parameters and code examples

`virginmegastore-ae/get-product` · data API · Virgin Megastore UAE · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virgin-megastore-uae.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virginmegastore-ae%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get price, stock status and delivery promise for a known SKU (from search_products or suggest_products) or a pasted product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virginmegastore-ae%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virginmegastore-ae%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virginmegastore-ae/get-product", "product_code": "1156209"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virginmegastore-ae/get-product', {'product_code': '1156209'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virginmegastore-ae/get-product", {
  "product_code": "1156209"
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
	result, err := c.Run(ctx, "virginmegastore-ae/get-product", sandbase.Params{
		"product_code": "1156209",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virginmegastore-ae/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A virginmegastore.ae product URL containing `/p/{code}`; used when `product_code` is absent.  |
| `product_code` | string |  | Virgin Megastore SKU code, e.g. `1121015`. Pattern: ^[0-9]{3,12}$.  |

## Details

This API retrieves product details for an individual SKU from Virgin Megastore UAE using a product code or product page URL. Returned data includes product names, brands, AED pricing, stock availability, breadcrumb categories, image URLs, and estimated delivery text. If an invalid or unrecognized product code is supplied, the item is reported as not found.

### Use cases

- Check real-time AED prices and discounts for specific SKUs discovered via [virginmegastore-ae/search-products](search-products.md).
- Monitor product inventory status and stock color indicators for catalog items.
- Extract product descriptions, specifications, and high-resolution image URLs for catalog enrichment.
- Verify delivery promises and return canonical URLs from pasted virginmegastore.ae links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virginmegastore-ae/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_code": "1156209"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_code` | string | No | Virgin Megastore SKU code, e.g. `1121015`. Pattern: ^[0-9]{3,12}$. |
| `url` | string | No | A virginmegastore.ae product URL containing `/p/{code}`; used when `product_code` is absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "atp_color": "GREEN",
  "availability": "InStock",
  "brand": "SHARGE",
  "categories": [
    {
      "code": "n010000",
      "name": "Electronics & Accessories",
      "url": "https://www.virginmegastore.ae/en/electronics-accessories/c/n010000"
    }
  ],
  "code": "1156209",
  "currency": "AED",
  "delivery_promise": "Same-day to 2-day delivery",
  "description_html": "<p>Built to Last: Made with durable nylon braided material, this cable is designed to withstand over 10,000+ bends, making it tough and long-lasting. Safe an...",
  "image": "https://www.virginmegastore.ae/medias/1156209-main.jpg?context=bWFzdGVyfHJvb3R8Nzk2NjF8aW1hZ2UvanBlZ3xhRFl5TDJnd09TOHhNVEE1TWpJeU5qZ3dNVFk1TkM4eE1UVTJNakE1WD...",
  "images": [
    "https://www.virginmegastore.ae/medias/1156209-main.jpg?context=bWFzdGVyfHJvb3R8Nzk2NjF8aW1hZ2UvanBlZ3xhRFl5TDJnd09TOHhNVEE1TWpJeU5qZ3dNVFk1TkM4eE1UVTJNakE1WD..."
  ],
  "in_stock": true,
  "model": "C2C3MBLK",
  "name": "Sharge 240W USB-C To USB-C Cable 3m Black 480 Mbps Data Speed",
  "observed_at_ms": 1798477536171,
  "price_aed": 179,
  "url": "https://www.virginmegastore.ae/en/electronics-accessories/mobiles-accessories/mobile-accessories/mobile-cables-adaptors/sharge-240w-usb-c-to-usb-c-cable-3m-b...",
  "was_price_aed": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The unique Virgin Megastore SKU identifier. |
| `name` | The full commercial title of the product. |
| `price_aed` | The current selling price denominated in United Arab Emirates Dirham (AED). |
| `was_price_aed` | The previous struck-through price in AED before discount, or null if no discount applies. |
| `in_stock` | Boolean flag indicating whether the item is currently available for purchase. |
| `atp_color` | The site stock availability indicator code, such as GREEN. |
| `delivery_promise` | Text describing the expected delivery timeframe for the product. |
| `categories[].code` | Category identifier for each step in the product breadcrumb hierarchy. |
| `images[]` | List of direct URLs pointing to full-size product photos. |
| `observed_at_ms` | Epoch timestamp in milliseconds when the product details were recorded. |

### Notes

- Requests require either `product_code` (a 3 to 12 digit string) or a valid Virgin Megastore product `url` containing `/p/{code}`.
- Per-store inventory counts and emirate-specific delivery dates are not returned.
- You can source product codes using [virginmegastore-ae/search-products](search-products.md) or [virginmegastore-ae/suggest-products](suggest-products.md).
- Data comes from Virgin Megastore UAE and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virginmegastore-ae/get-product.json`](../../../catalog/models/virginmegastore-ae/get-product.json) · Store page: https://www.sandbase.ai/model/virginmegastore-ae/get-product
