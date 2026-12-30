# Amazon Italy Product API: pricing, parameters and code examples

`amazon-it/product` · data API · Amazon Italy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-italy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-it%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get public Amazon.it product details by ASIN or URL: title, brand, EUR price and list price, stock text, buy-box seller and shipper ('Venditore' / 'Spedizione'), Prime badge, rating summary, images, feature bullets,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-it%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-it%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-it/product", "asin": "B07MW7V3Y7"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-it/product', {'asin': 'B07MW7V3Y7'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-it/product", {
  "asin": "B07MW7V3Y7"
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
	result, err := c.Run(ctx, "amazon-it/product", sandbase.Params{
		"asin": "B07MW7V3Y7",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-it/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.it /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.it/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.it ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |
| `deliver_to_italy` | boolean |  | Move the guest session's delivery location to Italy before reading the page (one extra request pair), so Italian offers, prices, delivery promises and Prime eligibility are shown. False keeps Amazon's default location…  |

## Details

This API retrieves public product details from Amazon.it using an ASIN or product URL. It returns structured catalog data including localized titles, EUR buy-box prices, stock status, seller and fulfillment details, specifications, images, and variation matrices. Requests default to setting an Italian delivery location to display domestic prices and delivery promises.

### Use cases

- Monitoring Italian marketplace pricing and buy-box ownership changes over time.
- Extracting technical specifications, feature bullets, and gallery photos to populate product catalogs.
- Checking domestic inventory levels and Prime fulfillment eligibility for specific ASINs.
- Mapping related product options and child ASINs across variation dimensions like color and size.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-it/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B07MW7V3Y7"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.it ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `deliver_to_italy` | boolean | No | Move the guest session's delivery location to Italy before reading the page (one extra request pair), so Italian offers, prices, delivery promises and Prime eligibility are shown. False keeps Amazon's default location for the leased exit (outside Italy: export catalogue, 'Amazon US' offers). |
| `url` | string | No | HTTPS amazon.it /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.it/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B07MW7V3Y7",
  "asin_redirected": false,
  "availability_text": "Disponibilità immediata",
  "brand": "GeeekPi",
  "byline": "Visita lo Store di GeeekPi",
  "country": "IT",
  "deliver_to_italy": true,
  "delivery_location": "Il tuo indirizzo di consegna: 26100",
  "features": [
    "Progettato per Raspberry Pi Zero e Raspberry Pi Zero con fotocamera"
  ],
  "fulfilled_by_amazon": true,
  "in_stock": true,
  "list_price": {
    "amount": null,
    "currency": null,
    "display": null
  },
  "observed_at_ms": 1798477163663,
  "photos": [
    {
      "thumbnail_url": "https://m.media-amazon.com/images/I/51gOaPw+OxL._SX38_SY50_CR,0,0,38,50_.jpg",
      "url": "https://m.media-amazon.com/images/I/61Epmnl5IzL._SL1000_.jpg"
    }
  ],
  "price": {
    "amount": 10.99,
    "currency": "EUR",
    "display": "10,99 €"
  },
  "requested_asin": "B07MW7V3Y7",
  "review_summary": {
    "count_text": "(111)",
    "rating": 4,
    "rating_count": 111,
    "rating_text": "4,0 su 5 stelle"
  },
  "savings_percent": null,
  "seller": "GeeekPi-IT",
  "seller_id": "A187Y4UVM6ZA0X",
  "ships_from": "Amazon",
  "sold_by_amazon": false,
  "specifications": [
    {
      "name": "Marchio",
      "value": "GeeekPi"
    }
  ],
  "title": "GeeekPi Cavi per Fotocamera Raspberry Pi Zero e Zero W, 16cm e 30cm, FFC Cable, 15Pin a 22Pin, Oro-2, 0.3 Metri",
  "url": "https://www.amazon.it/dp/B07MW7V3Y7",
  "variations": {
    "dimensions": [
      {
        "key": "color_name",
        "label": "Colore",
        "values": [
          "Nero"
        ]
      }
    ],
    "variants": [
      {
        "asin": "B07MW7V3Y7",
        "attributes": {
          "color_name": "Oro-2."
        },
        "selected": true,
        "url": "https://www.amazon.it/dp/B07MW7V3Y7"
      }
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price.amount` | Current buy-box price as a numeric value in EUR. |
| `in_stock` | Boolean indicating whether the item is currently available for purchase. |
| `availability_text` | Raw stock availability string displayed on the page, such as immediate availability. |
| `seller` | Name of the merchant currently holding the buy box. |
| `fulfilled_by_amazon` | Boolean indicating whether the order is dispatched directly by Amazon. |
| `review_summary.rating` | Average customer rating score out of 5. |
| `specifications[].name` | Label for a row in the product technical details table. |
| `variations.variants[].asin` | The 10-character ASIN corresponding to a specific product variation. |

### Notes

- Provide either a 10-character alphanumeric 'asin' (or ISBN-10) or a full Amazon.it 'url' containing '/dp/' or '/gp/product/'.
- Setting 'deliver_to_italy' to false skips setting an Italian delivery postal code, which may surface international export offers instead of domestic Italian listings.
- To find product ASINs from text queries before requesting product details, use [amazon-it/search](search.md), or view additional seller listings with [amazon-it/offer](offer.md).
- Data comes from Amazon Italy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-it/product.json`](../../../catalog/models/amazon-it/product.json) · Store page: https://www.sandbase.ai/model/amazon-it/product
