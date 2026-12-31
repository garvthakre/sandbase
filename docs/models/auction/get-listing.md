# Auction.com Listing Details API: pricing, parameters and code examples

`auction/get-listing` · data API · Auction.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auction-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=auction%2Fget-listing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full detail for a listing found through search_listings or a pasted auction.com/details URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=auction%2Fget-listing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=auction%2Fget-listing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "auction/get-listing", "listing_id": "2204557"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('auction/get-listing', {'listing_id': '2204557'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("auction/get-listing", {
  "listing_id": "2204557"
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
	result, err := c.Run(ctx, "auction/get-listing", sandbase.Params{
		"listing_id": "2204557",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/auction/get-listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An auction.com /details/{slug}-{listing_id} URL.  |
| `listing_id` | string |  | Auction.com listing id, the trailing number of a /details/ URL (for example 2204557). Pattern: ^[0-9]{1,12}$.  |

## Details

The Auction.com Get Listing API returns comprehensive details for a single property listing, including physical characteristics, auction timelines, bidding history, photos, and valuation estimates. Requests require either a numeric listing ID or the complete Auction.com listing URL.

### Use cases

- Retrieve complete property specifications and historical bid counts for an asset found via [auction/search-listings](search-listings.md).
- Monitor auction outcomes, reserve status, and the highest recorded bid for a scheduled online auction event.
- Display property image galleries and geographic coordinates on real estate investment dashboards.
- Verify occupancy status, interior access permissions, and asset classification for due diligence workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/auction/get-listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": "2204557"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | string | No | Auction.com listing id, the trailing number of a /details/ URL (for example 2204557). Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | An auction.com /details/{slug}-{listing_id} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "city": "Harlem",
    "county": "COLUMBIA",
    "lines": [
      "360 N Bell St"
    ],
    "postal_code": "30814",
    "state": "GA",
    "street": "360 N BELL ST"
  },
  "asset_type": "BANK_OWNED",
  "auction": {
    "auction_date": "2026-10-12",
    "end_date": "2026-10-12T14:19:00Z",
    "is_online": true,
    "start_date": "2026-10-10T12:00:00Z",
    "starting_bid": 85000,
    "visible_start_date": "2026-10-10T12:00:00Z"
  },
  "bathrooms": 2,
  "bedrooms": 5,
  "broker_commission": null,
  "buyer_premium_available": false,
  "coordinates": {
    "lat": 33.4190005,
    "lon": -82.3148877
  },
  "country": "US",
  "currency": "USD",
  "event_code": "O-1626",
  "financing_available": null,
  "interior_access_allowed": false,
  "is_published": true,
  "is_reserve_price_available": true,
  "is_searchable": false,
  "listing_id": "2204557",
  "listing_status": "NO_SALE",
  "listing_status_group": "SOLD",
  "listing_status_label": "Coming Soon",
  "lot_size_acres": 0.67,
  "marketing_tags": [
    "VACA"
  ],
  "observed_at_ms": 1798477302218,
  "occupancy_status": "VACANT",
  "online_auction": {
    "bid_count": 9,
    "current_highest_bid": {
      "amount": 197500,
      "type": "SELLER",
      "updated_date": "2026-10-12T14:17:03.056574Z"
    },
    "current_increment_amount": 2500,
    "initial_end_date": "2026-10-12T14:19:00Z",
    "online_segment_id": "1199014",
    "reserve_status": "RESERVE_NOT_MET",
    "segment_status": "ENDED",
    "segment_type": "ENGLISH",
    "start_date": "2026-10-10T12:00:00Z",
    "starting_bid_amount": 85000,
    "winning_bid_amount": null
  },
  "open_houses": [],
  "photos": [
    "https://adc-tenbox-prod.imgix.net/resi/propertyImages/1382778/4644047ord00817878_1.v1.jpeg?auto=compress,format"
  ],
  "primary_photo": "https://adc-tenbox-prod.imgix.net/resi/propertyImages/1382778/4644047ord00817878_1.v1.jpeg?auto=compress,format",
  "product_type": "DAY_1_REO",
  "property_id": "1382778",
  "remarks": {
    "additional_seller_terms": "",
    "legal_description": null,
    "mls_comment": null,
    "special_notes": null
  },
  "square_footage": 3296,
  "structure_type": "SINGLE_FAMILY_HOME",
  "structure_type_group": "SINGLE_FAMILY",
  "trustee_reference_id": null,
  "trustee_sale": false,
  "trustee_sale_number": null,
  "url": "https://www.auction.com/details/360-n-bell-st-harlem-ga-2204557",
  "urn": "adc:listing:2204557",
  "valuation": 344494
}
```

### Response fields

| Field | Meaning |
|---|---|
| `listing_id` | The unique numerical identifier for the Auction.com listing. |
| `address.lines[]` | Formatted street address lines including city, state, postal code, and county. |
| `coordinates.lat` | Latitude coordinate of the property location in decimal degrees. |
| `auction.starting_bid` | The opening bid amount for the auction in the listing's local currency. |
| `online_auction.reserve_status` | Indicates whether bidding met the seller's minimum reserve price, such as RESERVE_NOT_MET. |
| `online_auction.current_highest_bid.amount` | The monetary value of the leading bid submitted during the online auction segment. |
| `photos[]` | Array of direct image URLs showing exterior and interior views of the property. |
| `valuation` | The estimated market value of the property in standard currency units. |
| `square_footage` | Total interior area of the structure expressed in square feet. |
| `occupancy_status` | The physical occupancy state of the property, such as VACANT. |

### Notes

- You must provide either `listing_id` (a 1 to 12 digit string) or a canonical `url` to fetch listing data.
- Fields such as `venue`, `open_houses`, and trustee identifiers will return empty arrays or `null` if the property is sold strictly via an online auction format.
- To look up auction progression independently of full listing data, refer to [auction/get-auction-status](get-auction-status.md).
- Data comes from Auction.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/auction/get-listing.json`](../../../catalog/models/auction/get-listing.json) · Store page: https://www.sandbase.ai/model/auction/get-listing
