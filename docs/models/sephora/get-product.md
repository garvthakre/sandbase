# Sephora Product Details API: pricing, parameters and code examples

`sephora/get-product` · data API · Sephora · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sephora.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sephora%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Price, variants, stock and rating summary for one Sephora product (`P…` id or a sephora.com/product/ URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sephora%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sephora%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sephora/get-product", "product_id": "P510799"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sephora/get-product', {'product_id': 'P510799'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sephora/get-product", {
  "product_id": "P510799"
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
	result, err := c.Run(ctx, "sephora/get-product", sandbase.Params{
		"product_id": "P510799",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sephora/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A https://www.sephora.com/product/<slug>-P<digits> URL; a `skuId` query selects the item.  |
| `sku_id` | string |  | Item (shade or size) to select as `current_sku`, e.g. `2764421`. Pattern: ^[0-9]{5,10}$.  |
| `product_id` | string |  | P-number at the end of a sephora.com/product/ URL, e.g. `P510799`. Pattern: ^[pP][0-9]{3,11}$.  |

## Details

Returns product details for a single Sephora US item, including current pricing, rating metrics, description, ingredients, and all available shade or size variants with their inventory status. It accepts either a Sephora product ID (P-number), a full product URL, and optionally a specific SKU ID to select.

### Use cases

- Track stock availability and list or sale prices across all shade and size variations of a product.
- Extract cosmetic ingredient lists and usage instructions for catalog enrichment.
- Monitor customer sentiment through ratings, review counts, and generated review summaries.
- Map a Sephora product's hierarchical category path for internal taxonomy synchronization.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sephora/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "P510799"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | No | P-number at the end of a sephora.com/product/ URL, e.g. `P510799`. Pattern: ^[pP][0-9]{3,11}$. |
| `sku_id` | string | No | Item (shade or size) to select as `current_sku`, e.g. `2764421`. Pattern: ^[0-9]{5,10}$. |
| `url` | string | No | A https://www.sephora.com/product/<slug>-P<digits> URL; a `skuId` query selects the item. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "MAC Cosmetics",
  "brand_url": "https://www.sephora.com/brand/mac-cosmetics",
  "categories": [
    {
      "category_id": "cat140006",
      "name": "Makeup",
      "url": "https://www.sephora.com/shop/makeup-cosmetics"
    }
  ],
  "current_sku": {
    "image_url": "https://www.sephora.com/productimages/sku/s2764421-main-zoom.jpg",
    "in_stock": true,
    "is_limited_edition": false,
    "is_new": false,
    "is_online_only": false,
    "is_sephora_exclusive": false,
    "list_price": {
      "currency": "USD",
      "display": "$25.00",
      "max": 25,
      "min": 25
    },
    "only_few_left": false,
    "pickup_eligible": true,
    "sale_price": null,
    "same_day_eligible": true,
    "size": "0.12 oz",
    "sku_id": "2764421",
    "url": "https://www.sephora.com/product/mac-cosmetics-m-a-cximal-silky-matte-lipstick-P510799?skuId=2764421",
    "value_price": null,
    "variation_description": "light beige toned rose",
    "variation_value": "Honeylove"
  },
  "description": "What it is: A silky matte lipstick with up to 12-hour, full-coverage color and up to eight-hour moisture in a creamy formula that conditions and nourishes li...",
  "highlights": [
    "Matte Finish"
  ],
  "ingredients": "Octyldodecanol, Neopentyl Glycol Diheptanoate, Synthetic Wax, Pentaerythrityl Tetraisostearate, Trimethylpentanediol\\Adipic Acid\\Glycerin Crosspolymer, Silic...",
  "loves_count": 359168,
  "name": "M·A·Cximal Silky Matte 12HR Wear Lipstick",
  "observed_at_ms": 1798477403553,
  "product_id": "P510799",
  "rating": 4.5842,
  "review_count": 796,
  "review_summary": "Reviews often mention pigment for rich color payoff, with positive feedback on shade range and overall comfort during wear. Some reviewers note a bit of dryn...",
  "suggested_usage": "Suggested Usage: -Apply lipstick directly to lips. Pro tips: -Define lips with Lip Liner Pencil or layer on Lipglass Lip Gloss (each sold separately) for a h...",
  "url": "https://www.sephora.com/product/mac-cosmetics-m-a-cximal-silky-matte-lipstick-P510799",
  "variants": [
    {
      "image_url": "https://www.sephora.com/productimages/sku/s2764454-main-zoom.jpg",
      "in_stock": true,
      "is_limited_edition": false,
      "is_new": false,
      "is_online_only": false,
      "is_sephora_exclusive": false,
      "list_price": {
        "currency": "USD",
        "display": "$25.00",
        "max": 25,
        "min": 25
      },
      "only_few_left": false,
      "pickup_eligible": true,
      "sale_price": null,
      "same_day_eligible": true,
      "size": "0.12 oz",
      "sku_id": "2764454",
      "url": "https://www.sephora.com/product/mac-cosmetics-m-a-cximal-silky-matte-lipstick-P510799?skuId=2764454",
      "value_price": null,
      "variation_description": "muted reddish taupe brown",
      "variation_value": "Taupe"
    }
  ],
  "variation_type": "Color"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The Sephora product identifier starting with 'P' followed by digits. |
| `current_sku.sku_id` | The identifier of the active or selected item variant. |
| `current_sku.in_stock` | Boolean indicating whether the active variant is available for online purchase. |
| `current_sku.list_price.display` | Formatted retail price string including currency symbol. |
| `categories[].category_id` | Identifier for each category node in the product's taxonomy hierarchy. |
| `rating` | Average user rating on a 5-point scale, represented as a float. |
| `loves_count` | Total number of times users have saved or favorited the product on Sephora. |
| `ingredients` | Full ingredient formulation text as provided on the product page. |
| `variants[].variation_value` | The specific shade name, size, or style designation for a variant. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved. |

### Notes

- Products can be queried by `product_id` (matching `^[pP][0-9]{3,11}$`) or by providing a full Sephora product `url`.
- You can select a specific variant as `current_sku` by passing its numeric `sku_id` or by including a `skuId` query parameter in the `url`.
- Product IDs can be discovered by listing items using [sephora/search-products](search-products.md) or browsing via [sephora/category-products](category-products.md).
- Data comes from Sephora and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sephora/get-product.json`](../../../catalog/models/sephora/get-product.json) · Store page: https://www.sandbase.ai/model/sephora/get-product
