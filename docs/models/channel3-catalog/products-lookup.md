# Channel3 Products Lookup API: pricing, parameters and code examples

`channel3-catalog/products-lookup` · data API · Channel3 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/channel3.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=channel3-catalog%2Fproducts-lookup#inspect)

**Price:** variable (reference: $0.006) · **Modes:** sync

Use to turn a product page URL into structured product data: price, availability, brand, images and offers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.006)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fproducts-lookup#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fproducts-lookup#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "channel3-catalog/products-lookup", "url": "https://www.nike.com/t/air-force-1-07-mens-shoes-jBrhbr/CW2288-111"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('channel3-catalog/products-lookup', {'url': 'https://www.nike.com/t/air-force-1-07-mens-shoes-jBrhbr/CW2288-111'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("channel3-catalog/products-lookup", {
  "url": "https://www.nike.com/t/air-force-1-07-mens-shoes-jBrhbr/CW2288-111"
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
	result, err := c.Run(ctx, "channel3-catalog/products-lookup", sandbase.Params{
		"url": "https://www.nike.com/t/air-force-1-07-mens-shoes-jBrhbr/CW2288-111",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/channel3-catalog/products-lookup` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | The product page URL at any online store, such as https://www.nike.com/t/...  |
| `max_staleness_hours` | number |  | Oldest cached copy Channel3 may answer from, in hours. Default 3.  |

## Details

The Channel3 Products Lookup API accepts an online store product URL and returns structured product details, including title, brand, category hierarchy, images, attributes, and current purchasing offers. It also accepts an optional cache staleness threshold to control how recently the product data must have been fetched.

### Use cases

- Extract structured titles, specifications, and images directly from retailer product pages.
- Verify current item pricing, currency, and availability for an external product link.
- Retrieve product variant configurations like available sizes, colors, and their related product IDs.
- Map an arbitrary merchant product URL to structured taxonomy categories and standard attribute tags.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/channel3-catalog/products-lookup" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.nike.com/t/air-force-1-07-mens-shoes-jBrhbr/CW2288-111"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | The product page URL at any online store, such as https://www.nike.com/t/... |
| `max_staleness_hours` | number | No | Oldest cached copy Channel3 may answer from, in hours. Default 3. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "product": {
    "age": null,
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
        "hex": "#ccced1",
        "percentage": 1
      }
    ],
    "description": "Please Review All Photos Carefully Please Review All Photos Carefully And Use The Zoom Feature To Examine The Overall Condition, Including Any Visible Wear, ...",
    "gender": "male",
    "id": "ycrRQO5",
    "images": [
      {
        "alt_text": "White Nike Air Force 1 '07 shoe view from a slight angle.",
        "cleaned_url": "https://cdn.trychannel3.com/cleaned/v1/be5942e5-34e4-40e7-8482-287e38d76056?mid=OBJf",
        "is_main_image": true,
        "shot_type": "hero",
        "url": "https://cdn.trychannel3.com/be5942e5-34e4-40e7-8482-287e38d76056?mid=OBJf"
      }
    ],
    "key_features": [
      "Leather upper"
    ],
    "materials": [
      "Leather"
    ],
    "offers": [
      {
        "availability": "InStock",
        "condition": null,
        "dimensions": null,
        "domain": "nike.com",
        "price": {
          "compare_at_price": null,
          "currency": "USD",
          "price": 115
        },
        "return_policy": null,
        "shipping_policy": null,
        "url": "https://buy.trychannel3.com/f88ef293-cca1-54f7-9e85-ae5297673411"
      }
    ],
    "ratings": {
      "count": 6598,
      "source_count": 3,
      "value": 4.72
    },
    "sticker_url": "https://cdn.trychannel3.com/stickers/b56d9a31fe5d25781cbdf317467fdd501faf900f191303fc8a8e66d97cbf379b-v2",
    "structured_attributes": {
      "activity": [
        "Universal"
      ],
      "ankle-collar-style": [
        "Low cut"
      ],
      "care-instructions": [
        "Hand wash"
      ],
      "closure-type": [
        "Lace-up"
      ],
      "footwear-cut": [
        "Low cut"
      ],
      "footwear-material": [
        "Leather"
      ],
      "heel-height-type": [
        "Flat"
      ],
      "lining-material": [
        "Textile"
      ],
      "occasion-style": [
        "Casual"
      ],
      "outsole-marking-type": [
        "Non-marking"
      ],
      "outsole-material": [
        "Rubber"
      ],
      "outsole-stud-type": [
        "Flat outsole"
      ],
      "pattern": [
        "Solid"
      ],
      "shoe-collar-height": [
        "Low-top"
      ],
      "shoe-features": [
        "Breathable design"
      ],
      "shoe-fit": [
        "Regular"
      ],
      "sneaker-style": [
        "Low-top"
      ],
      "toe-style": [
        "Round"
      ],
      "upper-material": [
        "Leather"
      ]
    },
    "title": "Nike Air Force 1 Men's Shoes",
    "variants": {
      "options": [
        {
          "name": "Color",
          "values": [
            {
              "available": null,
              "exists": true,
              "label": "Asparagus/Aluminum/Phantom/Wheat Grass",
              "product_id": "zATFe1a",
              "thumbnail_url": "https://cdn.trychannel3.com/stickers/b267c6827a57c39195b8a167cc543b4992b6ac0eeacd87edff9bda72ebd8d72f-v2"
            }
          ]
        }
      ],
      "selected": [
        {
          "label": "White/White",
          "name": "Color"
        }
      ]
    }
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product.id` | The unique Channel3 identifier assigned to the product. |
| `product.title` | The full display name or title of the product. |
| `product.category.path[].title` | The name of each category step in the product's hierarchical category path. |
| `product.images[].url` | The direct URL to a product image hosted on Channel3's CDN. |
| `product.images[].is_main_image` | A boolean indicating whether the image is the primary hero display image. |
| `product.offers[].price.price` | The numerical purchase price currently offered by the merchant. |
| `product.offers[].price.currency` | The three-letter ISO currency code for the offer price, such as USD. |
| `product.offers[].availability` | The stock status of the offer, such as InStock. |
| `product.ratings.value` | The average aggregate customer review rating score. |
| `product.variants.options[].values[].product_id` | The distinct product ID corresponding to a specific variant option value, if available. |

### Notes

- The `url` parameter must be a fully qualified product page URL from an online retailer.
- Use `max_staleness_hours` to specify the maximum acceptable age in hours of cached data, which defaults to 3.
- Offer prices and availability may be retained for up to 24 hours, while core product metadata can be kept for up to 30 days.
- If you need to discover product IDs across merchants rather than looking up by URL, use [channel3-catalog/products-search](products-search.md).
- Data comes from Channel3 and is returned as the source publishes it.

### Pricing

$0.006 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/channel3-catalog/products-lookup.json`](../../../catalog/models/channel3-catalog/products-lookup.json) · Store page: https://www.sandbase.ai/model/channel3-catalog/products-lookup
