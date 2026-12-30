# Amazon Australia Product API: pricing, parameters and code examples

`amazon-com-au/product` · data API · Amazon Australia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-australia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-au%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up one Amazon.com.au listing by ASIN or product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-au%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-au%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-au/product", "asin": "B09B8TGJST"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-au/product', {'asin': 'B09B8TGJST'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-au/product", {
  "asin": "B09B8TGJST"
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
	result, err := c.Run(ctx, "amazon-com-au/product", sandbase.Params{
		"asin": "B09B8TGJST",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-au/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.com.au /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.com\.au/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.com.au ASIN (10 letters or digits; ISBN-10 for books). Pattern: ^[A-Za-z0-9]{10}$.  |
| `deliver_to_australia` | boolean |  | Set the anonymous session's delivery location to Sydney NSW 2000 before reading the page, so prices, offers, stock and delivery texts are those for an Australian address. false reads the page as the proxy's (US)…  |

## Details

The Amazon Australia Product API returns detailed listing information from Amazon.com.au, including product title, brand, AUD pricing, stock status, seller and fulfillment details, specifications, images, and variation options. Requests require either a 10-character ASIN or a valid amazon.com.au product URL. It also supports setting the delivery context to Australia to ensure accurate local pricing and availability.

### Use cases

- Monitor current AUD buy-box prices and stock availability for specific ASINs.
- Verify whether a listing is sold by Amazon or fulfilled via third-party merchants.
- Extract product specifications, bullet points, and image URLs for catalog enrichment.
- Discover variation options and sibling ASINs across dimensions like color and size.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-au/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B09B8TGJST"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.com.au ASIN (10 letters or digits; ISBN-10 for books). Pattern: ^[A-Za-z0-9]{10}$. |
| `deliver_to_australia` | boolean | No | Set the anonymous session's delivery location to Sydney NSW 2000 before reading the page, so prices, offers, stock and delivery texts are those for an Australian address. false reads the page as the proxy's (US) location renders it. |
| `url` | string | No | HTTPS amazon.com.au /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.com\.au/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B09B8TGJST",
  "asin_redirected": false,
  "availability_text": "In stock",
  "brand": "Amazon",
  "byline": "Brand: Amazon",
  "country": "AU",
  "delivery_location": "Sydney 2000",
  "features": [
    "BIG VIBRANT SOUND – Experience improved audio – clearer vocals, richer bass – for an immersive Echo Dot experience."
  ],
  "fulfilled_by_amazon": true,
  "in_stock": true,
  "list_price": {
    "amount": null,
    "currency": null,
    "display": null
  },
  "observed_at_ms": 1798477190253,
  "photos": [
    {
      "thumbnail_url": "https://m.media-amazon.com/images/I/31XUOdbdkvL._AC_SR40,60_.jpg",
      "url": "https://m.media-amazon.com/images/I/61W2v8fJrML._AC_SL1500_.jpg"
    }
  ],
  "price": {
    "amount": 129,
    "currency": "AUD",
    "display": "$129.00"
  },
  "rating": 4.6,
  "rating_count": 1560,
  "requested_asin": "B09B8TGJST",
  "savings_percent": null,
  "seller": "Amazon AU",
  "seller_id": null,
  "ships_from": "Amazon AU",
  "sold_by_amazon": true,
  "specifications": [
    {
      "name": "Size",
      "value": "100 x 100 x 89 mm"
    }
  ],
  "title": "Echo Dot (5th Gen) | Bluetooth smart speaker with big vibrant sound and Wi-Fi | Deep Sea Blue, with Alexa+ Early Access",
  "url": "https://www.amazon.com.au/dp/B09B8TGJST",
  "variations": {
    "dimensions": [
      {
        "key": "color_name",
        "label": "Colour Name",
        "values": [
          "Charcoal"
        ]
      }
    ],
    "variants": [
      {
        "asin": "B09B8TGJST",
        "attributes": {
          "color_name": "Deep Sea Blue",
          "configuration": "Echo Dot",
          "size_name": "Device Only"
        },
        "selected": true,
        "url": "https://www.amazon.com.au/dp/B09B8TGJST"
      }
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The 10-character Amazon Standard Identification Number of the resolved product. |
| `price.amount` | Current buy-box purchase price as a numeric value in Australian Dollars (AUD). |
| `price.display` | Formatted price string including the currency symbol. |
| `in_stock` | Boolean indicating whether the product is currently available for purchase. |
| `sold_by_amazon` | Boolean indicating whether the buy-box seller is an official Amazon entity. |
| `rating` | Average customer review score on a 5.0-point scale. |
| `photos[].url` | Direct HTTPS URL to a full-size product image. |
| `specifications[].name` | Label for a technical specification or product attribute. |
| `variations.variants[].asin` | The ASIN corresponding to a specific variation combination. |

### Notes

- Supply either `asin` (a 10-character alphanumeric code or ISBN-10) or a full amazon.com.au product `url`.
- Set `deliver_to_australia` to true to ensure prices, stock availability, and delivery options reflect a Sydney NSW 2000 postal address rather than a default overseas location.
- To discover candidate ASINs to look up, use [amazon-com-au/search](search.md), or fetch customer feedback using [amazon-com-au/reviews](reviews.md).
- Data comes from Amazon Australia and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-au/product.json`](../../../catalog/models/amazon-com-au/product.json) · Store page: https://www.sandbase.ai/model/amazon-com-au/product
