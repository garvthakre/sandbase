# Hemköp Product Details API: pricing, parameters and code examples

`hemkop-se/get-product` · data API · Hemköp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hemk-p.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hemkop-se%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One known product from search_products, list_category_products, list_store_offers or a pasted hemkop.se/produkt/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hemkop-se/get-product", "product_code": "101233933_ST"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hemkop-se/get-product', {'product_code': '101233933_ST'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hemkop-se/get-product", {
  "product_code": "101233933_ST"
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
	result, err := c.Run(ctx, "hemkop-se/get-product", sandbase.Params{
		"product_code": "101233933_ST",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hemkop-se/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternative to product_code: a hemkop.se/produkt/{slug}-{product_code} URL.  |
| `product_code` | string |  | Product code such as 101205823_ST (from search results or the product URL tail). Pattern: ^[0-9]{1,20}_[A-Z]{1,4}$.  |

## Details

Returns complete details for a single Hemköp grocery product, including prices, nutritional facts, ingredient declarations, origin, and category taxonomy. You must supply either a Hemköp product code or a hemkop.se product URL. Pricing reflects Hemköp's national online catalog (store ID 4003).

### Use cases

- Look up complete nutritional and ingredient data using a product code found via [hemkop-se/search-products](search-products.md).
- Resolve a pasted hemkop.se product page URL to extract its structured EAN barcode and current price.
- Monitor stock availability and active promotional discounts for individual grocery SKUs.
- Map Hemköp items into external category trees using the structured breadcrumb hierarchy.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hemkop-se/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_code": "101233933_ST"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_code` | string | No | Product code such as 101205823_ST (from search results or the product URL tail). Pattern: ^[0-9]{1,20}_[A-Z]{1,4}$. |
| `url` | string | No | Alternative to product_code: a hemkop.se/produkt/{slug}-{product_code} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "basket_type": "ST",
  "breadcrumbs": [
    {
      "code": "N00",
      "name": "Alla varor",
      "path": "alla-varor/c"
    }
  ],
  "category_path": "mejeri-ost-och-agg/mjolk/mellanmjolk",
  "code": "101233933_ST",
  "compare_price": "11,63 kr",
  "compare_price_unit": "l",
  "country": "SE",
  "country_of_origin": "Sweden",
  "country_of_origin_statement": "Ursprung mjölk: Sverige",
  "currency": "SEK",
  "deposit_price": null,
  "description": "Mellanmjölk från våra svenska gårdar. Med lite längre hållbarhet. Fetthalt 1,5%. 1,5 liter.",
  "display_volume": "1,5l",
  "ean": "7340083443893",
  "extended_labels": [
    {
      "code": "Z64",
      "name": "Från Sverige"
    }
  ],
  "food_contact_name": "Axfood AB",
  "image_url": "https://assets.axfood.se/image/upload/f_auto,t_500/07340083443893_C1L1_s06",
  "ingredients": "INGREDIENSER Högpastöriserad MJÖLK, vitamin D.",
  "labels": [
    "swedish_flag"
  ],
  "language": "sv",
  "lowest_historical_price": null,
  "manufacturer": "Garant",
  "max_storage_temperature": "8°C",
  "min_storage_temperature": "2°C",
  "name": "Mellanmjölk Längre Hållbarhet 1,5%",
  "nutrition": {
    "basis": "100 gram",
    "nutrients": [
      {
        "daily_value_percent": null,
        "quantity": "195",
        "type": "energi",
        "unit": "kilojoule"
      }
    ]
  },
  "nutritional_claim": null,
  "observed_at_ms": 1798477542629,
  "online": true,
  "out_of_stock": false,
  "price": "17,45 kr",
  "price_unit": "kr/st",
  "price_value": 17.45,
  "promotions": [],
  "salable_online": true,
  "savings_amount": null,
  "storage_instructions": "Kylvara, förvaras vid max +8°C. Öppnad förpackning förvaras i kylskåp +8°C, hållbar ca 4–5 dagar. Men titta, lukta, smaka innan du kastar.",
  "url": "https://www.hemkop.se/produkt/mellanmjolk-langre-hallbarhet-1-5procent-101233933_ST",
  "usage_instructions": "KÄLLSORTERING Sorteras som pappersförpackning."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The unique Hemköp identifier for the product, consisting of numeric digits and a unit suffix. |
| `ean` | The international article number (EAN barcode) as a 13-digit numeric string. |
| `price_value` | The product's current retail price as a numeric float in SEK. |
| `compare_price` | The reference comparison price formatted as a string including the currency unit. |
| `ingredients` | Full ingredients declaration text in Swedish, with allergens capitalized. |
| `nutrition.nutrients[].type` | The nutrient category (such as energi or fett) measured per basis volume. |
| `breadcrumbs[].code` | The category identifier code for each node along the navigation path. |
| `out_of_stock` | Boolean flag indicating whether the item is currently unavailable for order. |

### Notes

- Provide either `product_code` (pattern `^[0-9]{1,20}_[A-Z]{1,4}$`, e.g., `101233933_ST`) or a full `url` string pointing to a hemkop.se product page.
- Find valid product identifiers by browsing categories via [hemkop-se/list-category-products](list-category-products.md) or running queries against [hemkop-se/search-products](search-products.md).
- Pricing and stock availability reflect Hemköp's national web store (storeId 4003) and may differ from regional physical stores.
- Data comes from Hemköp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hemkop-se/get-product.json`](../../../catalog/models/hemkop-se/get-product.json) · Store page: https://www.sandbase.ai/model/hemkop-se/get-product
