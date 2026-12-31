# WooCommerce stores Product Details API: pricing, parameters and code examples

`woocommerce/get-product` · data API · WooCommerce stores · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/woocommerce-stores.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=woocommerce%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull product descriptions, pricing, stock, images, and variations from WooCommerce stores using a product URL or store domain with an ID, slug, or SKU.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=woocommerce%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=woocommerce%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "woocommerce/get-product", "url": "https://woocommerce.com/products/woocommerce-subscriptions/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('woocommerce/get-product', {'url': 'https://woocommerce.com/products/woocommerce-subscriptions/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("woocommerce/get-product", {
  "url": "https://woocommerce.com/products/woocommerce-subscriptions/"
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
	result, err := c.Run(ctx, "woocommerce/get-product", sandbase.Params{
		"url": "https://woocommerce.com/products/woocommerce-subscriptions/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/woocommerce/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | Product (or variation) id.  |
| `sku` | string |  | Exact SKU (case-insensitive).  |
| `url` | string |  | A product page URL on the store (https://example.com/product/<slug>/ or ?p=<id>). Implies store. Pattern: ^https?://.  |
| `slug` | string |  | Product slug, the last path segment of its URL.  |
| `store` | string |  | The store: a bare domain (example.com) or any URL on the store. Any WooCommerce site with the public Store API (/wp-json/wc/store/v1) enabled.  |

## Details

This API retrieves complete product details from any WooCommerce store by product ID, slug, SKU, or direct product URL. When querying by ID, slug, or SKU, the store domain or store URL must also be provided. It returns full text descriptions, taxonomy attributes, image links, stock status, pricing, and up to 100 variations for variable items.

### Use cases

- Extract current pricing, stock status, and variant options directly from a pasted product URL.
- Sync catalog data by looking up products using internal SKU codes.
- Inspect variable product options, including individual variation IDs and prices, for e-commerce comparison tools.
- Retrieve rich product descriptions, category classifications, and tags to populate external catalogs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/woocommerce/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://woocommerce.com/products/woocommerce-subscriptions/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | Product (or variation) id. |
| `sku` | string | No | Exact SKU (case-insensitive). |
| `slug` | string | No | Product slug, the last path segment of its URL. |
| `store` | string | No | The store: a bare domain (example.com) or any URL on the store. Any WooCommerce site with the public Store API (/wp-json/wc/store/v1) enabled. |
| `url` | string | No | A product page URL on the store (https://example.com/product/<slug>/ or ?p=<id>). Implies store. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attributes": [
    {
      "has_variations": false,
      "id": 10,
      "name": "Compatibility",
      "taxonomy": "pa_compatibility",
      "terms": [
        {
          "id": 33015,
          "name": "Cart & checkout blocks",
          "slug": "cart-checkout-blocks"
        }
      ]
    }
  ],
  "average_rating": 3.92,
  "brands": [],
  "categories": [
    {
      "id": 3936,
      "name": "Developed by Woo",
      "slug": "developed-by-woo"
    }
  ],
  "description": "Supercharge your business with subscriptions\n\nBuilt by Woo, WooCommerce Subscriptions helps you turn any shopper into a repeat customer. Build a predictable ...",
  "has_options": false,
  "id": 27147,
  "images": [
    "https://woocommerce.com/wp-content/uploads/2012/09/Woo_Subscriptions_icon-marketplace-160x160-2.png"
  ],
  "name": "WooCommerce Subscriptions",
  "observed_at_ms": 1798477466841,
  "on_sale": false,
  "parent": null,
  "prices": {
    "currency": "USD",
    "currency_symbol": "$",
    "max_price": null,
    "min_price": null,
    "price": 279,
    "regular_price": 279,
    "sale_price": 279
  },
  "review_count": 146,
  "short_description": "WooCommerce Subscriptions is a WooCommerce extension that lets customers subscribe to your products or services and pay on a weekly, monthly, or annual basis...",
  "sku": "WOO508",
  "slug": "woocommerce-subscriptions",
  "stock": {
    "availability": null,
    "is_in_stock": true,
    "is_on_backorder": false,
    "is_purchasable": true,
    "low_stock_remaining": null,
    "status": "in-stock"
  },
  "store": {
    "host": "woocommerce.com",
    "url": "https://woocommerce.com/"
  },
  "tags": [
    {
      "id": 3488,
      "name": "doubletake",
      "slug": "doubletake"
    }
  ],
  "type": "simple",
  "url": "https://woocommerce.com/products/woocommerce-subscriptions/",
  "variation_count": 0,
  "variations": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numerical identifier of the product or variation. |
| `sku` | The product's stock keeping unit identifier as a string. |
| `prices.price` | The current active price of the item in the currency specified by prices.currency. |
| `stock.is_in_stock` | Boolean flag indicating whether the item is currently available in inventory. |
| `stock.status` | The textual inventory status, such as 'in-stock' or 'out-of-stock'. |
| `attributes[].terms[].name` | The display name of a specific attribute value, such as an option size or compatibility type. |
| `categories[].slug` | The URL-safe string identifier for the category assigned to the product. |
| `images[]` | An array of direct URLs pointing to the hosted product image files. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the product data was retrieved. |

### Notes

- Providing the `url` parameter infers the store domain automatically, while `id`, `sku`, or `slug` lookups require specifying the `store` parameter.
- For variable products, up to 100 variations are included directly in the `variations` array; simple products return an empty list.
- The target store must have WooCommerce with the public Store API (`/wp-json/wc/store/v1`) accessible.
- Data comes from WooCommerce stores and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/woocommerce/get-product.json`](../../../catalog/models/woocommerce/get-product.json) · Store page: https://www.sandbase.ai/model/woocommerce/get-product
