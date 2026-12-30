# eBay Germany listings Listing API: pricing, parameters and code examples

`ebay-de/listing` · data API · eBay Germany listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ebay-germany-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ebay-de%2Flisting#inspect)

**Price:** variable (reference: $0.02) · **Modes:** sync

You have an eBay item number or /itm/ URL and want the listing and who actually sells it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.02)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ebay-de%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ebay-de%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ebay-de/listing", "url": "https://www.ebay.de/itm/204369157385"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ebay-de/listing', {'url': 'https://www.ebay.de/itm/204369157385'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ebay-de/listing", {
  "url": "https://www.ebay.de/itm/204369157385"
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
	result, err := c.Run(ctx, "ebay-de/listing", sandbase.Params{
		"url": "https://www.ebay.de/itm/204369157385",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ebay-de/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An /itm/{id} listing URL on any ebay.* storefront; the numeric id is read on www.ebay.de  |
| `item_id` | string |  | eBay item number (9-15 digits), e.g. "860164671132" Pattern: ^[0-9]{9,15}$.  |

## Details

This API retrieves detailed product listing data for a single item on eBay Germany (ebay.de). It takes either a direct numeric item ID or an eBay listing URL as input and extracts listing information including pricing, item specifics, seller profile links, shipping configurations, and return policies.

### Use cases

- Extract product specifications and conditions for competitive price tracking on eBay.de.
- Identify the seller username and feedback profile associated with a specific item ID.
- Verify shipping destinations, exclusions, and return terms for cross-border logistics planning.
- Monitor listing lifecycle details such as active status, start dates, and planned end dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ebay-de/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.ebay.de/itm/204369157385"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | string | No | eBay item number (9-15 digits), e.g. "860164671132" Pattern: ^[0-9]{9,15}$. |
| `url` | string | No | An /itm/{id} listing URL on any ebay.* storefront; the numeric id is read on www.ebay.de |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_quantity": null,
  "best_offer": false,
  "category": null,
  "condition": "Neu: Neuer, unbenutzter und unbeschädigter Artikel in nicht geöffneter Originalverpackung (soweit eine Verpackung vorhanden ist). Die Verpackung sollte der i...",
  "current_bid": null,
  "end_date": "2027-01-16T10:53:53.000Z",
  "image_url": "https://i.ebayimg.com/images/g/TE8AAeSwAPhq426z/s-l500.jpg",
  "item_id": "204369157385",
  "item_specifics": [
    {
      "label": "Ablaufdatum",
      "value": "MHD bis 2030"
    }
  ],
  "marketplace": "EBAY_DE",
  "observed_at_ms": 1798476473742,
  "out_of_stock": null,
  "price": {
    "currency": "EUR",
    "text": "EUR 3,49",
    "value": 3.49
  },
  "quantity_text": null,
  "returns": [
    {
      "label": "Frist",
      "values": [
        "Akzeptiert innerhalb von 30 Tagen"
      ]
    }
  ],
  "seller": {
    "feedback_url": "https://www.ebay.de/fdbk/feedback_profile/trendtech24",
    "profile_url": "https://www.ebay.de/usr/trendtech24",
    "username": "trendtech24"
  },
  "shipping": {
    "cost": {
      "currency": "EUR",
      "text": "Gratis 3-Tage-Lieferung - Sendungsverfolgung",
      "value": null
    },
    "delivery_estimate": null,
    "excludes": [
      "Afrika"
    ],
    "handling_time": null,
    "options": [
      "Gratis 3-Tage-Lieferung - Sendungsverfolgung"
    ],
    "ships_from": "Korbach, Deutschland",
    "ships_to": [
      "Deutschland"
    ],
    "summary": []
  },
  "start_date": "2023-06-16T09:53:53.000Z",
  "status": "ACTIVE",
  "title": "Varta Industrial Pro AAA AA Mignon Micro Batterie MHD 2036 1-500 Stück Alkaline",
  "url": "https://www.ebay.de/itm/204369157385"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_id` | The unique numeric identifier for the eBay listing as a string. |
| `status` | The current lifecycle state of the listing, such as 'ACTIVE'. |
| `price.value` | The listing price expressed as a floating-point number in the currency defined by price.currency. |
| `item_specifics[].label` | The name or attribute key for a listed product specification, such as 'Batteriegröße'. |
| `seller.username` | The eBay username of the merchant offering the item. |
| `shipping.ships_from` | The location description indicating where the merchant dispatches the item from. |
| `shipping.excludes[]` | Geographic regions or countries where the seller will not ship this item. |
| `returns[].values[]` | The detailed policy clauses and deadlines governing item returns. |

### Notes

- You can query listings by providing either a 9-to-15-digit 'item_id' or a full eBay listing 'url' matching the /itm/{id} structure.
- Listing attributes with no applicable data or unavailable quantities return as 'null'.
- To look up broader catalog data or track other products by a merchant, combine this endpoint with [ebay-de/search](search.md) or inspect the vendor via [ebay-de/seller-profile](seller-profile.md).
- Data comes from eBay Germany listings and is returned as the source publishes it.

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ebay-de/listing.json`](../../../catalog/models/ebay-de/listing.json) · Store page: https://www.sandbase.ai/model/ebay-de/listing
