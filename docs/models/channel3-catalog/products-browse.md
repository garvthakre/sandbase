# Channel3 Products Browse API: pricing, parameters and code examples

`channel3-catalog/products-browse` · data API · Channel3 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/channel3.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=channel3-catalog%2Fproducts-browse#inspect)

**Price:** variable (reference: $0.006) · **Modes:** sync

Use for a grid of a brand's, a retailer's or a category's top products when there is no search phrase.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.006)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fproducts-browse#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fproducts-browse#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "channel3-catalog/products-browse", "limit": 10, "brand_ids": "MpZS"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('channel3-catalog/products-browse', {'limit': 10, 'brand_ids': 'MpZS'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("channel3-catalog/products-browse", {
  "limit": 10,
  "brand_ids": "MpZS"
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
	result, err := c.Run(ctx, "channel3-catalog/products-browse", sandbase.Params{
		"limit": 10,
		"brand_ids": "MpZS",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/channel3-catalog/products-browse` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `age` | string |  | Comma-separated age groups: newborn, infant, toddler, kids, adult.  |
| `limit` | number |  | Products to return, 1 to 30. First page only.  |
| `gender` | string |  | Product gender.  |
| `country` | string |  | ISO 3166-1 alpha-2 country, such as US or GB, for prices and offers.  |
| `on_sale` | boolean |  | True to return only products with an offer priced below its compare-at price.  |
| `currency` | string |  | ISO 4217 currency, such as USD. Inferred from country when unset.  |
| `language` | string |  | ISO 639-1 language, such as en. Inferred from country when unset.  |
| `brand_ids` | string |  | Comma-separated Channel3 brand ids to include (from brands/search).  |
| `max_price` | number |  | Highest price to include, in the request's currency.  |
| `min_price` | number |  | Lowest price to include, in the request's currency.  |
| `conditions` | string |  | Comma-separated offer conditions: new, used. Channel3's default is new, which also matches offers of unknown condition.  |
| `website_ids` | string |  | Comma-separated retailers to include, as Channel3 website ids or domains such as "nike.com".  |
| `availability` | string |  | Comma-separated availability: InStock, OutOfStock. Channel3's default is InStock.  |
| `category_ids` | string |  | Comma-separated category slugs to include (from categories/search). An unknown slug is refused.  |
| `exclude_brand_ids` | string |  | Comma-separated Channel3 brand ids to leave out.  |
| `exclude_website_ids` | string |  | Comma-separated retailers to leave out, as website ids or domains.  |
| `exclude_category_ids` | string |  | Comma-separated category slugs to leave out, with their descendants.  |

## Details

The Channel3 Products Browse endpoint returns up to 30 top-ranked products matching specific brand, retailer, or category filters. It is designed for querying product grids without a keyword search phrase. Requests accept filtering parameters such as brand IDs, category slugs, price thresholds, demographics, and regional locale options.

### Use cases

- Displaying a curated grid of top-selling items on a dedicated brand landing page.
- Presenting category-level product listings when a shopper navigates a taxonomy menu.
- Populating retailer storefront pages with available in-stock inventory.
- Filtering top products within a category by price range and on-sale status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/channel3-catalog/products-browse" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 10, "brand_ids": "MpZS"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Products to return, 1 to 30. First page only. |
| `min_price` | number | No | Lowest price to include, in the request's currency. |
| `max_price` | number | No | Highest price to include, in the request's currency. |
| `on_sale` | boolean | No | True to return only products with an offer priced below its compare-at price. |
| `brand_ids` | string | No | Comma-separated Channel3 brand ids to include (from brands/search). |
| `exclude_brand_ids` | string | No | Comma-separated Channel3 brand ids to leave out. |
| `website_ids` | string | No | Comma-separated retailers to include, as Channel3 website ids or domains such as "nike.com". |
| `exclude_website_ids` | string | No | Comma-separated retailers to leave out, as website ids or domains. |
| `category_ids` | string | No | Comma-separated category slugs to include (from categories/search). An unknown slug is refused. |
| `exclude_category_ids` | string | No | Comma-separated category slugs to leave out, with their descendants. |
| `gender` | string | No | Product gender. |
| `age` | string | No | Comma-separated age groups: newborn, infant, toddler, kids, adult. |
| `conditions` | string | No | Comma-separated offer conditions: new, used. Channel3's default is new, which also matches offers of unknown condition. |
| `availability` | string | No | Comma-separated availability: InStock, OutOfStock. Channel3's default is InStock. |
| `country` | string | No | ISO 3166-1 alpha-2 country, such as US or GB, for prices and offers. |
| `currency` | string | No | ISO 4217 currency, such as USD. Inferred from country when unset. |
| `language` | string | No | ISO 639-1 language, such as en. Inferred from country when unset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "products": [
    {
      "age": "adult",
      "brands": [
        {
          "id": "MpZS",
          "name": "Nike"
        }
      ],
      "category": {
        "has_children": false,
        "path": [
          {
            "slug": "apparel-accessories",
            "title": "Apparel & Accessories"
          }
        ],
        "slug": "sunglasses",
        "title": "Sunglasses"
      },
      "colors": [
        {
          "hex": "#826142",
          "percentage": 0.7449
        }
      ],
      "description": "These Nike Swerve polarized sunglasses feature a matte gold-tone round frame with brown tinted lenses. Designed for clarity and style, they include a logo pr...",
      "gender": "male",
      "id": "sWo8pzv",
      "images": [
        {
          "alt_text": "Gold round sunglasses with brown lenses on a white background.",
          "cleaned_url": "https://cdn.trychannel3.com/cleaned/v1/9a83612f-51f8-46a9-ac75-776bc286ebd7?aid=01MAYSK8ZW5HK1TTW4B3ZH9Y5Q&mid=NuBr",
          "is_main_image": true,
          "shot_type": "hero",
          "url": "https://cdn.trychannel3.com/9a83612f-51f8-46a9-ac75-776bc286ebd7?aid=01MAYSK8ZW5HK1TTW4B3ZH9Y5Q&mid=NuBr"
        }
      ],
      "key_features": [
        "Gold-tone"
      ],
      "materials": [
        "Plastic"
      ],
      "offers": [
        {
          "availability": "InStock",
          "condition": "new",
          "dimensions": {
            "height": {
              "number": 5.1,
              "unit": "cm"
            },
            "length": {
              "number": 14,
              "unit": "cm"
            },
            "weight": null,
            "width": {
              "number": 2,
              "unit": "cm"
            }
          },
          "domain": "farfetch.com",
          "price": {
            "compare_at_price": null,
            "currency": "USD",
            "price": 65
          },
          "return_policy": {
            "accepted": true,
            "free": true,
            "options": [
              {
                "free": true,
                "refund_types": "...",
                "restocking_fee_amount": null,
                "restocking_fee_percent": null,
                "return_fee": null,
                "return_methods": "...",
                "window_days": 30
              }
            ],
            "refund_types": [
              "full_refund"
            ],
            "restocking_fee": false,
            "return_fee": null,
            "return_methods": [
              "mail"
            ],
            "window_days": 30,
            "window_unlimited": false
          },
          "shipping_policy": {
            "delivery_days_max": 6,
            "fastest_delivery_days": 2,
            "free_shipping_minimum": {
              "amount": 400,
              "currency": "USD"
            },
            "options": [
              {
                "cost": null,
                "delivery_days_max": 6,
                "delivery_days_min": 2,
                "free_minimum": "...",
                "name": "Standard delivery"
              }
            ],
            "shipping_cost": null
          },
          "url": "https://buy.trychannel3.com/e7d48a15-ea11-5fc7-bde2-9c7af2c28377"
        }
      ],
      "ratings": null,
      "sticker_url": "https://cdn.trychannel3.com/stickers/4f9cbab520c49c61db8caa9cdee2ac732a52c40d4a93b28c922fd0015c4422e4-v2",
      "structured_attributes": {
        "eyewear-frame-design": [
          "Round"
        ],
        "eyewear-frame-material": [
          "Plastic"
        ],
        "eyewear-frame-pattern": [
          "Solid"
        ],
        "lens-pattern": [
          "Solid"
        ],
        "lens-polarization": [
          "Polarized"
        ],
        "overall-length": [
          "5.512 in"
        ],
        "temple-pattern": [
          "Logo"
        ]
      },
      "title": "Nike Swerve Polarized Sunglasses",
      "variants": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].id` | The unique Channel3 alphanumeric identifier for the product. |
| `products[].title` | The full display name of the product. |
| `products[].category.path` | The hierarchical breadcrumb list of category objects, each containing a slug and a title. |
| `products[].colors[].hex` | The detected hex color code string, such as '#826142', accompanied by its visual share percentage. |
| `products[].images[].url` | The direct URL to the product image asset on the CDN. |
| `products[].offers[].price.price` | The current numeric purchase price of the offer in the stated currency. |
| `products[].offers[].dimensions.height.number` | The numeric physical height measurement of the product, paired with its measurement unit. |
| `products[].offers[].return_policy.window_days` | The integer number of days allowed for customer returns under the seller's policy. |

### Notes

- Results are restricted to a single page containing at most 30 items; use [channel3-catalog/products-search](products-search.md) if you need keyword search or additional volume.
- Brand IDs can be resolved via [channel3-catalog/brands-search](brands-search.md), and category slugs must match valid values from [channel3-catalog/categories-search](categories-search.md).
- Offer pricing and availability are live at the time of query and may be cached for up to 24 hours, while general product metadata may be retained for up to 30 days.
- Data from this endpoint may not be used to train machine learning models or compile independent product catalogues.
- Data comes from Channel3 and is returned as the source publishes it.

### Pricing

$0.006 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/channel3-catalog/products-browse.json`](../../../catalog/models/channel3-catalog/products-browse.json) · Store page: https://www.sandbase.ai/model/channel3-catalog/products-browse
