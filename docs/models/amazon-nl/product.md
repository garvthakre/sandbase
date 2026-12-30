# Amazon Netherlands Product API: pricing, parameters and code examples

`amazon-nl/product` · data API · Amazon Netherlands · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-netherlands.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-nl%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get public Amazon.nl product details by ASIN or URL: title, brand, EUR price and list price, stock text, buy-box seller and shipper ('Verkocht door' / 'Verzonden door'), rating summary, images, feature bullets,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-nl%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-nl%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-nl/product", "asin": "B09B8X9RGM"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-nl/product', {'asin': 'B09B8X9RGM'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-nl/product", {
  "asin": "B09B8X9RGM"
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
	result, err := c.Run(ctx, "amazon-nl/product", sandbase.Params{
		"asin": "B09B8X9RGM",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-nl/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.nl /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.nl/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.nl ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

This API retrieves detailed product data from Amazon.nl using either an ASIN or a product page URL. It returns listing information including title, brand, EUR pricing, stock status, Buy Box seller details, technical specifications, images, and variation trees.

### Use cases

- Monitor product pricing, discounts, and inventory availability on Amazon Netherlands.
- Identify current Buy Box winners by checking the seller and shipping fulfillment partners.
- Map product catalog variations such as color, size, and model configurations to their respective ASINs.
- Extract product media, bullet features, and specifications for catalog enrichment or market research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-nl/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B09B8X9RGM"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.nl ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | HTTPS amazon.nl /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.nl/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B09B8X9RGM",
  "asin_redirected": false,
  "availability_text": "Op voorraad",
  "brand": "Amazon",
  "byline": "Merk: Amazon",
  "country": "NL",
  "features": [
    "MAAK KENNIS MET ALEXA: Echo Dot is een smartspeaker met spraakbesturing die verbonden kan worden met Alexa om muziek af te spelen, timers en wekkers in te st..."
  ],
  "fulfilled_by_amazon": true,
  "in_stock": true,
  "list_price": {
    "amount": null,
    "currency": null,
    "display": null
  },
  "observed_at_ms": 1798477247812,
  "photos": [
    {
      "thumbnail_url": "https://m.media-amazon.com/images/I/31CwNraoKYL._AC_SR40,60_.jpg",
      "url": "https://m.media-amazon.com/images/I/714DG-pdqZL._AC_SL1500_.jpg"
    }
  ],
  "price": {
    "amount": 89.99,
    "currency": "EUR",
    "display": "€ 89,99"
  },
  "requested_asin": "B09B8X9RGM",
  "review_summary": {
    "count_text": "(198.440)",
    "rating": 4.5,
    "rating_count": 198440,
    "rating_text": "4,5 van 5 sterren"
  },
  "savings_percent": null,
  "seller": "Amazon",
  "seller_id": null,
  "ships_from": "Amazon",
  "sold_by_amazon": true,
  "specifications": [
    {
      "name": "Afmetingen",
      "value": "100 x 100 x 89 mm"
    }
  ],
  "title": "Amazon Echo Dot (model 2022) – Imposant geluid – Smartspeaker met wifi, bluetooth en Alexa – spreekt Nederlands – Antraciet, met Alexa+ Early Access",
  "url": "https://www.amazon.nl/dp/B09B8X9RGM",
  "variations": {
    "dimensions": [
      {
        "key": "color_name",
        "label": "Kleur",
        "values": [
          "Antraciet"
        ]
      }
    ],
    "variants": [
      {
        "asin": "B09B8X9RGM",
        "attributes": {
          "color_name": "Antraciet",
          "configuration": "Alleen het apparaat"
        },
        "selected": true,
        "url": "https://www.amazon.nl/dp/B09B8X9RGM"
      }
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The 10-character Amazon Standard Identification Number of the resolved product. |
| `in_stock` | Boolean flag indicating whether the item is currently available for purchase. |
| `price.amount` | Current listing price as a numeric value in EUR. |
| `seller` | Name of the merchant winning the Buy Box ('Verkocht door'). |
| `ships_from` | Fulfillment entity handling delivery ('Verzonden door'). |
| `review_summary.rating` | Average customer review score on a 5-point scale. |
| `photos[].url` | Direct HTTPS URL to full-size product listing images. |
| `specifications[].name` | Label or attribute name for technical specifications shown in the listing table. |
| `variations.variants[].asin` | ASIN corresponding to a specific product option combination such as color or configuration. |

### Notes

- You must provide either an 'asin' matching '^[A-Za-z0-9]{10}$' (or an ISBN-10) or a full Amazon.nl product 'url'.
- Fields such as 'list_price.amount' and 'savings_percent' return null when no list price strike-through is present on the page.
- To search across Amazon Netherlands catalog listings by keyword before requesting full details, use [amazon-nl/search](search.md).
- Data comes from Amazon Netherlands and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-nl/product.json`](../../../catalog/models/amazon-nl/product.json) · Store page: https://www.sandbase.ai/model/amazon-nl/product
