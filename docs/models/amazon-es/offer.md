# Amazon Spain Offer API: pricing, parameters and code examples

`amazon-es/offer` · data API · Amazon Spain · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-spain.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-es%2Foffer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the featured buy-box offer for one Amazon.es ASIN or product URL: EUR price, list price and discount, stock state and text, seller and shipper, delivery promise and the other-offers summary.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-es%2Foffer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-es%2Foffer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-es/offer", "asin": "B08G9B22QS"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-es/offer', {'asin': 'B08G9B22QS'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-es/offer", {
  "asin": "B08G9B22QS"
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
	result, err := c.Run(ctx, "amazon-es/offer", sandbase.Params{
		"asin": "B08G9B22QS",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-es/offer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.es /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.es/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.es ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |
| `postcode` | string |  | Spanish postcode to deliver to (e.g. 28001). Without it, a session Amazon places outside Spain is moved to 28001, because Amazon.es hides the price of items that do not ship to the session's country. Pattern: ^[0-9]{5}$.  |
| `include_other_offers` | boolean |  | Also fetch the first page (up to 10) of other sellers' offers. One extra request.  |

## Details

This API returns the featured Buy Box offer for a product on Amazon.es, including current and list prices, stock status, delivery promises, and merchant details. Requests require either a 10-character ASIN or an Amazon.es product URL, with optional parameters for destination postal code and secondary seller offers.

### Use cases

- Tracking Buy Box price changes and active discounts on Amazon.es over time.
- Verifying stock availability and estimated delivery dates for specific Spanish postal codes.
- Identifying whether Amazon Retail or a third-party seller holds the featured offer.
- Monitoring competitor pricing by retrieving secondary seller offers via the all-offers drawer.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-es/offer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B08G9B22QS"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.es ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `include_other_offers` | boolean | No | Also fetch the first page (up to 10) of other sellers' offers. One extra request. |
| `postcode` | string | No | Spanish postcode to deliver to (e.g. 28001). Without it, a session Amazon places outside Spain is moved to 28001, because Amazon.es hides the price of items that do not ship to the session's country. Pattern: ^[0-9]{5}$. |
| `url` | string | No | HTTPS amazon.es /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.es/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B08G9B22QS",
  "asin_redirected": false,
  "availability_text": "En stock",
  "country": "ES",
  "delivery_date_text": "el sábado, 2 de enero",
  "delivery_postcode": "28001",
  "delivery_price_text": "GRATIS",
  "delivery_text": "Entrega GRATIS el sábado, 2 de enero",
  "fulfilled_by_amazon": true,
  "in_stock": true,
  "list_price": {
    "amount": 239,
    "currency": "EUR",
    "display": "239,00 €"
  },
  "observed_at_ms": 1798477154159,
  "offer_state": "featured_offer",
  "other_offers": null,
  "other_offers_text": "Nueva & De segunda mano (4) desde 102,30€ Envío GRATIS.",
  "price": {
    "amount": 123.5,
    "currency": "EUR",
    "display": "123,50 €"
  },
  "requested_asin": "B08G9B22QS",
  "savings_percent": 48,
  "secondary_delivery_text": "Entrega más rápida el miércoles, 30 de diciembre. Haz el pedido en 6 horas",
  "seller": "Amazon",
  "seller_id": null,
  "ships_from": "Amazon",
  "sold_by_amazon": true,
  "title": "FOREO BEAR mini Masajeador facial eléctrico de microcorrientes - Define el contorno de la mandíbula - Lifting facial no invasivo - Lavender",
  "url": "https://www.amazon.es/dp/B08G9B22QS"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price.amount` | Current Buy Box purchase price as a numeric value in EUR. |
| `list_price.amount` | Reference list price as a numeric value in EUR prior to discounts. |
| `savings_percent` | Integer percentage discount calculated between the list price and the current price. |
| `in_stock` | Boolean indicator showing whether the product is currently available to order. |
| `seller` | Name of the merchant selling the featured offer, such as Amazon or a third-party vendor. |
| `ships_from` | Name of the entity fulfilling and dispatching the product. |
| `fulfilled_by_amazon` | Boolean flag indicating whether the order is handled through Amazon fulfillment logistics. |
| `delivery_text` | Complete localized delivery estimate string, including cost and promised arrival date. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the offer data was recorded. |

### Notes

- You must supply either an `asin` (10-character alphanumeric string) or a canonical Amazon.es `url`.
- If no `postcode` is supplied, the session defaults to 28001 (Madrid) to ensure pricing is visible for items restricted to Spanish addresses.
- Setting `include_other_offers` to true fetches the first page of up to 10 additional merchant listings into `other_offers`.
- For general catalog metadata, specifications, and images, use [amazon-es/product](product.md).
- Data comes from Amazon Spain and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-es/offer.json`](../../../catalog/models/amazon-es/offer.json) · Store page: https://www.sandbase.ai/model/amazon-es/offer
