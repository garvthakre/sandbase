# noon Product Details API: pricing, parameters and code examples

`noon/get-product` · data API · noon · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/noon.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=noon%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the price, availability, specifications and ratings of a specific noon product, after search_products or browse_category returned its sku or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=noon%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=noon%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "noon/get-product", "sku": "N70197716V"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('noon/get-product', {'sku': 'N70197716V'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("noon/get-product", {
  "sku": "N70197716V"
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
	result, err := c.Run(ctx, "noon/get-product", sandbase.Params{
		"sku": "N70197716V",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/noon/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sku` | string |  | noon product sku (`sku` or `sku_config` from a listing), e.g. `N70197716V`. Either `sku` or `url` is required. Pattern: ^[A-Za-z0-9]{6,32}$.  |
| `url` | string |  | A noon product page URL (`https://www.noon.com/{locale}/{slug}/{sku}/p/?o={offer}`); sku, locale and offer are taken from it.  |
| `locale` | string |  | Storefront and language; ignored when `url` carries one.  |
| `offer_code` | string |  | Seller offer to select (16 hex chars from a listing's `offer_code`); omitted selects the site's default offer. Pattern: ^[a-f0-9]{16}$.  |

## Details

The noon Get Product API returns comprehensive product details including title, specifications, imagery, customer ratings, and all seller offers available on the page. Requests require either a product `sku` or a direct noon product `url`. An optional `locale` parameter configures the target storefront, while `offer_code` allows choosing a specific seller's offer.

### Use cases

- Checking stock levels, pricing, and estimated delivery dates across all sellers listing a specific item.
- Extracting structured attributes and specifications, such as capacity, material, and color, into an external catalog.
- Tracking seller discounts and list prices against specific marketplace merchant codes.
- Fetching aggregate review scores and preview comments for items found through product search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/noon/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sku": "N70197716V"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Storefront and language; ignored when `url` carries one. |
| `offer_code` | string | No | Seller offer to select (16 hex chars from a listing's `offer_code`); omitted selects the site's default offer. Pattern: ^[a-f0-9]{16}$. |
| `sku` | string | No | noon product sku (`sku` or `sku_config` from a listing), e.g. `N70197716V`. Either `sku` or `url` is required. Pattern: ^[A-Za-z0-9]{6,32}$. |
| `url` | string | No | A noon product page URL (`https://www.noon.com/{locale}/{slug}/{sku}/p/?o={offer}`); sku, locale and offer are taken from it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": "in_stock",
  "best_seller": null,
  "brand": "Philips",
  "brand_code": "philips",
  "brand_url": "https://www.noon.com/uae-en/philips/",
  "breadcrumbs": [
    {
      "code": "",
      "name": "Home"
    }
  ],
  "category_code": "home-and-kitchen",
  "country_code": "AE",
  "currency": "AED",
  "description_html": "<p>Crispy outside, tender inside. Unique RapidAir technology saves time and energy, without compromising on taste. Watch through the cooking window while you...",
  "feature_bullets": [
    "13 cooking methods at the touch of a button:Air fry, bake, grill, roast and more. Set time and temperature manually or use the preset functions to unlock 13 ..."
  ],
  "image_urls": [
    "https://f.nooncdn.com/p/pzsku/ZE7A747101F378480946FZ/45/_/1780912752/673e100f-e43f-40c6-805e-689c7497ed54.jpg"
  ],
  "locale": "uae-en",
  "name": "Philips Airfryer 2000 series 6.2L,9 preset functions,see-through Cooking window,HomeID App,Deliciously crisp with RapidAir technology- NA230/09 6.2 L 1700 W ...",
  "observed_at_ms": 1798477207543,
  "offers": [
    {
      "catalog_tag": "noon exclusive",
      "currency": "AED",
      "current_price": 257.99,
      "discount_percent": 22,
      "estimated_delivery": "GET IN 1 HR 19 MINS",
      "estimated_delivery_date": "12-28-2026, 18:19:06",
      "flags": [
        "rocket"
      ],
      "is_buyable": true,
      "is_returnable": true,
      "offer_code": "c5e98be52562703e",
      "partner_code": "p-9404",
      "price": 329,
      "return_policy": "Easy and Hassle Free Returns",
      "sale_price": 257.99,
      "seller_rating": {
        "count": 202629,
        "value": 4
      },
      "shipping_fee_message": null,
      "sku": "N70197716V-1",
      "stock": 2,
      "store_name": "noon",
      "warranty": "2 year manufacturer warranty"
    }
  ],
  "rating": {
    "count": 376,
    "value": 4.7
  },
  "reviews_preview": [
    {
      "author": "Mohamed S.",
      "comment": "Very happy with this air fryer. It heats up quickly, cooks food evenly, and is easy to use and clean. The 6.2L capacity is great for family meals, and the vi...",
      "rating": 5,
      "title": "Excellent Air fryer ⭐⭐⭐⭐⭐",
      "updated_at": "2026-07-13T19:38:58Z"
    }
  ],
  "selected_offer_code": "c5e98be52562703e",
  "sku": "N70197716V",
  "sku_config": "N70197716V",
  "specifications": [
    {
      "code": "installation",
      "name": "Installation",
      "value": "Countertop"
    }
  ],
  "url": "https://www.noon.com/uae-en/philips-airfryer-2000-series-6-2l-9-preset-functions-see-through-cooking-window-homeid-app-deliciously-crisp-with-rapidair-techno...",
  "variants": [
    {
      "offer_count": 13,
      "sku": "N70197716V-1",
      "variant": ""
    }
  ],
  "video_url": "https://a.nooncdn.com/cms/pages/20250813/34e79dc9c52a82d66c487dcb78f80c0a/N70197716V.mp4"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `availability` | Overall product availability status, such as "in_stock". |
| `specifications[]` | List of technical specifications and attributes, each containing a code, label name, and value. |
| `offers[]` | Array of all seller listings on the product page, detailing pricing, delivery estimates, seller ratings, and stock. |
| `offers[].current_price` | Active purchase price from the seller in the local currency. |
| `offers[].stock` | Number of units currently available from the given seller. |
| `offers[].estimated_delivery_date` | Estimated delivery arrival timestamp string for the seller's fulfillment method. |
| `rating.value` | Average customer rating score on a 5-point scale. |
| `selected_offer_code` | Hexadecimal identifier of the seller offer selected by default or specified in the request. |
| `reviews_preview[].comment` | Text body of an embedded customer review. |

### Notes

- Either `sku` or `url` is required; passing `url` extracts the SKU, locale, and offer code directly from the link.
- The storefront defaults to `uae-en`, but can be set to other regions such as `saudi-en` using the `locale` parameter.
- Product SKUs and URLs can be retrieved using [noon/search-products](search-products.md) or [noon/browse-category](browse-category.md).
- Data comes from noon and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/noon/get-product.json`](../../../catalog/models/noon/get-product.json) · Store page: https://www.sandbase.ai/model/noon/get-product
