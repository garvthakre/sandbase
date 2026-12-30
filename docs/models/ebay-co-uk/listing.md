# eBay UK listings Listing API: pricing, parameters and code examples

`ebay-co-uk/listing` · data API · eBay UK listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ebay-uk-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ebay-co-uk%2Flisting#inspect)

**Price:** variable (reference: $0.02) · **Modes:** sync

You have an eBay item number or /itm/ URL and want the listing and who actually sells it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.02)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ebay-co-uk%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ebay-co-uk%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ebay-co-uk/listing", "item_id": "396404635803"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ebay-co-uk/listing', {'item_id': '396404635803'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ebay-co-uk/listing", {
  "item_id": "396404635803"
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
	result, err := c.Run(ctx, "ebay-co-uk/listing", sandbase.Params{
		"item_id": "396404635803",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ebay-co-uk/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An /itm/{id} listing URL on any ebay.* storefront; the numeric id is read on www.ebay.co.uk  |
| `item_id` | string |  | eBay item number (9-15 digits), e.g. "820380322815" Pattern: ^[0-9]{9,15}$.  |

## Details

This API retrieves detailed listing and seller information for a single item on eBay UK (ebay.co.uk). It requires either a numeric eBay item ID or a direct eBay listing URL as input. The returned data includes pricing, stock levels, item specifics, seller feedback metrics, and shipping terms.

### Use cases

- Verify seller reputation and business status before placing an order or integrating vendor data.
- Track inventory levels and pricing fluctuations for specific products on the UK marketplace.
- Extract structured item specifics and categories to catalog competitors' product listings.
- Inspect shipping origin locations, exclusions, and return policies for compliance and fulfillment analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ebay-co-uk/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item_id": "396404635803"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | string | No | eBay item number (9-15 digits), e.g. "820380322815" Pattern: ^[0-9]{9,15}$. |
| `url` | string | No | An /itm/{id} listing URL on any ebay.* storefront; the numeric id is read on www.ebay.co.uk |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_quantity": 9394,
  "best_offer": false,
  "category": "Sound & Vision > Multipurpose Batteries & Power > Single Use Batteries",
  "condition": "New. A brand-new, unused, unopened and undamaged item in original retail packaging (where packaging is applicable). If the item comes direct from a manufactu...",
  "current_bid": null,
  "end_date": "2027-01-05T08:24:35.000Z",
  "image_url": "https://i.ebayimg.com/images/g/HFQAAOSwexxn8Nmq/s-l400.png",
  "item_id": "396404635803",
  "item_specifics": [
    {
      "label": "Condition",
      "value": "New. A brand-new, unused, unopened and undamaged item in original retail packaging (where packaging is applicable). If the item comes direct from a manufactu..."
    }
  ],
  "marketplace": "EBAY_GB",
  "observed_at_ms": 1798476450122,
  "out_of_stock": null,
  "price": {
    "currency": "GBP",
    "text": "£7.19",
    "value": 7.19
  },
  "quantity_text": "9394 sold",
  "returns": [
    {
      "label": "Returns",
      "values": [
        "No returns, but backed by the eBay Money Back Guarantee"
      ]
    }
  ],
  "seller": {
    "business_seller": true,
    "feedback_score": 169364,
    "feedback_url": "https://www.ebay.co.uk/fdbk/feedback_profile/gbmobile-limitedes",
    "member_since": "Member since: 22-Oct-23 in United Kingdom",
    "positive_feedback_text": "Positive Feedback (last 12 months): 99.6%",
    "positive_percent": 99.6,
    "profile_url": "https://www.ebay.co.uk/usr/gbmobile-limitedes",
    "store_url": "https://stores.ebay.co.uk/gbmobilelimitedes",
    "top_rated": true,
    "username": "gbmobile-limitedes"
  },
  "shipping": {
    "cost": null,
    "delivery_estimate": null,
    "destination_country": "DK",
    "excludes": [
      "Afghanistan"
    ],
    "handling_time": null,
    "options": [],
    "ships_from": "London, United Kingdom",
    "ships_to": [
      "United Kingdom"
    ],
    "summary": [
      {
        "label": "Postage",
        "values": [
          "Ask seller for a postage quote"
        ]
      }
    ]
  },
  "start_date": "2025-04-05T07:24:35.000Z",
  "status": "ACTIVE",
  "title": "Duracell AA AAA Batteries Simply Alkaline Long Lasting LR03, LR6 Far Expiry",
  "url": "https://www.ebay.co.uk/itm/396404635803"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_id` | The unique numeric identifier of the eBay listing as a string. |
| `status` | The current lifecycle state of the listing, such as 'ACTIVE'. |
| `price.value` | The numeric purchase price of the item, denominated in the currency specified by price.currency. |
| `available_quantity` | The total number of units currently available for purchase. |
| `item_specifics[].label` | The attribute name for a product characteristic, such as 'Condition' or 'Quantity'. |
| `seller.username` | The eBay username of the account selling the item. |
| `seller.positive_percent` | The percentage of positive feedback received by the seller over the trailing 12 months. |
| `seller.business_seller` | A boolean indicating whether the seller is registered as a business account. |
| `shipping.ships_from` | The geographic location or city and country from which the item is dispatched. |
| `shipping.excludes[]` | A list of countries, regions, or territories to which the seller will not ship. |

### Notes

- Requests require either a 9 to 15-digit numeric 'item_id' matching '^[0-9]{9,15}$' or an eBay '/itm/{id}' URL.
- When providing a 'url' parameter from any international eBay domain, the numeric ID is extracted and queried against ebay.co.uk.
- Auction listings will display the latest bid amount under 'current_bid', which is null for fixed-price Buy It Now listings.
- Data comes from eBay UK listings and is returned as the source publishes it.

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ebay-co-uk/listing.json`](../../../catalog/models/ebay-co-uk/listing.json) · Store page: https://www.sandbase.ai/model/ebay-co-uk/listing
