# Ulta Beauty Product Details API: pricing, parameters and code examples

`ulta/get-product` · data API · Ulta Beauty · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ulta-beauty.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ulta%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Price, shades, ingredients or rating summary of a known Ulta product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ulta%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ulta%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ulta/get-product", "product_id": "pimprod2020265"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ulta/get-product', {'product_id': 'pimprod2020265'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ulta/get-product", {
  "product_id": "pimprod2020265"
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
	result, err := c.Run(ctx, "ulta/get-product", sandbase.Params{
		"product_id": "pimprod2020265",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ulta/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sku` | string |  | Item number of a shade or size (from `variants`); defaults to Ulta's default variant or the URL's `sku`. Pattern: ^[0-9]{5,10}$.  |
| `url` | string |  | A https://www.ulta.com/p/<slug>-<product_id>?sku=<item> URL.  |
| `product_id` | string |  | Ulta product id at the end of a /p/ URL, e.g. `pimprod2020265` or marketplace `mkt77012889` (as returned by search_products). Pattern: ^[A-Za-z][A-Za-z0-9]{2,38}[0-9]$.  |

## Details

This API retrieves product details for a single item from Ulta Beauty using a product ID or product page URL. It returns metadata including brand, category breadcrumbs, pricing, inventory status, ingredients, images, review metrics, and all available shade or size variants. You can optionally provide a specific SKU item number to target a specific variant.

### Use cases

- Monitor retail list prices, sale discounts, and stock availability for beauty products.
- Extract product ingredient lists and usage instructions for catalog enrichment.
- Track customer sentiment and rating distributions alongside sample reviews.
- Map product variants across different shades and sizes using their item numbers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ulta/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "pimprod2020265"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | No | Ulta product id at the end of a /p/ URL, e.g. `pimprod2020265` or marketplace `mkt77012889` (as returned by search_products). Pattern: ^[A-Za-z][A-Za-z0-9]{2,38}[0-9]$. |
| `sku` | string | No | Item number of a shade or size (from `variants`); defaults to Ulta's default variant or the URL's `sku`. Pattern: ^[0-9]{5,10}$. |
| `url` | string | No | A https://www.ulta.com/p/<slug>-<product_id>?sku=<item> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "Maybelline",
  "category": [
    "Makeup"
  ],
  "currency": "USD",
  "details": "#### Features\n\n- Oil-free\n- Fragrance free\n- Non-comedogenic\n- Dermatologist tested\n- Allergy-tested\n- Ophthalmologist tested\n- Suitable for sensitive skin\n\n...",
  "gtin": null,
  "images": [
    "https://media.ulta.com/i/ulta/2574526"
  ],
  "ingredients": "Isododecane, Cera Alba/Beeswax/Cire Dabeille, Copernicia Cerifera Cera/Carnauba Wax/Cire De Carnauba, Disteardimonium Hectorite, Aqua/Water/Eau, Alcohol Dena...",
  "kit_value": null,
  "list_price": "$13.99",
  "name": "Lash Sensational Sky High Waterproof Mascara",
  "observed_at_ms": 1798477332209,
  "price": 13.99,
  "product_id": "pimprod2020265",
  "questions_count": 77,
  "rating": 4.5,
  "recent_reviews": [
    {
      "comment": "I do love the color, and it works great when it's brand new. But I have found that it dries out pretty quickly, which makes it clumpy.",
      "created_date": "2026-12-23",
      "headline": "Pretty good purple",
      "location": "New Mexico",
      "nickname": "Kato",
      "rating": 4
    }
  ],
  "review_count": 11920,
  "review_summary": {
    "negative_comment": "I'm not normally a review writer. This was briefly my favorite mascara. I really loved how my lashes looked with it on and I was able to look past the formul...",
    "negative_headline": "WAND BENT",
    "positive_comment": "I had to try this because so many other influencers have been hyping it up. I figured it would fall flat just because most of the time the hype is not real, ...",
    "positive_headline": "Mascara delivers length, volume and separation"
  },
  "sale_price": null,
  "sku_id": "2574526",
  "stock_status": "InStock",
  "summary": "Maybelline Lash Sensational Sky High delivers lightweight lashes. No flaking or smudging. Brush reaches every lash for full volume and limitless length.",
  "url": "https://www.ulta.com/p/lash-sensational-sky-high-waterproof-mascara-pimprod2020265?sku=2574526",
  "usage": "For best results, hold Maybelline Lash Sensational Sky High mascara's flexible brush against lashes and extend from root to tip repeatedly until desired volu...",
  "variant_label": "Brownish Black",
  "variant_type": "Color",
  "variants": [
    {
      "image_url": "https://media.ultainc.com/i/ulta/2574526",
      "list_price": "$13.99",
      "name": "Brownish Black",
      "sale_price": null,
      "selected": true,
      "sku_id": "2574526",
      "url": "https://www.ulta.com/p/lash-sensational-sky-high-waterproof-mascara-pimprod2020265?sku=2574526"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique product identifier extracted from the URL or catalog. |
| `sku_id` | The specific item number of the selected variant, shade, or size. |
| `price` | The current selling price as a numeric float in the specified currency. |
| `stock_status` | The inventory availability status for the active SKU, such as 'InStock'. |
| `ingredients` | A comma-separated text string listing all cosmetic ingredients. |
| `rating` | Average customer rating score on a 5-point scale. |
| `review_count` | Total number of customer reviews submitted for the product. |
| `variants[]` | List of available product variations, each detailing shade or size names, individual SKUs, images, and prices. |
| `recent_reviews[].created_date` | Submission date of the individual customer review in YYYY-MM-DD format. |

### Notes

- Products can be queried by either `product_id` (e.g., `pimprod2020265`), `url`, or a combination of `product_id` and `sku`.
- When `sku` is omitted, the response defaults to the primary or preselected product variant.
- Product IDs can be obtained using [ulta/search-products](search-products.md).
- Data comes from Ulta Beauty and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ulta/get-product.json`](../../../catalog/models/ulta/get-product.json) · Store page: https://www.sandbase.ai/model/ulta/get-product
