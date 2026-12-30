# Amazon Spain Product API: pricing, parameters and code examples

`amazon-es/product` · data API · Amazon Spain · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-spain.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-es%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get public Amazon.es product details by ASIN or URL: title, brand, EUR price and list price, stock text, buy-box seller and shipper ('Vendido por' / 'Enviado por'), rating summary, images, feature bullets,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-es%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-es%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-es/product", "asin": "B0CFXQP9MP"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-es/product', {'asin': 'B0CFXQP9MP'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-es/product", {
  "asin": "B0CFXQP9MP"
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
	result, err := c.Run(ctx, "amazon-es/product", sandbase.Params{
		"asin": "B0CFXQP9MP",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-es/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.es /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.es/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.es ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |
| `postcode` | string |  | Spanish postcode to deliver to (e.g. 28001). Without it, a session Amazon places outside Spain is moved to 28001, because Amazon.es hides the price of items that do not ship to the session's country. Pattern: ^[0-9]{5}$.  |

## Details

The Amazon Spain Product API retrieves public product listing details from Amazon.es using either a 10-character ASIN or a product URL. It returns listing information including titles, current and list prices in EUR, buy-box merchant and fulfillment data, stock status, ratings, specifications, and available variations. An optional Spanish postal code can be provided to resolve region-specific pricing and delivery options.

### Use cases

- Monitor buy-box pricing, discounts, and merchant assignments on Amazon.es over time.
- Track inventory and stock status text for specific ASINs in the Spanish marketplace.
- Extract technical specifications, descriptions, and feature bullet points for catalog ingestion.
- Map product variation matrices, such as colors and sizes, to their respective ASINs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-es/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B0CFXQP9MP"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.es ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `postcode` | string | No | Spanish postcode to deliver to (e.g. 28001). Without it, a session Amazon places outside Spain is moved to 28001, because Amazon.es hides the price of items that do not ship to the session's country. Pattern: ^[0-9]{5}$. |
| `url` | string | No | HTTPS amazon.es /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.es/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B0CFXQP9MP",
  "asin_redirected": false,
  "availability_text": "En stock",
  "best_sellers_rank": [
    {
      "category": "Belleza",
      "category_url": "https://www.amazon.es/gp/bestsellers/beauty",
      "rank": 5768
    }
  ],
  "brand": "FOREO",
  "byline": "Visita la tienda de FOREO",
  "country": "ES",
  "delivery_postcode": "28001",
  "features": [
    "4 microcorrientes revolucionarias: el único dispositivo con microcorriente avanzada y 3 modos de microcorriente más: elevación, golpeteo y escultura de micro..."
  ],
  "fulfilled_by_amazon": true,
  "in_stock": true,
  "list_price": {
    "amount": 429,
    "currency": "EUR",
    "display": "429,00 €"
  },
  "observed_at_ms": 1798477153521,
  "photos": [
    {
      "thumbnail_url": "https://m.media-amazon.com/images/I/41YesZkTyBL._AC_US40_.jpg",
      "url": "https://m.media-amazon.com/images/I/71160xAkBQL._AC_SL1500_.jpg"
    }
  ],
  "price": {
    "amount": 199.4,
    "currency": "EUR",
    "display": "199,40 €"
  },
  "requested_asin": "B0CFXQP9MP",
  "review_summary": {
    "count_text": "(438)",
    "rating": 4.4,
    "rating_count": 438,
    "rating_text": "4,4 de 5 estrellas"
  },
  "savings_percent": 54,
  "seller": "Foreo",
  "seller_id": "A1XNYD3GYPLU4F",
  "ships_from": "Amazon",
  "sold_by_amazon": false,
  "specifications": [
    {
      "name": "Marca",
      "value": "FOREO"
    }
  ],
  "title": "FOREO Bear 2 - Dispositivo facial avanzado de microcorriente para levantamiento y tonificación, herramienta antienvejecimiento, firme y contorneado, no invas...",
  "url": "https://www.amazon.es/dp/B0CFXQP9MP",
  "variations": {
    "dimensions": [
      {
        "key": "color_name",
        "label": "Color",
        "values": [
          "Fuchsia"
        ]
      }
    ],
    "variants": [
      {
        "asin": "B0CFXQP9MP",
        "attributes": {
          "color_name": "Lavanda"
        },
        "selected": true,
        "url": "https://www.amazon.es/dp/B0CFXQP9MP"
      }
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The resolved 10-character Amazon Standard Identification Number for the product. |
| `price.amount` | The current buy-box purchase price as a numeric float in EUR. |
| `list_price.amount` | The manufacturer's suggested list price or reference price as a numeric float in EUR. |
| `in_stock` | Boolean flag indicating whether the item is currently available for purchase. |
| `seller` | Name of the merchant winning the buy box ('Vendido por'). |
| `ships_from` | Entity responsible for shipping and logistics ('Enviado por'). |
| `review_summary.rating` | Average customer review score on a 5-star scale as a float. |
| `best_sellers_rank[].rank` | Numeric sales rank of the product within the specified category. |
| `variations.variants[].asin` | The distinct ASIN associated with an individual product variation option. |

### Notes

- Requests must include either a valid 10-character 'asin' or an Amazon.es product 'url'.
- If 'postcode' is omitted, requests default to Spanish postal code 28001 to ensure Amazon.es displays localized pricing and shipping availability.
- To find ASINs from keywords before fetching product details, use the [amazon-es/search](search.md) API.
- Data comes from Amazon Spain and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-es/product.json`](../../../catalog/models/amazon-es/product.json) · Store page: https://www.sandbase.ai/model/amazon-es/product
