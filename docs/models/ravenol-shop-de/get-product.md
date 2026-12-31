# Ravenol Shop Product Details API: pricing, parameters and code examples

`ravenol-shop-de/get-product` · data API · Ravenol Shop · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ravenol-shop.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ravenol-shop-de%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get specifications, datasheets, pack sizes, and availability for lubricants from ravenol-shop.de using an article ID, order number, or product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ravenol-shop-de/get-product", "article_id": 407, "ordernumber": "1141091-004"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ravenol-shop-de/get-product', {'article_id': 407, 'ordernumber': '1141091-004'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ravenol-shop-de/get-product", {
  "article_id": 407,
  "ordernumber": "1141091-004"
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
	result, err := c.Run(ctx, "ravenol-shop-de/get-product", sandbase.Params{
		"article_id": 407,
		"ordernumber": "1141091-004",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ravenol-shop-de/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Product detail URL on ravenol-shop.de (with or without `www.`, query ignored), e.g. https://www.ravenol-shop.de/turbinenoel/ravenol-turbo-oil-t46. Either `url` or `article_id`.  |
| `article_id` | number |  | Numeric Shopware article id (search_products `article_id`, e.g. 749). Either `url` or `article_id`.  |
| `ordernumber` | string |  | Variant ordernumber to select, e.g. 1331115-208 (the 208 L drum). Unknown numbers are `not_found`. Pattern: ^[0-9A-Za-z._-]{1,40}$.  |

## Details

This API retrieves detailed product page data from ravenol-shop.de, including names, descriptions, images, technical datasheets, and category paths. It returns full pricing, availability, and packaging specifications for a selected pack-size variant alongside a list of all other available variants. Requests require either a numeric Shopware article ID or the product detail page URL, with an optional variant order number.

### Use cases

- Check the current gross EUR price, GTIN-13 barcode, and stock status for a specific oil container size.
- Fetch technical PDF datasheet URLs and product specifications for engine oils and lubricants.
- Retrieve the full list of available pack sizes and pricing options for a product found via search.
- Monitor delivery timeframes and base prices per liter across different packaging volumes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ravenol-shop-de/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"article_id": 407, "ordernumber": "1141091-004"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `article_id` | number | No | Numeric Shopware article id (search_products `article_id`, e.g. 749). Either `url` or `article_id`. |
| `ordernumber` | string | No | Variant ordernumber to select, e.g. 1331115-208 (the 208 L drum). Unknown numbers are `not_found`. Pattern: ^[0-9A-Za-z._-]{1,40}$. |
| `url` | string | No | Product detail URL on ravenol-shop.de (with or without `www.`, query ignored), e.g. https://www.ravenol-shop.de/turbinenoel/ravenol-turbo-oil-t46. Either `url` or `article_id`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "article_id": 407,
  "brand": "RAVENOL",
  "breadcrumb": [
    "PKW"
  ],
  "canonical_url": "https://www.ravenol-shop.de/motoroel/5w-40/ravenol-rup-5w40-racing",
  "category": "PKW > Motoröl > SAE 5W-40",
  "datasheet_url": "https://www.ravenol.de/storage/app/media/product-pdf/Tdb_1141091_de.pdf",
  "description": "Persönliche Empfehlung von Ralf Schumacher. RAVENOL RUP Racing Ultra Performance SAE 5W-40 ist ein modernes PAO (Polyalphaolefin) basiertes, vollsynthetische...",
  "detail_id": "1101",
  "images": [
    "https://www.ravenol-shop.de/media/image/0a/21/37/1141091-004-Motoroel-RUP-5w40-Racing-oel-vollsynthetisch.jpg"
  ],
  "manufacturer": "RAVENOL",
  "name": "RAVENOL RUP Racing Ultra Performance SAE 5W-40",
  "observed_at_ms": 1798477390882,
  "pack_sizes": [
    {
      "label": "1 Liter",
      "option_id": "1",
      "selected": false
    }
  ],
  "requested_url": "https://www.ravenol-shop.de/detail/index/sArticle/407?number=1141091-004",
  "review_count": 25,
  "selected_variant": {
    "availability": "InStock",
    "base_price": 19.62,
    "base_unit": "1 Liter",
    "currency": "EUR",
    "delivery_text": "Lieferzeit: 2-5 Werktage",
    "gtin13": "4014835853317",
    "ordernumber": "1141091-004",
    "pack_size": "4 Liter",
    "price": 78.49,
    "tax_included": true,
    "unit_content": "4 Liter",
    "unit_text": "4 Liter (19,62 € * / 1 Liter)",
    "weight": "3.7 kg"
  },
  "url": "https://www.ravenol-shop.de/motoroel/5w-40/ravenol-rup-5w40-racing?number=1141091-004",
  "variants": [
    {
      "availability": "InStock",
      "currency": "EUR",
      "ordernumber": "1141091-004",
      "price": 78.49,
      "selected": true,
      "url": "https://www.ravenol-shop.de/motoroel/5w-40/ravenol-rup-5w40-racing?number=1141091-004"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `article_id` | The numeric Shopware internal identifier for the product. |
| `name` | The full commercial name of the product. |
| `datasheet_url` | The direct URL to the official manufacturer product PDF datasheet. |
| `selected_variant.ordernumber` | The SKU or order number corresponding to the currently selected pack-size variant. |
| `selected_variant.price` | The gross price of the selected variant in EUR, including taxes. |
| `selected_variant.base_price` | The calculated unit price per reference volume in EUR, usually per 1 Liter. |
| `selected_variant.gtin13` | The 13-digit EAN/GTIN barcode for the selected pack size. |
| `selected_variant.availability` | The schema.org stock status of the selected item, such as InStock. |
| `pack_sizes[].label` | The descriptive text label for a configurator option, such as container volume. |
| `variants[].price` | The gross price in EUR for an alternate packaging variant. |

### Notes

- You must provide either `article_id` or `url`; if both are supplied, either can resolve the product.
- Omitting `ordernumber` defaults to the shop's primary variant (typically the smallest volume), though all variant prices remain listed in `variants`.
- Unknown or mismatched `ordernumber` values return a `not_found` error.
- Product IDs and URLs can be discovered using [ravenol-shop-de/search-products](search-products.md) or [ravenol-shop-de/list-category](list-category.md).
- Data comes from Ravenol Shop and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ravenol-shop-de/get-product.json`](../../../catalog/models/ravenol-shop-de/get-product.json) · Store page: https://www.sandbase.ai/model/ravenol-shop-de/get-product
