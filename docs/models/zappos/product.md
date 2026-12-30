# Zappos Product API: pricing, parameters and code examples

`zappos/product` · data API · Zappos · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zappos.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zappos%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check sizes, widths or colors in stock, prices per color, or the return policy for a Zappos product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zappos%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zappos%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zappos/product", "product_id": "10073436"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zappos/product', {'product_id': '10073436'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zappos/product", {
  "product_id": "10073436"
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
	result, err := c.Run(ctx, "zappos/product", sandbase.Params{
		"product_id": "10073436",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zappos/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A zappos.com product URL containing /product/<id>, e.g. https://www.zappos.com/p/womens-brooks-ghost-18/product/10041250/color/1141850.  |
| `product_id` | string |  | Zappos product id, e.g. 10041250. Give either this or url. Pattern: ^[0-9]{1,12}$.  |

## Details

The Zappos Product API retrieves product details, current pricing, color options, size and width availability, and return policies for an item on Zappos. It requires either a numeric Zappos product ID or a valid product page URL. The returned data includes SKU-level stock status across each size, width, and color variation.

### Use cases

- Verify the real-time stock availability for a specific shoe size and width.
- Track color-specific markdowns, sale flags, and percentage discounts.
- Extract product descriptions, feature bullet points, and high-resolution image links for catalog synchronization.
- Display return policy details and shipping terms alongside product specifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zappos/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "10073436"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | No | Zappos product id, e.g. 10041250. Give either this or url. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A zappos.com product URL containing /product/<id>, e.g. https://www.zappos.com/p/womens-brooks-ghost-18/product/10041250/color/1141850. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "Brooks",
  "bullets": [
    "Round-toe shape."
  ],
  "category": "sneakers & athletic shoes",
  "colors": [
    {
      "color": "Black/Silver Cloud/Cornflower",
      "color_id": "1148200",
      "final_sale": false,
      "image": "https://m.media-amazon.com/images/I/81E8j7fRy-L._AC_SR768,1024_.jpg",
      "in_stock": true,
      "on_sale": false,
      "original_price": 149.95,
      "percent_off": 0,
      "price": 149.95,
      "sizes": [
        {
          "in_stock": true,
          "size": "5",
          "size_label": "5",
          "width": "B - Medium"
        }
      ],
      "style_id": "6746772",
      "url": "https://www.zappos.com/p/womens-brooks-ghost-trail-2-black-silver-cloud-cornflower/product/10073436/color/1148200",
      "width_dimension": "Width",
      "widths": [
        "B - Medium"
      ]
    }
  ],
  "currency": "USD",
  "default_color_id": "1148200",
  "description": "Designed for lightweight performance, breathable feel, and long-lasting comfort, the Brooks® Ghost Trail 2 Sneaker is the perfect addition to your footwear c...",
  "gender": "women",
  "name": "Ghost Trail 2",
  "observed_at_ms": 1798477329241,
  "on_sale": false,
  "original_price": 149.95,
  "percent_off": 0,
  "price": 149.95,
  "product_id": "10073436",
  "product_type": "shoes",
  "rating": null,
  "review_count": 0,
  "shipping_returns": {
    "heading": "Free Shipping and Free Returns",
    "policy_url": "https://www.zappos.com/c/shipping-and-returns",
    "text": "If you are unsatisfied with your purchase from Zappos you may return it in its original condition for a full refund to your original form of payment within 6..."
  },
  "source_url": "https://www.zappos.com/p/womens-brooks-ghost-trail-2/product/10073436",
  "url": "https://www.zappos.com/p/womens-brooks-ghost-trail-2/product/10073436"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique numerical identifier assigned to the product by Zappos. |
| `price` | The current base selling price of the item as a float in the listed currency. |
| `colors[].color_id` | The unique numeric identifier for a specific color variation. |
| `colors[].price` | The specific selling price for this color variant as a float. |
| `colors[].sizes[].size` | The shoe or apparel size measurement string for the variant item. |
| `colors[].sizes[].width` | The designated width classification string, such as 'B - Medium'. |
| `colors[].sizes[].in_stock` | Boolean indicating whether this specific size and width combination is currently available to purchase. |
| `shipping_returns.text` | The plain text explanation of the shipping and return policy associated with the product. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the product data was retrieved. |

### Notes

- Requests require either a numeric `product_id` (1 to 12 digits) or a canonical Zappos `url` containing `/product/<id>`.
- Product IDs can be discovered by querying [zappos/search](search.md).
- Customer review ratings evaluate to `null` and `review_count` to `0` when a product has not yet received customer reviews.
- Data comes from Zappos and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zappos/product.json`](../../../catalog/models/zappos/product.json) · Store page: https://www.sandbase.ai/model/zappos/product
