# Amazon UK Product API: pricing, parameters and code examples

`amazon-co-uk/product` · data API · Amazon UK · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-co-uk%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get public Amazon.co.uk product details by ASIN or URL: title, brand, GBP price and list price, stock text, buy-box seller and shipper ('Vendido por' / 'Enviado por'), rating summary, images, feature bullets,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-uk%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-uk%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-co-uk/product", "asin": "B09B96TG33"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-co-uk/product', {'asin': 'B09B96TG33'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-co-uk/product", {
  "asin": "B09B96TG33"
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
	result, err := c.Run(ctx, "amazon-co-uk/product", sandbase.Params{
		"asin": "B09B96TG33",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-co-uk/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.co.uk product URL (/dp/{asin} or /gp/product/{asin}). Pattern: ^https://(?:www\.)?amazon\.co\.uk/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.co.uk ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

This API retrieves product information from Amazon.co.uk using either a 10-character ASIN or a product page URL. It returns listing titles, brand names, GBP pricing, stock availability, buy-box fulfillment information, review metrics, specifications, and variation trees.

### Use cases

- Monitor product availability and real-time buy-box prices in GBP for specific ASINs.
- Track buy-box ownership by checking the active seller name, merchant ID, and fulfillment status.
- Extract product specifications, feature bullet points, and image galleries for catalog enrichment.
- Map product relationships and discover alternate ASINs across variation dimensions like size and color.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-co-uk/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B09B96TG33"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.co.uk ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | HTTPS amazon.co.uk product URL (/dp/{asin} or /gp/product/{asin}). Pattern: ^https://(?:www\.)?amazon\.co\.uk/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B09B96TG33",
  "asin_redirected": false,
  "availability_text": "In stock",
  "brand": "Amazon",
  "byline": "Brand: Amazon",
  "country": "GB",
  "features": [
    "BIG VIBRANT SOUND: Experience improved audio – clearer vocals, richer bass – for an immersive Echo Dot experience."
  ],
  "fulfilled_by_amazon": true,
  "in_stock": true,
  "list_price": {
    "amount": 79.99,
    "currency": "GBP",
    "display": "£79.99"
  },
  "observed_at_ms": 1798477141947,
  "photos": [
    {
      "thumbnail_url": "https://m.media-amazon.com/images/I/31HD6Z6MjoL._AC_SR40,60_.jpg",
      "url": "https://m.media-amazon.com/images/I/71K1KFhR+xL._AC_SL1500_.jpg"
    }
  ],
  "price": {
    "amount": 29.99,
    "currency": "GBP",
    "display": "£29.99"
  },
  "requested_asin": "B09B96TG33",
  "review_summary": {
    "count_text": "(56,115)",
    "rating": 4.7,
    "rating_count": 56115,
    "rating_text": "4.7 out of 5 stars"
  },
  "savings_percent": 63,
  "seller": "Amazon",
  "seller_id": null,
  "ships_from": "Amazon",
  "sold_by_amazon": true,
  "specifications": [
    {
      "name": "Size",
      "value": "100 x 100 x 89 mm"
    }
  ],
  "title": "Amazon Echo Dot (5th Gen), Charcoal",
  "url": "https://www.amazon.co.uk/dp/B09B96TG33",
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
        "asin": "B09B96TG33",
        "attributes": {
          "color_name": "Charcoal",
          "configuration": "Device Only",
          "size_name": "Device Only"
        },
        "selected": true,
        "url": "https://www.amazon.co.uk/dp/B09B96TG33"
      }
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The 10-character standard identifier for the resolved Amazon product. |
| `price.amount` | The current buy-box offer price as a decimal number in GBP. |
| `list_price.amount` | The manufacturer suggested retail price or baseline reference price as a decimal number. |
| `in_stock` | Boolean flag indicating whether the item is currently available for purchase. |
| `seller` | The display name of the buy-box merchant selling the product. |
| `fulfilled_by_amazon` | Boolean flag showing whether the product order is dispatched directly by Amazon. |
| `review_summary.rating` | The average customer star rating represented as a floating-point number out of 5. |
| `photos[].url` | Direct URL to a full-resolution product gallery image. |
| `variations.variants[].asin` | The 10-character ASIN corresponding to an individual product variation item. |

### Notes

- Requests require either a valid 10-character alphanumeric ASIN string or a standard amazon.co.uk product URL containing an ASIN.
- If the requested ASIN has been redirected to another identifier, `asin_redirected` is set to true and `requested_asin` will reflect the original input.
- To search for listings by keywords or category rather than a specific ASIN, use [amazon-co-uk/search](search.md).
- Data comes from Amazon UK and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-co-uk/product.json`](../../../catalog/models/amazon-co-uk/product.json) · Store page: https://www.sandbase.ai/model/amazon-co-uk/product
