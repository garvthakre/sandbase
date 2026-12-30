# eBay France listings Listing API: pricing, parameters and code examples

`ebay-fr/listing` · data API · eBay France listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ebay-france-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ebay-fr%2Flisting#inspect)

**Price:** variable (reference: $0.02) · **Modes:** sync

You have an eBay item number or /itm/ URL and want the listing and who actually sells it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.02)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ebay-fr%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ebay-fr%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ebay-fr/listing", "url": "https://www.ebay.fr/itm/384904030156"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ebay-fr/listing', {'url': 'https://www.ebay.fr/itm/384904030156'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ebay-fr/listing", {
  "url": "https://www.ebay.fr/itm/384904030156"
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
	result, err := c.Run(ctx, "ebay-fr/listing", sandbase.Params{
		"url": "https://www.ebay.fr/itm/384904030156",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ebay-fr/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An /itm/{id} listing URL on any ebay.* storefront; the numeric id is read on www.ebay.fr  |
| `item_id` | string |  | eBay item number (9-15 digits), e.g. "117501562735" Pattern: ^[0-9]{9,15}$.  |

## Details

This API retrieves detailed listing and seller data for a single product on eBay France (ebay.fr). It accepts either a numeric eBay item ID or a standard eBay product URL as input. The response provides pricing, listing status, item specifics, seller information, return policies, and shipping terms.

### Use cases

- Track price changes and availability for specific products listed on eBay France.
- Verify seller identity, feedback URLs, and business status before placing orders.
- Audit product attributes and technical specifications directly from the listing specifics.
- Extract delivery estimates, handling times, and geographic shipping exclusions for fulfillment analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ebay-fr/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.ebay.fr/itm/384904030156"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | string | No | eBay item number (9-15 digits), e.g. "117501562735" Pattern: ^[0-9]{9,15}$. |
| `url` | string | No | An /itm/{id} listing URL on any ebay.* storefront; the numeric id is read on www.ebay.fr |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_quantity": null,
  "best_offer": false,
  "category": null,
  "condition": "Neuf: Objet neuf et intact, n'ayant jamais servi, non ouvert, vendu dans son emballage d'origine (lorsqu'il y en a un). L'emballage doit être le même que cel...",
  "current_bid": null,
  "end_date": "2027-01-22T12:25:49.000Z",
  "image_url": "https://i.ebayimg.com/images/g/9gcAAOSwxcFjxE0J/s-l500.jpg",
  "item_id": "384904030156",
  "item_specifics": [
    {
      "label": "Ampères-heures",
      "value": "1260 mAh"
    }
  ],
  "marketplace": "EBAY_FR",
  "observed_at_ms": 1798476521867,
  "out_of_stock": null,
  "price": {
    "currency": "EUR",
    "text": "3,99 EUR/pièce",
    "value": 3.99
  },
  "quantity_text": null,
  "returns": [
    {
      "label": "Retours",
      "values": [
        "Acceptés sous 30 jours"
      ]
    }
  ],
  "seller": {
    "feedback_url": "https://www.ebay.fr/fdbk/feedback_profile/gj_store_pro",
    "profile_url": "https://www.ebay.fr/usr/gj_store_pro",
    "username": "gj_store_pro"
  },
  "shipping": {
    "cost": {
      "currency": "EUR",
      "text": "Livraison en Relais Mondial Relay",
      "value": null
    },
    "delivery_estimate": null,
    "excludes": [
      "Bélarus"
    ],
    "handling_time": "Envoi sous 1 jour ouvré après réception du paiement. En savoir plus",
    "options": [
      "Livraison en Relais Mondial Relay"
    ],
    "ships_from": "VIMINES, France",
    "ships_to": [
      "France"
    ],
    "summary": []
  },
  "start_date": "2022-05-22T11:25:49.000Z",
  "status": "ACTIVE",
  "title": "Piles AAA LR03 VARTA - AA LR06 INDUSTRIAL PRO LR3 LR6 PILE 1,5 V ALCALINE",
  "url": "https://www.ebay.fr/itm/384904030156"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_id` | The numeric unique identifier for the eBay listing as a string. |
| `status` | The current state of the listing, such as ACTIVE. |
| `price.value` | The numeric price of the item in the currency specified by price.currency. |
| `item_specifics[].label` | The attribute name for an item specification, such as chemical composition or capacity. |
| `seller.username` | The eBay username of the merchant offering the item. |
| `shipping.ships_from` | The geographic location where the item is dispatched from, including city and country. |
| `shipping.excludes[]` | Country names that the seller excludes from delivery. |
| `returns[].values[]` | Text statements detailing return policy terms, acceptable timeframes, and who pays return shipping. |

### Notes

- Provide either `item_id` (a 9- to 15-digit string) or a full `url` pointing to an `/itm/` page on any eBay domain.
- Shipping quotes default to France (FR), but if French routing is restricted by eBay, fallback destinations like AU, JP, or US may be applied, potentially omitting French delivery costs.
- To find item IDs by keyword across listings, use [ebay-fr/search](search.md), or look up broader merchant details via [ebay-fr/seller-profile](seller-profile.md).
- Data comes from eBay France listings and is returned as the source publishes it.

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ebay-fr/listing.json`](../../../catalog/models/ebay-fr/listing.json) · Store page: https://www.sandbase.ai/model/ebay-fr/listing
