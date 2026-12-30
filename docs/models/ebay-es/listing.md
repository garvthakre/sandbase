# eBay Spain listings Listing API: pricing, parameters and code examples

`ebay-es/listing` · data API · eBay Spain listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ebay-spain-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ebay-es%2Flisting#inspect)

**Price:** variable (reference: $0.02) · **Modes:** sync

You have an eBay item number or /itm/ URL and want the listing and who actually sells it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.02)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ebay-es%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ebay-es%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ebay-es/listing", "item_id": "326359190949"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ebay-es/listing', {'item_id': '326359190949'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ebay-es/listing", {
  "item_id": "326359190949"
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
	result, err := c.Run(ctx, "ebay-es/listing", sandbase.Params{
		"item_id": "326359190949",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ebay-es/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An /itm/{id} listing URL on any ebay.* storefront; the numeric id is read on www.ebay.es  |
| `item_id` | string |  | eBay item number (9-15 digits), e.g. "375903480418" Pattern: ^[0-9]{9,15}$.  |

## Details

This API retrieves detailed listing and seller data for items on eBay Spain (ebay.es). It returns pricing, stock levels, item specifics, return terms, shipping logistics, and seller ratings. Requests require either a numeric eBay item ID or a standard eBay listing URL.

### Use cases

- Monitor product pricing, availability, and auction bid status for inventory tracking.
- Evaluate seller performance by checking feedback percentages, account age, and business status.
- Verify shipping destinations, exclusions, and dispatch locations for cross-border fulfillment checks.
- Extract structured product attributes and item specifics to enrich catalog data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ebay-es/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item_id": "326359190949"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | string | No | eBay item number (9-15 digits), e.g. "375903480418" Pattern: ^[0-9]{9,15}$. |
| `url` | string | No | An /itm/{id} listing URL on any ebay.* storefront; the numeric id is read on www.ebay.es |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_quantity": 2,
  "best_offer": false,
  "category": "Jouets et jeux > Jeux de construction > LEGO > Kits complets et packs",
  "condition": "Nuevo. Un artículo nuevo, sin usar, sin abrir y sin desperfectos. Consulta el anuncio del vendedor si deseas más información. Ver todos los estados del artículo",
  "current_bid": null,
  "end_date": "2027-01-02T16:42:32.000Z",
  "image_url": "https://i.ebayimg.com/images/g/9tEAAOSwLrhnTeIo/s-l400.jpg",
  "item_id": "326359190949",
  "item_specifics": [
    {
      "label": "Estado",
      "value": "Nuevo. Un artículo nuevo, sin usar, sin abrir y sin desperfectos. Consulta el anuncio del vendedor si deseas más información. Ver todos los estados del artículo"
    }
  ],
  "marketplace": "EBAY_FR",
  "observed_at_ms": 1798476499444,
  "out_of_stock": false,
  "price": {
    "currency": "EUR",
    "text": "81,08 €",
    "value": 81.08
  },
  "quantity_text": "2 vendidos",
  "returns": [
    {
      "label": "Devoluciones",
      "values": [
        "Aceptadas en un plazo de 14 días"
      ]
    }
  ],
  "seller": {
    "business_seller": true,
    "feedback_score": 14346,
    "feedback_url": "https://www.ebay.es/fdbk/feedback_profile/faire-affaires_com",
    "member_since": "Antigüedad del usuario: 28-Nov-09 en Francia",
    "positive_feedback_text": "Votos positivos (últimos 12 meses): 99,4%",
    "positive_percent": 99.4,
    "profile_url": "https://www.ebay.es/usr/faire-affaires_com",
    "store_url": "https://stores.ebay.es/faireaffairesc0m",
    "top_rated": true,
    "username": "faire-affaires_com"
  },
  "shipping": {
    "cost": {
      "currency": "EUR",
      "text": "Este artículo no se envía a Suiza",
      "value": null
    },
    "delivery_estimate": null,
    "destination_country": "CH",
    "excludes": [
      "Albania"
    ],
    "handling_time": null,
    "options": [
      "Este artículo no se envía a Suiza"
    ],
    "ships_from": "SERAINCOURT, Francia",
    "ships_to": [
      "Todo el mundo"
    ],
    "summary": [
      {
        "label": "Envío",
        "values": [
          "Este artículo no se envía a Suiza"
        ]
      }
    ]
  },
  "start_date": "2024-12-02T16:42:32.000Z",
  "status": "ACTIVE",
  "title": "LEGO Star wars Millennium Falcon 75375 / Vaisseau spatial Enfant NOEL",
  "url": "https://www.ebay.es/itm/326359190949"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_id` | The numeric eBay listing identifier as a string. |
| `price.value` | The current purchase price expressed as a floating-point number. |
| `price.currency` | The three-letter ISO currency code for the price, such as EUR. |
| `available_quantity` | The number of units currently available for purchase. |
| `item_specifics[].label` | The attribute name in the item's specification list, such as Estado or Cantidad. |
| `item_specifics[].value` | The attribute value corresponding to the specification label. |
| `seller.username` | The eBay username of the account selling the item. |
| `seller.positive_percent` | The seller's positive feedback rating over the past 12 months as a percentage. |
| `shipping.ships_from` | The geographic location where the item is dispatched from. |
| `shipping.excludes[]` | Countries or regions to which the seller will not ship the item. |

### Notes

- Provide either an `item_id` (a 9 to 15 digit string) or an `/itm/` listing `url` from any eBay domain; URLs are resolved through ebay.es.
- Auction listings include active bid amounts in `current_bid`, while fixed-price listings return `null` for bid fields.
- To discover listing IDs by keyword or category, use the [ebay-es/search](search.md) endpoint.
- Data comes from eBay Spain listings and is returned as the source publishes it.

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ebay-es/listing.json`](../../../catalog/models/ebay-es/listing.json) · Store page: https://www.sandbase.ai/model/ebay-es/listing
