# Amazon México Offers API: pricing, parameters and code examples

`amazon-com-mx/offers` · data API · Amazon México · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-m-xico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-mx%2Foffers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare sellers and conditions for a known ASIN; product only returns the featured offer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Foffers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Foffers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-mx/offers", "asin": "B00FLYWNYQ"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-mx/offers', {'asin': 'B00FLYWNYQ'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-mx/offers", {
  "asin": "B00FLYWNYQ"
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
	result, err := c.Run(ctx, "amazon-com-mx/offers", sandbase.Params{
		"asin": "B00FLYWNYQ",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-mx/offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.com.mx product URL containing /dp/{asin} or /gp/product/{asin}. Supply this or asin.  |
| `asin` | string |  | Ten-character ASIN, e.g. B00FLYWNYQ. Supply this or url. Pattern: ^[A-Za-z0-9]{10}$.  |
| `page` | number |  | Offer list page (pageno=). Amazon renders up to 10 other offers per page.  |

## Details

This API retrieves all merchant listings from the all-offers panel for a specific ASIN on Amazon.com.mx. It returns the pinned featured offer alongside secondary offers sorted by price and delivery, including item conditions, seller ratings, prices in MXN, and fulfillment details. Requests require either a 10-character ASIN or a valid Amazon.com.mx product URL.

### Use cases

- Identify all competing third-party sellers and their respective prices for a target product.
- Track seller fulfillment methods by comparing merchant-fulfilled offers against Prime and FBA listings.
- Monitor used and refurbished item conditions available alongside new inventory.
- Evaluate Buy Box competition by contrasting the pinned featured offer with secondary merchant offers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-mx/offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B00FLYWNYQ"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Ten-character ASIN, e.g. B00FLYWNYQ. Supply this or url. Pattern: ^[A-Za-z0-9]{10}$. |
| `page` | number | No | Offer list page (pageno=). Amazon renders up to 10 other offers per page. |
| `url` | string | No | HTTPS amazon.com.mx product URL containing /dp/{asin} or /gp/product/{asin}. Supply this or asin. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B00FLYWNYQ",
  "count": 3,
  "country": "MX",
  "has_more": false,
  "next_page": null,
  "observed_at_ms": 1798477167672,
  "offers": [
    {
      "condition": "Nuevo",
      "delivery_date_text": "el jueves, 31 de diciembre",
      "delivery_price_text": "GRATIS",
      "delivery_text": "Entrega GRATIS el jueves, 31 de diciembre",
      "fulfilled_by_amazon": true,
      "price": {
        "amount": 3799,
        "currency": "MXN",
        "display": "$3,799.00"
      },
      "seller_id": "A2ZJSSDBCDIZ77",
      "seller_name": "quanax",
      "seller_rating": 3,
      "seller_rating_text": "La calificación del vendedor es 3 de 5 estrellas (1873 calificaciones) 44% positivas en los últimos 12 meses",
      "ships_from": "Amazon",
      "sold_by_amazon": false
    }
  ],
  "page": 1,
  "pinned_offer": {
    "condition": "Nuevo",
    "delivery_date_text": "entre el 21 de enero - 9 de febrero",
    "delivery_price_text": "GRATIS",
    "delivery_text": "Entrega GRATIS desde Estados Unidos entre el 21 de enero - 9 de febrero.",
    "fulfilled_by_amazon": true,
    "price": {
      "amount": 2524.05,
      "currency": "MXN",
      "display": "$2,524.05"
    },
    "seller_id": "A1G99GVHAT2WD8",
    "seller_name": "Amazon Estados Unidos",
    "seller_rating": null,
    "seller_rating_text": null,
    "ships_from": "Amazon Estados Unidos",
    "sold_by_amazon": true
  },
  "rating": 4.8,
  "rating_count": 101620,
  "title": "Instant Pot IP-DUO6, Olla de presión 7 en 1, Programable, capacidad para 24 tazas",
  "total_count": 3,
  "total_text": "3 otras opciones",
  "url": "https://www.amazon.com.mx/dp/B00FLYWNYQ?aod=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The 10-character Amazon Standard Identification Number for the requested product. |
| `pinned_offer` | The primary featured Buy Box listing displayed at the top of the all-offers panel. |
| `pinned_offer.price.amount` | The numeric price value of the pinned offer in Mexican Pesos (MXN). |
| `offers[]` | List of alternative seller offers sorted by price and delivery promise. |
| `offers[].seller_id` | The unique merchant identifier string for the seller offering the item. |
| `offers[].condition` | The stated physical condition of the item, such as 'Nuevo'. |
| `offers[].fulfilled_by_amazon` | Boolean flag indicating whether the order is fulfilled by Amazon logistics. |
| `offers[].seller_rating` | The seller's average customer review rating out of 5 stars. |
| `total_count` | Amazon's reported total count of additional offers outside the pinned listing. |
| `has_more` | Boolean indicating whether additional pages of seller offers exist. |

### Notes

- You must provide either `asin` matching `^[A-Za-z0-9]{10}$` or a full product `url` containing `/dp/{asin}` or `/gp/product/{asin}`.
- Results paginate via the `page` parameter, rendering up to 10 secondary offers per page; check `has_more` to determine if subsequent pages exist.
- Use [amazon-com-mx/product](product.md) if you only require primary product attributes and the default Buy Box offer rather than every third-party listing.
- Data comes from Amazon México and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-mx/offers.json`](../../../catalog/models/amazon-com-mx/offers.json) · Store page: https://www.sandbase.ai/model/amazon-com-mx/offers
