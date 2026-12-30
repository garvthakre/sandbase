# Channel3 Products Search API: pricing, parameters and code examples

`channel3-catalog/products-search` · data API · Channel3 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/channel3.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=channel3-catalog%2Fproducts-search#inspect)

**Price:** variable (reference: $0.006) · **Modes:** sync

Use to find products to buy across retailers from a description, or products that look like an image (pass image_url).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.006)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fproducts-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fproducts-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "channel3-catalog/products-search", "query": "running shoes", "brand_ids": "MpZS"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('channel3-catalog/products-search', {'query': 'running shoes', 'brand_ids': 'MpZS'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("channel3-catalog/products-search", {
  "query": "running shoes",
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
	result, err := c.Run(ctx, "channel3-catalog/products-search", sandbase.Params{
		"query": "running shoes",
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

Same call via the path form: `POST /v1/api/channel3-catalog/products-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `age` | string |  | Comma-separated age groups: newborn, infant, toddler, kids, adult.  |
| `mode` | string |  | Search strategy: default combines keyword and semantic search; keyword is lexical only and fastest; agentic plans several sub-searches for a complex query and is slowest.  |
| `limit` | number |  | Products to return, 1 to 30.  |
| `query` | string |  | What to search for, in plain words, such as "waterproof hiking boots". Give this, image_url, base64_image or page_token.  |
| `gender` | string |  | Product gender.  |
| `country` | string |  | ISO 3166-1 alpha-2 country, such as US or GB, for prices and offers.  |
| `on_sale` | boolean |  | True to return only products with an offer priced below its compare-at price.  |
| `currency` | string |  | ISO 4217 currency, such as USD. Inferred from country when unset.  |
| `language` | string |  | ISO 639-1 language, such as en. Inferred from country when unset.  |
| `brand_ids` | string |  | Comma-separated Channel3 brand ids to include (from brands/search).  |
| `image_url` | string |  | The URL of an image to search by: finds products that look like it. Can be combined with query.  |
| `max_price` | number |  | Highest price to include, in the request's currency.  |
| `min_price` | number |  | Lowest price to include, in the request's currency.  |
| `conditions` | string |  | Comma-separated offer conditions: new, used. Channel3's default is new, which also matches offers of unknown condition.  |
| `page_token` | string |  | The next_page_token a previous answer returned, to fetch the next page.  |
| `website_ids` | string |  | Comma-separated retailers to include, as Channel3 website ids or domains such as "nike.com".  |
| `availability` | string |  | Comma-separated availability: InStock, OutOfStock. Channel3's default is InStock.  |
| `base64_image` | string |  | An image to search by, base64-encoded. Prefer image_url when the image is already online.  |
| `category_ids` | string |  | Comma-separated category slugs to include (from categories/search). An unknown slug is refused.  |
| `exclude_brand_ids` | string |  | Comma-separated Channel3 brand ids to leave out.  |
| `exclude_website_ids` | string |  | Comma-separated retailers to leave out, as website ids or domains.  |
| `exclude_category_ids` | string |  | Comma-separated category slugs to leave out, with their descendants.  |

## Details

This API returns matching retail products along with their brand details, categories, image assets, attributes, and merchant offers. It requires at least one primary search input—such as a text query, an image URL, or a base64-encoded image—or a pagination token from a previous request.

### Use cases

- Locate products available to buy across multiple retailers from a text description.
- Find visually similar apparel or goods by supplying an image URL.
- Compare current prices, stock availability, and shipping options for a specific brand.
- Filter multi-store product searches by price range, sale status, gender, or age category.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/channel3-catalog/products-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "running shoes", "brand_ids": "MpZS"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | What to search for, in plain words, such as "waterproof hiking boots". Give this, image_url, base64_image or page_token. |
| `image_url` | string | No | The URL of an image to search by: finds products that look like it. Can be combined with query. |
| `base64_image` | string | No | An image to search by, base64-encoded. Prefer image_url when the image is already online. |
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
| `mode` | string | No | Search strategy: default combines keyword and semantic search; keyword is lexical only and fastest; agentic plans several sub-searches for a complex query and is slowest. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page_token": "eyJjYWNoZV9rZXkiOiAic2VhcmNoOjc5NDMxN2MzNjZhNmYwNDIiLCAib2ZmZXJfcG9saWNpZXMiOiB0cnVlLCAib2Zmc2V0IjogMjB9",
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
        "slug": "athletic-shoes",
        "title": "Athletic Shoes"
      },
      "colors": [
        {
          "hex": "#272730",
          "percentage": 0.4986
        }
      ],
      "description": "These black Nike lace-up running shoes feature a modern, stylish silhouette with a textured engineered mesh upper for breathability and lightweight support. ...",
      "gender": "female",
      "id": "34xYwT3",
      "images": [
        {
          "alt_text": "Black lace-up running shoes in a hero shot.",
          "cleaned_url": "https://cdn.trychannel3.com/cleaned/v1/b66f5e3e-17c5-4252-bd33-1b34130cd937?aid=01MAYSK7Q8S1K4S4QSV1MTKF82&mid=wX6z",
          "is_main_image": true,
          "shot_type": "hero",
          "url": "https://cdn.trychannel3.com/db06e4f5-2a59-40e9-af4d-99edbd561059?aid=01MAYSK7Q8S1K4S4QSV1MTKF82&mid=wX6z"
        }
      ],
      "key_features": [
        "Engineered mesh upper for breathability and lightweight support"
      ],
      "materials": [
        "synthetic material"
      ],
      "offers": [
        {
          "availability": "InStock",
          "condition": "new",
          "dimensions": null,
          "domain": "the-fashion-square.com",
          "price": {
            "compare_at_price": null,
            "currency": "USD",
            "price": 310
          },
          "return_policy": {
            "accepted": true,
            "free": false,
            "options": [
              {
                "free": false,
                "refund_types": "...",
                "restocking_fee_amount": null,
                "restocking_fee_percent": null,
                "return_fee": "...",
                "return_methods": "...",
                "window_days": 14
              }
            ],
            "refund_types": [
              "full_refund"
            ],
            "restocking_fee": false,
            "return_fee": {
              "amount": 30,
              "currency": "USD"
            },
            "return_methods": [
              "mail"
            ],
            "window_days": 14,
            "window_unlimited": false
          },
          "shipping_policy": {
            "delivery_days_max": 7,
            "fastest_delivery_days": 7,
            "free_shipping_minimum": null,
            "options": [
              {
                "cost": "...",
                "delivery_days_max": 7,
                "delivery_days_min": 3,
                "free_minimum": null,
                "name": "Express shipping"
              }
            ],
            "shipping_cost": {
              "amount": 15,
              "currency": "USD"
            }
          },
          "url": "https://buy.trychannel3.com/617d94e0-bc5e-5b16-a6e5-11ac465f81de"
        }
      ],
      "ratings": null,
      "sticker_url": "https://cdn.trychannel3.com/stickers/ed7b6f19dff1503cdc7359ed501cc8f1826b433b8cfa3215700bb4d347bab979-v2",
      "structured_attributes": {
        "activity": [
          "Running"
        ],
        "closure-type": [
          "Lace-up"
        ],
        "footwear-material": [
          "Synthetic"
        ],
        "heel-height-type": [
          "Flat"
        ],
        "occasion-style": [
          "Casual"
        ],
        "outsole-material": [
          "Rubber"
        ],
        "pattern": [
          "Texture"
        ],
        "shoe-features": [
          "Breathable design"
        ],
        "sneaker-style": [
          "Athletic"
        ],
        "upper-material": [
          "Synthetic"
        ]
      },
      "title": "Nike Lace-up Running Shoes",
      "variants": {
        "options": [
          {
            "name": "Size",
            "values": [
              {
                "available": null,
                "exists": true,
                "label": "5",
                "product_id": null,
                "thumbnail_url": null
              }
            ]
          }
        ],
        "selected": []
      }
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_page_token` | An opaque token string used in the page_token parameter of subsequent requests to retrieve the next set of results. |
| `products[].id` | Unique product identifier. |
| `products[].title` | Display title of the product. |
| `products[].category.path[].slug` | Identifier slug for each level in the product's hierarchical category path. |
| `products[].images[].url` | Direct URL pointing to the product image. |
| `products[].key_features[]` | Bullet point detailing a core specification or feature of the product. |
| `products[].offers[].price.price` | Listing price of the offer in the currency specified by price.currency. |
| `products[].offers[].availability` | Stock status for the offer, such as InStock or OutOfStock. |
| `products[].offers[].url` | Channel3 buy link that leads to the retailer's checkout page for the offer. |

### Notes

- Requests require at least one of query, image_url, base64_image, or page_token.
- Pagination is managed via next_page_token, with result counts controlled between 1 and 30 items via limit.
- Valid identifiers for brand_ids and category_ids must be looked up in advance using endpoints such as [channel3-catalog/brands-search](brands-search.md) and [channel3-catalog/categories-search](categories-search.md).
- Offer prices and stock states may be stored for up to 24 hours, while other product details may be retained for up to 30 days.
- Data comes from Channel3 and is returned as the source publishes it.

### Pricing

$0.006 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/channel3-catalog/products-search.json`](../../../catalog/models/channel3-catalog/products-search.json) · Store page: https://www.sandbase.ai/model/channel3-catalog/products-search
