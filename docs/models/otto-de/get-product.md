# OTTO Product Details API: pricing, parameters and code examples

`otto-de/get-product` · data API · OTTO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/otto.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=otto-de%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Price, availability, seller or rating of an OTTO product from a pasted otto.de product url or from a search_products item.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=otto-de%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=otto-de%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "otto-de/get-product", "product_id": "1201760458"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('otto-de/get-product', {'product_id': '1201760458'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("otto-de/get-product", {
  "product_id": "1201760458"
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
	result, err := c.Run(ctx, "otto-de/get-product", sandbase.Params{
		"product_id": "1201760458",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/otto-de/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An otto.de product page (/p/...-<id>/, with or without ?variationId=), offers page (/dcs/offers-page-frame/) or review page (/kundenbewertungen/<id>/).  |
| `product_id` | string |  | OTTO product id, e.g. 1201760458 or CS00EO0AU (the last segment of a /p/ url). Pattern: ^[A-Za-z0-9]+$.  |
| `variation_id` | string |  | Variation (color, size) id; defaults to the variation OTTO links from the product's review page. Pattern: ^[A-Za-z0-9]+$.  |

## Details

This API retrieves detailed product data for a single item variation on OTTO.de, including current pricing, stock status, delivery estimates, seller information, and customer ratings. It accepts an OTTO product ID, an OTTO.de URL, or a specific variation ID.

### Use cases

- Track buy-box pricing and voucher discounts across OTTO.de listings.
- Monitor stock availability and delivery lead times for specific product variations.
- Compare marketplace seller offers and shipping rates against direct OTTO offers.
- Aggregate customer review statistics, star histograms, and positive or negative feedback summaries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/otto-de/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "1201760458"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | No | OTTO product id, e.g. 1201760458 or CS00EO0AU (the last segment of a /p/ url). Pattern: ^[A-Za-z0-9]+$. |
| `url` | string | No | An otto.de product page (/p/...-<id>/, with or without ?variationId=), offers page (/dcs/offers-page-frame/) or review page (/kundenbewertungen/<id>/). |
| `variation_id` | string | No | Variation (color, size) id; defaults to the variation OTTO links from the product's review page. Pattern: ^[A-Za-z0-9]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "DE",
  "currency": "EUR",
  "delivery_days_max": 21,
  "delivery_days_min": 21,
  "delivery_message": "lieferbar in 3 Wochen",
  "image_url": "https://i.otto.de/i/otto/1d04603c-ca4b-574c-a280-2db32590966d",
  "in_stock": true,
  "name": "Kaffeevollautomat EP5447/90 5400 Series, 12 Kaffeespezialitäten, LatteGo Milchsystem und 4 Benutzerprofilen",
  "observed_at_ms": 1798477269871,
  "offer_count": 1,
  "offers": [
    {
      "delivery_message": "lieferbar in 3 Wochen",
      "in_stock": true,
      "old_price": null,
      "price": 499,
      "seller": {
        "id": "1000000",
        "name": "OTTO"
      },
      "shipping_cost": 4.95,
      "shipping_text": "inkl. MwSt. + 4,95 € Versandkosten",
      "suggested_retail_price": 799.99,
      "voucher_price": 489
    }
  ],
  "old_price": null,
  "price": 499,
  "product_id": "1201760458",
  "product_name": "Kaffeevollautomat EP5447/90 5400 Series, 12 Kaffeespezialitäten, LatteGo Milchsystem und 4 Benutzerprofilen",
  "rating": {
    "average": 4.7,
    "count": 2649,
    "histogram": {
      "1": 79,
      "2": 47,
      "3": 61,
      "4": 207,
      "5": 2255
    },
    "recommend_percent": 93,
    "summary_liked": [
      "Kaffee schmeckt sehr lecker und intensiv mit cremigem Milchschaum"
    ],
    "summary_notes": [
      "Gerät ist während des Betriebs relativ laut, besonders beim Mahlwerk und Brühvorgang"
    ]
  },
  "seller": {
    "id": "1000000",
    "name": "OTTO"
  },
  "shipping_cost": 4.95,
  "suggested_retail_price": 799.99,
  "url": "https://www.otto.de/p/kaffeevollautomat-ep5447-90-5400-series-12-kaffeespezialitaeten-lattego-milchsystem-und-4-benutzerprofilen-1201760458/?variationId=1201...",
  "variant": "Schwarz",
  "variation_id": "1201771067",
  "voucher_price": 489
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique identifier of the product on OTTO.de. |
| `variation_id` | The specific variation identifier for the retrieved color or size variant. |
| `price` | The current selling price of the selected product variation in EUR. |
| `in_stock` | Boolean flag indicating whether the item is currently available to purchase. |
| `delivery_message` | Human-readable shipping and delivery timeframe string as displayed on OTTO.de. |
| `seller.name` | The merchant name fulfilling the primary offer, such as OTTO or a marketplace partner. |
| `offers[]` | List of all competing seller offers available for the variation, including price, shipping, and seller details. |
| `rating.average` | Average customer review score on a 1.0 to 5.0 scale. |
| `rating.recommend_percent` | Percentage of reviewers who recommend the product, from 0 to 100. |

### Notes

- You can identify products by providing either a raw `url` or a `product_id`; if omitted, `variation_id` defaults to the variant linked on the review page.
- To find valid product IDs or URLs from keyword searches, use [otto-de/search-products](search-products.md).
- Fields like `old_price` will return `null` if the item is not actively discounted.
- Data comes from OTTO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/otto-de/get-product.json`](../../../catalog/models/otto-de/get-product.json) · Store page: https://www.sandbase.ai/model/otto-de/get-product
