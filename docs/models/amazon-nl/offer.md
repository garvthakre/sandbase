# Amazon Netherlands Offer API: pricing, parameters and code examples

`amazon-nl/offer` · data API · Amazon Netherlands · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-netherlands.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-nl%2Foffer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the featured buy-box offer for one Amazon.nl ASIN or product URL: EUR price, list price and discount, stock state and text, seller and shipper, delivery promise and the other-offers summary.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-nl%2Foffer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-nl%2Foffer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-nl/offer", "asin": "B09B8X9RGM"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-nl/offer', {'asin': 'B09B8X9RGM'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-nl/offer", {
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
	result, err := c.Run(ctx, "amazon-nl/offer", sandbase.Params{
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

Same call via the path form: `POST /v1/api/amazon-nl/offer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.nl /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.nl/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.nl ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |
| `include_other_offers` | boolean |  | Also fetch the first page (up to 10) of other sellers' offers. One extra request.  |

## Details

The Amazon Netherlands Offer API retrieves the current featured buy-box offer details for an ASIN or product URL on Amazon.nl. It returns pricing in EUR, stock status, delivery promises, and seller fulfillment information. Optionally, it can also return the first page of alternative seller offers.

### Use cases

- Track real-time buy-box price changes and availability for products listed on Amazon.nl.
- Monitor whether Amazon or third-party merchants currently own the featured offer for specific ASINs.
- Verify shipping fees and estimated delivery dates offered to customers in the Netherlands.
- Inspect competing merchant offers listed in the all-offers drawer by enabling additional offer retrieval.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-nl/offer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B09B8X9RGM"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.nl ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `include_other_offers` | boolean | No | Also fetch the first page (up to 10) of other sellers' offers. One extra request. |
| `url` | string | No | HTTPS amazon.nl /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.nl/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B09B8X9RGM",
  "asin_redirected": false,
  "availability_text": "Op voorraad",
  "country": "NL",
  "delivery_date_text": "donderdag, 31 december",
  "delivery_price_text": "GRATIS",
  "delivery_text": "GRATIS bezorging donderdag, 31 december. Bestel binnen 5 u 59 m",
  "fulfilled_by_amazon": true,
  "in_stock": true,
  "list_price": {
    "amount": null,
    "currency": null,
    "display": null
  },
  "observed_at_ms": 1798477248302,
  "offer_state": "featured_offer",
  "other_offers": null,
  "other_offers_text": null,
  "price": {
    "amount": 89.99,
    "currency": "EUR",
    "display": "€ 89,99"
  },
  "requested_asin": "B09B8X9RGM",
  "savings_percent": null,
  "secondary_delivery_text": null,
  "seller": "Amazon",
  "seller_id": null,
  "ships_from": "Amazon",
  "sold_by_amazon": true,
  "title": "Amazon Echo Dot (model 2022) – Imposant geluid – Smartspeaker met wifi, bluetooth en Alexa – spreekt Nederlands – Antraciet, met Alexa+ Early Access",
  "url": "https://www.amazon.nl/dp/B09B8X9RGM"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The resolved 10-character Amazon Standard Identification Number or ISBN-10. |
| `in_stock` | Boolean indicating whether the item is currently available for purchase. |
| `availability_text` | Raw stock availability message in Dutch displayed on the product page. |
| `price.amount` | Numerical purchase price of the featured offer. |
| `price.currency` | Three-letter currency code for the transaction, such as EUR. |
| `seller` | Name of the merchant selling the product in the buy-box. |
| `ships_from` | Entity responsible for dispatching the product, such as Amazon or a third-party seller. |
| `fulfilled_by_amazon` | Boolean flag indicating if the order is fulfilled via Amazon logistics. |
| `delivery_text` | Full delivery promise string including cost, estimated delivery date, and order cutoff times. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the offer data was captured. |

### Notes

- You must provide either a 10-character 'asin' or a valid Amazon.nl HTTPS product 'url'.
- Setting 'include_other_offers' to true fetches up to 10 additional merchant listings from the all-offers drawer.
- Fields like 'list_price.amount' and 'savings_percent' return null when the product has no active discount or reference price.
- For complete catalog details beyond offer data, use the [amazon-nl/product](product.md) API.
- Data comes from Amazon Netherlands and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-nl/offer.json`](../../../catalog/models/amazon-nl/offer.json) · Store page: https://www.sandbase.ai/model/amazon-nl/offer
