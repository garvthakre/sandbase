# Channel3 Products Search by Image API: pricing, parameters and code examples

`channel3-catalog/products-search-by-image` · data API · Channel3 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/channel3.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=channel3-catalog%2Fproducts-search-by-image#inspect)

**Price:** variable (reference: $0.006) · **Modes:** sync

Use when you have a photo or product image and want products that look like it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.006)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fproducts-search-by-image#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fproducts-search-by-image#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "channel3-catalog/products-search-by-image", "image_url": "https://cdn.trychannel3.com/logo-brand-MpZS"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('channel3-catalog/products-search-by-image', {'image_url': 'https://cdn.trychannel3.com/logo-brand-MpZS'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("channel3-catalog/products-search-by-image", {
  "image_url": "https://cdn.trychannel3.com/logo-brand-MpZS"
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
	result, err := c.Run(ctx, "channel3-catalog/products-search-by-image", sandbase.Params{
		"image_url": "https://cdn.trychannel3.com/logo-brand-MpZS",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/channel3-catalog/products-search-by-image` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `age` | string |  | Comma-separated age groups: newborn, infant, toddler, kids, adult.  |
| `limit` | number |  | Products to return, 1 to 30.  |
| `gender` | string |  | Product gender.  |
| `country` | string |  | ISO 3166-1 alpha-2 country, such as US or GB, for prices and offers.  |
| `on_sale` | boolean |  | True to return only products with an offer priced below its compare-at price.  |
| `currency` | string |  | ISO 4217 currency, such as USD. Inferred from country when unset.  |
| `language` | string |  | ISO 639-1 language, such as en. Inferred from country when unset.  |
| `brand_ids` | string |  | Comma-separated Channel3 brand ids to include (from brands/search).  |
| `image_url` | string |  | The public URL of the image to search by. Give this or base64_image.  |
| `max_price` | number |  | Highest price to include, in the request's currency.  |
| `min_price` | number |  | Lowest price to include, in the request's currency.  |
| `conditions` | string |  | Comma-separated offer conditions: new, used. Channel3's default is new, which also matches offers of unknown condition.  |
| `page_token` | string |  | The next_page_token a previous answer returned, to fetch the next page.  |
| `website_ids` | string |  | Comma-separated retailers to include, as Channel3 website ids or domains such as "nike.com".  |
| `availability` | string |  | Comma-separated availability: InStock, OutOfStock. Channel3's default is InStock.  |
| `base64_image` | string |  | The image to search by, base64-encoded with no data: prefix. Give this or image_url.  |
| `category_ids` | string |  | Comma-separated category slugs to include (from categories/search). An unknown slug is refused.  |
| `exclude_brand_ids` | string |  | Comma-separated Channel3 brand ids to leave out.  |
| `exclude_website_ids` | string |  | Comma-separated retailers to leave out, as website ids or domains.  |
| `exclude_category_ids` | string |  | Comma-separated category slugs to leave out, with their descendants.  |

## Details

Returns products that visually match an input image, ordered by visual similarity with the closest match first. It requires either a public image URL or a base64-encoded image string, along with optional filters for price, brand, retailer, and category. If you want to search by text keywords or combine text with an image, use [channel3-catalog/products-search](products-search.md) instead.

### Use cases

- Find matching retail products from a photo uploaded by a shopper.
- Locate identical or visually similar sneakers across multiple retailer domains.
- Filter visual search results by specific price ranges, sale statuses, or in-stock availability.
- Recommend alternative products matching the visual style of an out-of-stock item.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/channel3-catalog/products-search-by-image" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"image_url": "https://cdn.trychannel3.com/logo-brand-MpZS"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `image_url` | string | No | The public URL of the image to search by. Give this or base64_image. |
| `base64_image` | string | No | The image to search by, base64-encoded with no data: prefix. Give this or image_url. |
| `limit` | number | No | Products to return, 1 to 30. |
| `page_token` | string | No | The next_page_token a previous answer returned, to fetch the next page. |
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
  "next_page_token": "eyJjYWNoZV9rZXkiOiAic2VhcmNoOjNkZjc5N2ZlNDgzOTE0ZjUiLCAib2ZmZXJfcG9saWNpZXMiOiB0cnVlLCAib2Zmc2V0IjogMjB9",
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
        "slug": "sneakers",
        "title": "Sneakers"
      },
      "colors": [
        {
          "hex": "#c5c4c6",
          "percentage": 0.3846
        }
      ],
      "description": "Step back in time with the Nike Air DT Max '96 Low, a reissue of a classic trainer. These shoes blend retro style with modern street-ready flair. Featuring i...",
      "gender": null,
      "id": "ergPkE4",
      "images": [
        {
          "alt_text": "Front view of black and white Nike Air Dt Max '96 Low sneaker.",
          "cleaned_url": "https://cdn.trychannel3.com/cleaned/v1/568446c1-2766-4d80-a70e-77825346ea19?aid=01MAYSK9ACP27XH6DBAW8CGH44&mid=61sn",
          "is_main_image": true,
          "shot_type": "hero",
          "url": "https://cdn.trychannel3.com/568446c1-2766-4d80-a70e-77825346ea19?aid=01MAYSK9ACP27XH6DBAW8CGH44&mid=61sn"
        }
      ],
      "key_features": [
        "Mixed-material upper for durability and structure"
      ],
      "materials": [
        "nubuck"
      ],
      "offers": [
        {
          "availability": "InStock",
          "condition": "new",
          "dimensions": null,
          "domain": "finishline.com",
          "price": {
            "compare_at_price": 170,
            "currency": "USD",
            "price": 105
          },
          "return_policy": {
            "accepted": true,
            "free": null,
            "options": [
              {
                "free": null,
                "refund_types": "...",
                "restocking_fee_amount": null,
                "restocking_fee_percent": null,
                "return_fee": null,
                "return_methods": "...",
                "window_days": 45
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
            "window_days": 45,
            "window_unlimited": false
          },
          "shipping_policy": {
            "delivery_days_max": null,
            "fastest_delivery_days": null,
            "free_shipping_minimum": {
              "amount": 75,
              "currency": "USD"
            },
            "options": [
              {
                "cost": "...",
                "delivery_days_max": null,
                "delivery_days_min": null,
                "free_minimum": "...",
                "name": "Standard"
              }
            ],
            "shipping_cost": {
              "amount": 9.99,
              "currency": "USD"
            }
          },
          "url": "https://buy.trychannel3.com/3f3a20c6-d05e-5f00-bea3-5b8ee4bd9464"
        }
      ],
      "ratings": {
        "count": 6,
        "source_count": 1,
        "value": 4.7
      },
      "sticker_url": "https://cdn.trychannel3.com/stickers/9f52e0bb9487a1c5c2aad26c803488e36b5d4993464f8efbe0abb9417576589a-v2",
      "structured_attributes": {
        "activity": [
          "Training"
        ],
        "ankle-collar-style": [
          "Low cut"
        ],
        "closure-type": [
          "Lace-up"
        ],
        "footwear-cut": [
          "Low cut"
        ],
        "footwear-material": [
          "Synthetic"
        ],
        "footwear-support-type": [
          "Neutral"
        ],
        "heel-height-type": [
          "Flat"
        ],
        "insole-material": [
          "Memory foam"
        ],
        "lining-material": [
          "Textile"
        ],
        "occasion-style": [
          "Casual"
        ],
        "outsole-material": [
          "Rubber"
        ],
        "pattern": [
          "Graphic"
        ],
        "shoe-collar-height": [
          "Low-top"
        ],
        "shoe-features": [
          "Cushioned"
        ],
        "shoe-fit": [
          "Regular"
        ],
        "sneaker-style": [
          "Athletic"
        ],
        "toe-style": [
          "Round"
        ],
        "upper-material": [
          "Nubuck"
        ]
      },
      "title": "Nike Air Dt Max '96 Low",
      "variants": {
        "options": [
          {
            "name": "Color",
            "values": [
              {
                "available": null,
                "exists": true,
                "label": "Black/Metallic Gold/White",
                "product_id": "ergPkE4",
                "thumbnail_url": "https://cdn.trychannel3.com/stickers/9f52e0bb9487a1c5c2aad26c803488e36b5d4993464f8efbe0abb9417576589a-v2"
              }
            ]
          }
        ],
        "selected": [
          {
            "label": "Black/Metallic Gold/White",
            "name": "Color"
          }
        ]
      }
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_page_token` | An opaque token string used in the page_token parameter of a subsequent request to retrieve the next page of results. |
| `products[].id` | The unique identifier string for the matched product. |
| `products[].title` | The full name or display title of the product. |
| `products[].colors[].hex` | The hex color code identified in the product, such as #c5c4c6. |
| `products[].colors[].percentage` | The proportion of the product surface represented by the color, expressed as a decimal between 0 and 1. |
| `products[].images[].url` | The public URL pointing to an image asset for the product. |
| `products[].offers[].price.price` | The current selling price of the offer in the specified currency. |
| `products[].offers[].price.compare_at_price` | The original or list price used to show markdowns and sales. |
| `products[].offers[].domain` | The retailer or merchant domain name selling the product, such as finishline.com. |
| `products[].ratings.value` | The average review score for the product on a numeric scale. |

### Notes

- You must provide either image_url or base64_image; base64 strings must not include a data: prefix.
- Results can be paged using page_token, and each request accepts a limit between 1 and 30 items.
- Valid category identifiers must be queried via [channel3-catalog/categories-search](categories-search.md), as unknown category slugs will result in an error.
- Offer prices and availability are real-time and may be retained for up to 24 hours, while other product details may be cached for up to 30 days.
- Data comes from Channel3 and is returned as the source publishes it.

### Pricing

$0.006 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/channel3-catalog/products-search-by-image.json`](../../../catalog/models/channel3-catalog/products-search-by-image.json) · Store page: https://www.sandbase.ai/model/channel3-catalog/products-search-by-image
