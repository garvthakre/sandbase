# Pichau Product API: pricing, parameters and code examples

`pichau-com-br/product` · data API · Pichau · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pichau.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pichau-com-br%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For the full record of one product after search/category, by url_key or a pasted product URL (https://www.pichau.com.br/<url_key>).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pichau-com-br%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pichau-com-br%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pichau-com-br/product", "url_key": "placa-de-video-galax-geforce-rtx-5070-1-click-oc-12gb-gddr7-192-bit-57non7mdbroc-nac"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pichau-com-br/product', {'url_key': 'placa-de-video-galax-geforce-rtx-5070-1-click-oc-12gb-gddr7-192-bit-57non7mdbroc-nac'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pichau-com-br/product", {
  "url_key": "placa-de-video-galax-geforce-rtx-5070-1-click-oc-12gb-gddr7-192-bit-57non7mdbroc-nac"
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
	result, err := c.Run(ctx, "pichau-com-br/product", sandbase.Params{
		"url_key": "placa-de-video-galax-geforce-rtx-5070-1-click-oc-12gb-gddr7-192-bit-57non7mdbroc-nac",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pichau-com-br/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted product page URL, https://www.pichau.com.br/<url_key>. Give either url_key or url.  |
| `url_key` | string |  | Product slug (items[].url_key), e.g. placa-de-video-galax-geforce-rtx-5070-1-click-oc-12gb-gddr7-192-bit-57non7mdbroc-nac. Give either url_key or url.  |

## Details

The Pichau Product API retrieves the complete catalog record for an individual item on Pichau, including full descriptions, image galleries, technical specifications, and tax codes. Requests require either a product URL slug (`url_key`) or the full product page URL (`url`).

### Use cases

- Display full technical specification sheets and image galleries on an external product detail page.
- Monitor live inventory availability, remaining stock counts, and PIX cash discounts for hardware components.
- Ingest GTIN barcode identifiers and NCM fiscal codes for internal ERP and inventory mapping.
- Retrieve complete item details after finding product slugs through search or category endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pichau-com-br/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url_key": "placa-de-video-galax-geforce-rtx-5070-1-click-oc-12gb-gddr7-192-bit-57non7mdbroc-nac"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | No | A pasted product page URL, https://www.pichau.com.br/<url_key>. Give either url_key or url. |
| `url_key` | string | No | Product slug (items[].url_key), e.g. placa-de-video-galax-geforce-rtx-5070-1-click-oc-12gb-gddr7-192-bit-57non7mdbroc-nac. Give either url_key or url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "additional_info_html": "<table class=\"table table-specification\" cellspacing=\"0\">\r\n  <tbody>\r\n  <tr>\r\n  <th scope=\"row\" class=\"name-field Marca\"> Marca:</th>\r\n  <td class=\"value-fie...",
  "brand": {
    "id": 275,
    "name": "Galax",
    "url_key": "galax"
  },
  "categories": [
    {
      "name": "Hardware",
      "url": "https://www.pichau.com.br/hardware",
      "url_path": "hardware"
    }
  ],
  "club_exclusive": false,
  "description_html": "<link rel=\"stylesheet\" href=\"https://code.getmdl.io/1.3.0/material.red-green.min.css\" />\r\n<style type=\"text/css\">\r\n   :root {\r\n   /* IMAGEM FILETE DESKTOP */...",
  "distribution_center": "santa-catarina",
  "gtin": "4895147158600",
  "id": 62393,
  "image_url": "https://media.pichau.com.br/media/catalog/product/cache/74c1057f7991b4edb2bc7bdaa94de933/5/7/57non7mdbroc-nac1.jpg",
  "images": [
    {
      "label": "Placa de Video Galax GeForce RTX 5070 1-Click OC, 12GB, GDDR7, 192-bit, 57NON7MDBROC-NAC",
      "position": 0,
      "url": "https://media.pichau.com.br/media/catalog/product/cache/74c1057f7991b4edb2bc7bdaa94de933/5/7/57non7mdbroc-nac1.jpg"
    }
  ],
  "in_stock": false,
  "is_openbox": false,
  "is_presale": false,
  "labels": [],
  "meta_description": "Placa de Video Galax GeForce RTX 5070 1-Click OC, 12GB, GDDR7, 192-bit, 57NON7MDBROC-NAC, Núcleos CUDA 6144, Memória 12GB GDDR7, Pichau info",
  "meta_title": "Placa de Video Galax GeForce RTX 5070 1-Click OC, 12GB, GDDR7, 192-bit, 57NON7MDBROC-NAC",
  "name": "Placa de Video Galax GeForce RTX 5070 1-Click OC, 12GB, GDDR7, 192-bit, 57NON7MDBROC-NAC",
  "ncm": "85423190",
  "observed_at_ms": 1798477356296,
  "only_x_left_in_stock": null,
  "price": {
    "base": 8235.28,
    "cash": 6599.99,
    "cash_discount_percent": 15,
    "cash_method": "PIX",
    "currency": "BRL",
    "final": 7764.69,
    "max_installments": 12,
    "min_installment": 647.06
  },
  "product_set": "Placa de Vídeo",
  "product_type": "SimpleProduct",
  "promotion": null,
  "rating": {
    "count": 1,
    "percent": 100
  },
  "short_description_html": null,
  "sku": "57NON7MDBROC-NAC",
  "special_price": 7764.69,
  "stock_status": "OUT_OF_STOCK",
  "url": "https://www.pichau.com.br/placa-de-video-galax-geforce-rtx-5070-1-click-oc-12gb-gddr7-192-bit-57non7mdbroc-nac",
  "url_key": "placa-de-video-galax-geforce-rtx-5070-1-click-oc-12gb-gddr7-192-bit-57non7mdbroc-nac",
  "warranty": "12 Meses"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sku` | Merchant stock-keeping unit identifier string. |
| `gtin` | Global Trade Item Number barcode string. |
| `ncm` | Eight-digit Mercosul Common Nomenclature fiscal classification code. |
| `stock_status` | Current stock availability status string, such as 'OUT_OF_STOCK'. |
| `only_x_left_in_stock` | Integer count of remaining inventory units when stock is low, or null. |
| `price.cash` | Discounted checkout price in BRL when paying through instantaneous payment methods such as PIX. |
| `price.final` | Standard listed price in BRL before cash payment discounts. |
| `images[].url` | Direct URL to an image in the product gallery. |
| `additional_info_html` | Raw HTML string containing the product specification table. |
| `categories[].name` | Name of a category in the product breadcrumb hierarchy. |

### Notes

- You must pass either `url_key` or `url` in the request body; invalid slugs return a not_found error.
- Product slugs can be discovered using [pichau-com-br/search](search.md) or [pichau-com-br/category](category.md).
- Detailed credit card financing schedules can be queried separately with [pichau-com-br/installments](installments.md).
- Fields such as `promotion`, `short_description_html`, and `only_x_left_in_stock` evaluate to `null` when no data is set on the storefront.
- Data comes from Pichau and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pichau-com-br/product.json`](../../../catalog/models/pichau-com-br/product.json) · Store page: https://www.sandbase.ai/model/pichau-com-br/product
