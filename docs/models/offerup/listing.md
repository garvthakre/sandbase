# OfferUp Listing API: pricing, parameters and code examples

`offerup/listing` · data API · OfferUp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/offerup.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=offerup%2Flisting#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Verify that a listing found by `search_listings` is still available (`available` is true only while the state is LISTED and the listing is not removed) and read its full record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=offerup%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=offerup%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "offerup/listing", "listing_id": "1401511d-1928-3dcd-90f0-bec2f95c0bb1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('offerup/listing', {'listing_id': '1401511d-1928-3dcd-90f0-bec2f95c0bb1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("offerup/listing", {
  "listing_id": "1401511d-1928-3dcd-90f0-bec2f95c0bb1"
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
	result, err := c.Run(ctx, "offerup/listing", sandbase.Params{
		"listing_id": "1401511d-1928-3dcd-90f0-bec2f95c0bb1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/offerup/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An offerup.com/item/detail/{listing_id} URL.  |
| `item_id` | number |  | Numeric OfferUp item id (`item_id` in a `listing` or `seller_listings` result).  |
| `latitude` | number |  | Optional device latitude; with longitude, OfferUp returns the distance to the listing.  |
| `longitude` | number |  | Longitude.  |
| `listing_id` | string |  | Listing UUID as in https://offerup.com/item/detail/{listing_id} and in `search_listings` results. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |

## Details

This API retrieves detailed information for a single OfferUp listing using its UUID (`listing_id`), numeric `item_id`, or web `url`. The response includes the item title, description, price, availability state, fulfillment options, category hierarchy, photo URLs, and seller profile summary. Passing optional device coordinates computes the distance in miles to the item's location.

### Use cases

- Verify whether a listing discovered in search results is still available for purchase.
- Fetch high-resolution image URLs and full descriptions for an item detail page.
- Retrieve the seller's user ID and rating to inspect their profile and other items.
- Inspect local pickup and shipping fulfillment options along with associated shipping costs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/offerup/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": "1401511d-1928-3dcd-90f0-bec2f95c0bb1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | number | No | Numeric OfferUp item id (`item_id` in a `listing` or `seller_listings` result). |
| `latitude` | number | No | Optional device latitude; with longitude, OfferUp returns the distance to the listing. |
| `listing_id` | string | No | Listing UUID as in https://offerup.com/item/detail/{listing_id} and in `search_listings` results. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |
| `longitude` | number | No | Longitude. |
| `url` | string | No | An offerup.com/item/detail/{listing_id} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available": false,
  "badges": [],
  "category": {
    "id": "2.1",
    "l1_id": "2",
    "l1_name": "Home & Garden",
    "l2_id": "2.1",
    "l2_name": "Furniture",
    "l3_id": null,
    "l3_name": null,
    "name": "Furniture"
  },
  "condition_code": 40,
  "currency": "USD",
  "description": "Classic wood gun rifle cabinet, wood, includes heater and interior light. Hold 6 long guns. Doors lock, one key included. One piece, does not come apart. \n\n2...",
  "distance_miles": null,
  "fulfillment": {
    "buy_it_now": false,
    "can_ship_to_buyer": false,
    "estimated_delivery_end": null,
    "estimated_delivery_start": null,
    "local_pickup": true,
    "seller_pays_shipping": false,
    "shipping": false,
    "shipping_price": null
  },
  "is_firm_price": false,
  "is_local": false,
  "is_merchant_item": false,
  "is_removed": false,
  "item_id": "1873891084",
  "last_edited": null,
  "listing_id": "1401511d-1928-3dcd-90f0-bec2f95c0bb1",
  "location": {
    "latitude": 47.783,
    "longitude": -122.153,
    "name": "Woodinville, WA"
  },
  "merchant_id": null,
  "observed_at_ms": 1798477217479,
  "original_price": "0",
  "original_title": "Wood Gun Rifle Cabinet",
  "photos": [
    {
      "height": 1920,
      "url": "https://images.offerup.com/IkQrh8bT2AlaUYskanKyof9vTyU=/1440x1920/4e06/4e06706a22034d60a9dc37e38b1d070d.jpg",
      "uuid": "4e06706a22034d60a9dc37e38b1d070d",
      "width": 1440
    }
  ],
  "post_date": "2026-12-26T21:14:00.604Z",
  "price": "0",
  "price_amount": 0,
  "quantity": 0,
  "seller": {
    "avatar_url": "https://d2fa3j67sd1nwo.cloudfront.net/images/default-avatar-small-v2.png",
    "date_joined": "2025-11-01T22:51:50Z",
    "is_autos_dealer": false,
    "is_business_account": false,
    "is_premium": false,
    "is_truyou_verified": null,
    "items_purchased": 0,
    "items_sold": 22,
    "location_name": "Woodinville, WA",
    "name": "Jessica Gross",
    "rating_average": 5,
    "rating_count": 9,
    "url": "https://offerup.com/p/166215742",
    "user_id": "166215742"
  },
  "shipping_rate": null,
  "state": "SOLD",
  "title": "Wood Gun Rifle Cabinet",
  "url": "https://offerup.com/item/detail/1401511d-1928-3dcd-90f0-bec2f95c0bb1",
  "vehicle": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `available` | Boolean flag indicating if the item is currently active (true only when state is LISTED and is_removed is false). |
| `state` | Current status of the listing, such as LISTED or SOLD. |
| `price_amount` | Numeric listing price in USD. |
| `condition_code` | Numeric code representing the physical condition of the item. |
| `location.name` | City and state where the item is located. |
| `fulfillment.local_pickup` | Boolean indicating whether the seller offers in-person local pickup. |
| `photos[].url` | Direct URL to a listing image. |
| `seller.user_id` | Unique string identifier for the seller's account. |
| `distance_miles` | Calculated distance from the provided request coordinates to the item location, or null if coordinates were omitted. |
| `category.id` | Hierarchical category identifier corresponding to OfferUp's category taxonomy. |

### Notes

- You can identify the target listing by providing either `listing_id` (a standard UUID), `item_id` (numeric), or a complete OfferUp item `url`.
- Provide both `latitude` and `longitude` in the request body to populate the `distance_miles` field.
- You can take `seller.user_id` to fetch the seller's full profile via [offerup/seller](seller.md) or browse their catalog via [offerup/seller-listings](seller-listings.md).
- Data comes from OfferUp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/offerup/listing.json`](../../../catalog/models/offerup/listing.json) · Store page: https://www.sandbase.ai/model/offerup/listing
