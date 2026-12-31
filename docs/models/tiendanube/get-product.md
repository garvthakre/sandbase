# Tiendanube / Nuvemshop stores Product Details API: pricing, parameters and code examples

`tiendanube/get-product` · data API · Tiendanube / Nuvemshop stores · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tiendanube-nuvemshop-stores.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tiendanube%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull product details, pricing, variant inventory, SKUs, and images from Tiendanube or Nuvemshop stores using a product page URL or store ID and slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tiendanube%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tiendanube%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tiendanube/get-product", "url": "https://tienda.juguetesrasti.com.ar/productos/bimbi-5-cubos-apilables/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tiendanube/get-product', {'url': 'https://tienda.juguetesrasti.com.ar/productos/bimbi-5-cubos-apilables/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tiendanube/get-product", {
  "url": "https://tienda.juguetesrasti.com.ar/productos/bimbi-5-cubos-apilables/"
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
	result, err := c.Run(ctx, "tiendanube/get-product", sandbase.Params{
		"url": "https://tienda.juguetesrasti.com.ar/productos/bimbi-5-cubos-apilables/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tiendanube/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Product page URL, e.g. https://tienda.example.com/productos/<slug>/ (or /produtos/, /products/).  |
| `slug` | string |  | Product slug (the last path segment of its URL); requires store. Pattern: ^[^/?#\s]+/?$.  |
| `store` | string |  | The store: a bare domain (tienda.example.com, example.mitiendanube.com, example.lojavirtualnuvem.com.br) or any URL on it. Any Tiendanube / Nuvemshop storefront, including custom domains.  |

## Details

This API retrieves product information from any Tiendanube or Nuvemshop storefront using a product page URL, or by combining a store identifier with a product slug. It returns product details including descriptions, pricing, currencies, categorization, brand info, image URLs, and variant-level inventory and SKUs.

### Use cases

- Monitor price adjustments and discount rates for specific products across competitor Tiendanube stores.
- Check stock availability and inventory counts across product sizes and color variants.
- Synchronize product titles, descriptions, and category hierarchies into an external catalog or PIM system.
- Retrieve high-resolution product image URLs and SKUs using customer-submitted store links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tiendanube/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://tienda.juguetesrasti.com.ar/productos/bimbi-5-cubos-apilables/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Product slug (the last path segment of its URL); requires store. Pattern: ^[^/?#\s]+/?$. |
| `store` | string | No | The store: a bare domain (tienda.example.com, example.mitiendanube.com, example.lojavirtualnuvem.com.br) or any URL on it. Any Tiendanube / Nuvemshop storefront, including custom domains. |
| `url` | string | No | Product page URL, e.g. https://tienda.example.com/productos/<slug>/ (or /produtos/, /products/). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "BIMBI",
  "categories": [
    {
      "name": "MARCA",
      "path": "/marca/",
      "url": "https://tienda.juguetesrasti.com.ar/marca/"
    }
  ],
  "compare_at_price": null,
  "currency": "ARS",
  "description": "Estimulan la curiosidad del niño hacia los números y las letras.\nDespiertan el interés por descubrir colores y texturas.\nGeneran expectativas en el niño para...",
  "id": 46785783,
  "images": [
    "https://acdn-us.mitiendanube.com/stores/001/123/359/products/01-0042_11-d4e1fdae95ae90991015865501214822-1024-1024.webp"
  ],
  "in_stock": true,
  "name": "Bimbi 5 Cubos Apilables",
  "observed_at_ms": 1798477527693,
  "options": [],
  "payment_discount_method": null,
  "payment_discount_price": null,
  "price": 17829,
  "price_on_request": false,
  "sku": "01-0042",
  "slug": "bimbi-5-cubos-apilables",
  "stock": null,
  "store": {
    "host": "tienda.juguetesrasti.com.ar",
    "id": 1123359,
    "name": "Rasti",
    "platform_domain": "rasti2.mitiendanube.com",
    "url": "https://tienda.juguetesrasti.com.ar/"
  },
  "tags": [
    "bebe"
  ],
  "url": "https://tienda.juguetesrasti.com.ar/productos/bimbi-5-cubos-apilables/",
  "variants": [
    {
      "compare_at_price": null,
      "id": 124485154,
      "image": "https://acdn-us.mitiendanube.com/stores/001/123/359/products/01-0042_11-d4e1fdae95ae90991015865501214822-1024-1024.webp",
      "in_stock": true,
      "options": [],
      "payment_discount_price": null,
      "price": 17829,
      "price_on_request": false,
      "sku": "01-0042",
      "stock": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numerical identifier for the product. |
| `price` | The current selling price of the product as a decimal number. |
| `currency` | The three-letter ISO currency code for the product prices, such as ARS. |
| `in_stock` | Boolean flag indicating whether the product is currently available for purchase. |
| `images[]` | A list of full URLs pointing to the hosted product images. |
| `categories[].name` | The display name of the breadcrumb category assigned to the product. |
| `store.platform_domain` | The default platform subdomain for the store, such as on mitiendanube.com. |
| `variants[].id` | The unique numerical identifier for a specific product variant. |
| `variants[].sku` | The stock keeping unit identifier defined for the individual variant. |
| `variants[].in_stock` | Boolean flag indicating stock availability for the specific variant. |

### Notes

- Requests require either a complete product page URL via the 'url' parameter or both a 'store' domain and 'slug' parameter.
- The 'store' parameter accepts either custom storefront domains, platform domains (.mitiendanube.com or .lojavirtualnuvem.com.br), or any page URL from the target store.
- Numeric 'stock' counts return null when a merchant tracks availability as a binary in-stock state rather than publishing exact quantities.
- Data comes from Tiendanube / Nuvemshop stores and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tiendanube/get-product.json`](../../../catalog/models/tiendanube/get-product.json) · Store page: https://www.sandbase.ai/model/tiendanube/get-product
