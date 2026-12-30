# Amazon México Product API: pricing, parameters and code examples

`amazon-com-mx/product` · data API · Amazon México · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-m-xico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-mx%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read one product in depth after search or best_sellers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-mx/product", "asin": "B0CFX3B9ZS"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-mx/product', {'asin': 'B0CFX3B9ZS'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-mx/product", {
  "asin": "B0CFX3B9ZS"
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
	result, err := c.Run(ctx, "amazon-com-mx/product", sandbase.Params{
		"asin": "B0CFX3B9ZS",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-mx/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.com.mx product URL containing /dp/{asin} or /gp/product/{asin}. Supply this or asin.  |
| `asin` | string |  | Ten-character ASIN, e.g. B00FLYWNYQ. Supply this or url. Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

The Amazon México Product API retrieves full product details from Amazon.com.mx for a specified item. It requires either a 10-character ASIN or a valid Amazon.com.mx product URL. Returned data includes the buy-box price, merchant details, financing text, gallery images, product specifications, and variation trees.

### Use cases

- Load complete product metadata and technical specifications after discovering an item via search.
- Verify buy-box pricing, stock status, and seller identity for items listed on Amazon México.
- Inspect available item dimensions such as color or size along with their sibling ASINs.
- Extract delivery date estimates and shipping promises for the default Mexico City location.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-mx/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B0CFX3B9ZS"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Ten-character ASIN, e.g. B00FLYWNYQ. Supply this or url. Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | HTTPS amazon.com.mx product URL containing /dp/{asin} or /gp/product/{asin}. Supply this or asin. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B0CFX3B9ZS",
  "availability_text": "Disponible",
  "best_sellers_rank": [
    {
      "category": "Hogar y Cocina",
      "rank": 1,
      "url": "https://www.amazon.com.mx/gp/bestsellers/kitchen/ref=pd_zg_ts_kitchen"
    }
  ],
  "brand": "Raganet",
  "byline": "Visita la tienda de Raganet",
  "condition": null,
  "country": "MX",
  "coupon_text": "Suma y Ahorra 5% en 5+ artículos elegibles productos elegibles Suma y Ahorra 5% extra en 10+ artículos elegibles productos elegibles",
  "deal_badge": null,
  "delivery_date_text": "el jueves, 31 de diciembre",
  "delivery_price_text": "GRATIS",
  "delivery_text": "Entrega GRATIS el jueves, 31 de diciembre en tu primer pedido",
  "features": [
    "Nuestras perchas de terciopelo delgadas y elegantes ayudarán a maximizar el espacio de tu clóset para que ya no tengas que lidiar con armarios desacomodados,..."
  ],
  "fulfilled_by_amazon": true,
  "in_stock": true,
  "installments_text": "$74.50 x4 meses sin intereses con Nu",
  "list_price": {
    "amount": 334.64,
    "currency": "MXN",
    "display": "$334.64"
  },
  "observed_at_ms": 1798477175099,
  "offer_state": "featured_offer",
  "other_offers_text": null,
  "photos": [
    {
      "thumbnail_url": "https://m.media-amazon.com/images/I/410bp0XnTYL._AC_US100_.jpg",
      "url": "https://m.media-amazon.com/images/I/61Ml0FDoVML._AC_SL1200_.jpg"
    }
  ],
  "price": {
    "amount": 298,
    "currency": "MXN",
    "display": "$298.00"
  },
  "redirected": false,
  "review_summary": {
    "count_text": "1,568 Opiniones",
    "rating": 4.7,
    "rating_count": 1568,
    "rating_text": "4.7 de 5 estrellas"
  },
  "savings_percent": 11,
  "savings_text": "-11%",
  "secondary_delivery_text": "O entrega más rápida mañana 8:30 a. m. - 1:00 p. m.. Realiza el pedido en 12 hrs 30 mins",
  "seller": "Raga Basics",
  "seller_id": "A235JD4HGBSNWX",
  "served_asin": "B0CFX3B9ZS",
  "ships_from": "Amazon",
  "sold_by_amazon": false,
  "specifications": [
    {
      "name": "Color",
      "value": "Negro"
    }
  ],
  "title": "RagaBasics, Set de 50 Ganchos Metalicos Cubiertos con Terciopelo, Perchas de Alta Calidad, Gancho con Rotacion 360°, Ganchos Antideslizantes y Resistentes (N...",
  "url": "https://www.amazon.com.mx/dp/B0CFX3B9ZS",
  "variations": {
    "dimensions": [
      {
        "key": "color_name",
        "label": "Color",
        "values": [
          "Beige"
        ]
      }
    ],
    "variants": [
      {
        "asin": "B0CFX3B9ZS",
        "attributes": {
          "color_name": "Negro",
          "size_name": "50"
        },
        "selected": true,
        "url": "https://www.amazon.com.mx/dp/B0CFX3B9ZS"
      }
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The 10-character Amazon Standard Identification Number for the requested product. |
| `price.amount` | Current buy-box price as a numeric value in Mexican Pesos (MXN). |
| `installments_text` | Available interest-free monthly installment (meses sin intereses) promotion text, or null if unavailable. |
| `in_stock` | Boolean indicating whether the product is currently in stock and purchasable. |
| `seller_id` | Unique Amazon merchant identifier for the seller currently winning the featured offer. |
| `best_sellers_rank[].rank` | Numerical sales rank position within the associated Amazon.com.mx product category. |
| `photos[].url` | Direct HTTPS URL to the full-size product image in the gallery. |
| `review_summary.rating` | Average customer star rating score on a scale from 1.0 to 5.0. |
| `variations.variants[].asin` | The ASIN corresponding to a specific variation combination of the product. |

### Notes

- You must supply either `asin` matching `^[A-Za-z0-9]{10}$` or a full product `url` containing `/dp/{asin}` or `/gp/product/{asin}`.
- Unavailable or missing product attributes return `null`, and full customer review text is omitted because it requires account authentication.
- To query all seller listings for an item rather than just the featured offer, use [amazon-com-mx/offers](offers.md).
- To retrieve buy-box prices across multiple items simultaneously without full product specifications, use [amazon-com-mx/prices](prices.md).
- Data comes from Amazon México and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-mx/product.json`](../../../catalog/models/amazon-com-mx/product.json) · Store page: https://www.sandbase.ai/model/amazon-com-mx/product
