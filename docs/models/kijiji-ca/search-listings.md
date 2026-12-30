# Kijiji Canada Search Listings API: pricing, parameters and code examples

`kijiji-ca/search-listings` · data API · Kijiji Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kijiji-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kijiji-ca%2Fsearch-listings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for discovery; take listing ids into get_listing and seller ids into get_seller_listings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kijiji-ca%2Fsearch-listings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kijiji-ca%2Fsearch-listings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kijiji-ca/search-listings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kijiji-ca/search-listings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kijiji-ca/search-listings", {});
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
	result, err := c.Run(ctx, "kijiji-ca/search-listings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kijiji-ca/search-listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted Kijiji search results URL (https://www.kijiji.ca/b-.../c<category>l<location>?...), English or French slugs alike. The l<location> id must be a real Kijiji location (lookup_location resolves one); an unknown…  |
| `make` | string |  | Canonical make value from get_category (carmake), e.g. honda.  |
| `page` | number |  | Results page, 1-based; default 1. Continuation = next_page.  |
| `sort` | string |  | Sort order; default date_desc (newest first).  |
| `limit` | number |  | Listings per page, 1 to 40; default 20.  |
| `km_max` | number |  | Maximum odometer in kilometres.  |
| `km_min` | number |  | Minimum odometer in kilometres.  |
| `keywords` | string |  | Free-text keywords, e.g. honda civic.  |
| `year_max` | number |  | Year max.  |
| `year_min` | number |  | Year min.  |
| `body_type` | string |  | Canonical body type (carbodytype), e.g. sedan, suvcrossover.  |
| `condition` | string |  | Vehicle condition (vehicletype filter).  |
| `fuel_type` | string |  | Canonical fuel type (carfueltype), e.g. gas, diesel, electric, hybrid.  |
| `price_max` | number |  | Maximum asking price in CAD dollars.  |
| `price_min` | number |  | Minimum asking price in CAD dollars.  |
| `drivetrain` | string |  | Canonical drivetrain, e.g. fwd, awd, 4x4.  |
| `category_id` | number |  | Kijiji category id, default 174 = Cars & Trucks (27 = Cars & Vehicles). Vocabulary via get_category.  |
| `for_sale_by` | string |  | ownr = private party, delr = dealer.  |
| `location_id` | number |  | Kijiji location id: 0 = all of Canada (default), 9003 = Alberta, 1700203 = Edmonton. Resolve with lookup_location; an unknown id is an invalid_input error at /location_id.  |
| `model_param` | string |  | Canonical model value (carmodel), e.g. civic.  |
| `transmission` | string |  | Transmission.  |

## Details

This API retrieves search results from Kijiji Canada, returning organic listing cards, separated top sponsored ads, pricing, and structured vehicle details. It accepts granular parameters including category, location, vehicle specs, and price ranges, or a direct Kijiji search URL.

### Use cases

- Search for used vehicles within a specific price range and mileage limit across Canada.
- Filter listings by seller type to isolate private owners from commercial dealerships.
- Extract newly posted vehicle listings in a specific city by location identifier.
- Ingest a copied Kijiji web search URL to process structured listing data programmatically.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kijiji-ca/search-listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `body_type` | string | No | Canonical body type (carbodytype), e.g. sedan, suvcrossover. |
| `category_id` | number | No | Kijiji category id, default 174 = Cars & Trucks (27 = Cars & Vehicles). Vocabulary via get_category. |
| `condition` | string | No | Vehicle condition (vehicletype filter). |
| `drivetrain` | string | No | Canonical drivetrain, e.g. fwd, awd, 4x4. |
| `for_sale_by` | string | No | ownr = private party, delr = dealer. |
| `fuel_type` | string | No | Canonical fuel type (carfueltype), e.g. gas, diesel, electric, hybrid. |
| `keywords` | string | No | Free-text keywords, e.g. honda civic. |
| `km_max` | number | No | Maximum odometer in kilometres. |
| `km_min` | number | No | Minimum odometer in kilometres. |
| `limit` | number | No | Listings per page, 1 to 40; default 20. |
| `location_id` | number | No | Kijiji location id: 0 = all of Canada (default), 9003 = Alberta, 1700203 = Edmonton. Resolve with lookup_location; an unknown id is an invalid_input error at /location_id. |
| `make` | string | No | Canonical make value from get_category (carmake), e.g. honda. |
| `model_param` | string | No | Canonical model value (carmodel), e.g. civic. |
| `page` | number | No | Results page, 1-based; default 1. Continuation = next_page. |
| `price_max` | number | No | Maximum asking price in CAD dollars. |
| `price_min` | number | No | Minimum asking price in CAD dollars. |
| `sort` | string | No | Sort order; default date_desc (newest first). |
| `transmission` | string | No | Transmission. |
| `url` | string | No | A pasted Kijiji search results URL (https://www.kijiji.ca/b-.../c<category>l<location>?...), English or French slugs alike. The l<location> id must be a real Kijiji location (lookup_location resolves one); an unknown id is an invalid_input error at /url. Mutually exclusive with the structured filters; page and limit may accompany it. |
| `year_max` | number | No | Year max. |
| `year_min` | number | No | Year min. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "canonical_url": "https://www.kijiji.ca/b-cars-trucks/canada/c174l0",
  "count": 20,
  "country": "CA",
  "currency": "CAD",
  "limit": 20,
  "listings": [
    {
      "activation_date": "2026-12-28T16:38:23.000Z",
      "ad_source": "ORGANIC",
      "attributes": [
        {
          "name": "vehicletype",
          "values": [
            "used"
          ]
        }
      ],
      "category_id": 174,
      "description": "2010 Mazda3 Sedan Manual 6 Speed. 206,000 kms. New rear brakes and shock absorber. $2,800. Call/text: 647-277 9441 if interested.",
      "flags": {
        "category_specific_badge": false,
        "highlight": false,
        "price_drop": false,
        "showcase": false,
        "top_ad": false
      },
      "id": "1747981464",
      "image_count": 4,
      "image_urls": [
        "https://media.kijiji.ca/api/v1/ca-prod-fsbo-ads/images/fb/fb7f4990-4876-4f39-8c98-e2076bc1de8c?rule=kijijica-200-jpg"
      ],
      "location": {
        "address": "North York, ON M9M 2W1",
        "distance_km": null,
        "id": 1700273,
        "latitude": 43.75,
        "longitude": -79.54,
        "name": "North York"
      },
      "price": {
        "amount": 2800,
        "amount_cents": 280000,
        "average_price_cents": null,
        "currency": "CAD",
        "msrp_cents": null,
        "original_amount_cents": null,
        "rating": null,
        "surcharges": "NO_TAX",
        "type": "FIXED"
      },
      "seller": {
        "id": "91675553",
        "rating": 5,
        "verified": false
      },
      "sorting_date": "2026-12-28T16:38:23.000Z",
      "title": "2010 Mazda3 Manual 6 Speed",
      "url": "https://www.kijiji.ca/v-cars-trucks/city-of-toronto/2010-mazda3-manual-6-speed/1747981464",
      "vehicle": {
        "body_type": "sedan",
        "color": null,
        "condition": "used",
        "doors": null,
        "drivetrain": null,
        "for_sale_by": "ownr",
        "fuel_type": "gas",
        "make": "mazda",
        "mileage_km": 206000,
        "model": "3",
        "seats": null,
        "transmission": "manual",
        "trim": null,
        "vin": null,
        "year": 2010
      }
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798476046161,
  "offset": 0,
  "page": 1,
  "query": {
    "category": {
      "id": 174,
      "name": "Cars & Trucks",
      "parent_id": 27,
      "path": [
        {
          "id": 27,
          "name": "Cars & Vehicles"
        }
      ]
    },
    "filters": [],
    "keywords": null,
    "location": {
      "id": 0,
      "name": "Canada",
      "path": []
    },
    "sort": {
      "by": "DATE",
      "direction": "DESC",
      "label": "Most recent"
    }
  },
  "site_limit": 20,
  "top_listings": [
    {
      "activation_date": null,
      "ad_source": "TOP_AD",
      "attributes": [
        {
          "name": "vehicletype",
          "values": [
            "used"
          ]
        }
      ],
      "category_id": 174,
      "description": "One Owner, Clean CarFax Report, Excellent Condition, Fully Certified - The call of adventure awaits with this stunning 2024 Jeep Wrangler Sahara, dressed in ...",
      "flags": {
        "category_specific_badge": false,
        "highlight": false,
        "price_drop": false,
        "showcase": true,
        "top_ad": true
      },
      "id": "1744304211",
      "image_count": 25,
      "image_urls": [
        "https://media.kijiji.ca/api/v1/ca-prod-dealer-ads/images/55/550011aa-0461-4643-8178-a77cc6e123e1?rule=kijijica-200-jpg"
      ],
      "location": {
        "address": "935 Woodlawn Road West, Guelph, ON, N1K 1B7",
        "distance_km": null,
        "id": 1700242,
        "latitude": 43.5360602,
        "longitude": -80.3178288,
        "name": "Guelph"
      },
      "price": {
        "amount": 37399,
        "amount_cents": 3739900,
        "average_price_cents": null,
        "currency": "CAD",
        "msrp_cents": null,
        "original_amount_cents": null,
        "rating": "GREAT",
        "surcharges": "PLUS_TAXES",
        "type": "FIXED"
      },
      "seller": {
        "id": "COMMERCIAL_14250",
        "rating": 4.6,
        "verified": false
      },
      "sorting_date": "2026-12-27T14:22:32.000Z",
      "title": "2024 Jeep Wrangler Sahara | Sarge Green | One Owner | Clean",
      "url": "https://www.kijiji.ca/v-cars-trucks/guelph/2024-jeep-wrangler-sahara-sarge-green-one-owner-clean/1744304211",
      "vehicle": {
        "body_type": "conv",
        "color": "green",
        "condition": "used",
        "doors": 4,
        "drivetrain": "4x4",
        "for_sale_by": "delr",
        "fuel_type": "gas",
        "make": "jeep",
        "mileage_km": 45443,
        "model": "wrangler",
        "seats": 5,
        "transmission": "automatic",
        "trim": "Sahara | Sarge Green | One Owner | Clean CarFax Report | Ontario Vehicle | Fully Certified | CarPlay",
        "vin": "1C4PJXEN0RW135000",
        "year": 2024
      }
    }
  ],
  "total_count": 132813,
  "url": "https://www.kijiji.ca/b-cars-trucks/canada/c174l0?sort=dateDesc"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `listings[].id` | Unique listing identifier on Kijiji, usable with get_listing. |
| `listings[].price.amount` | Listing asking price in Canadian dollars (CAD). |
| `listings[].price.surcharges` | Tax indicator for the listing price, such as NO_TAX or PLUS_TAXES. |
| `listings[].location.id` | Kijiji location ID representing the region or city where the item is listed. |
| `listings[].seller.id` | Identifier for the seller, distinguishing individual users from commercial accounts. |
| `listings[].vehicle.mileage_km` | Vehicle odometer reading measured in kilometres. |
| `top_listings[]` | List of sponsored and promoted ads separate from organic search results. |
| `next_page` | The page number to pass in subsequent requests to retrieve the next set of listings, or null if no further pages exist. |

### Notes

- The `url` parameter accepts a full Kijiji search URL and is mutually exclusive with structured filter parameters.
- Location names can be resolved to valid `location_id` integers using [kijiji-ca/lookup-location](lookup-location.md).
- Filter values for categories, makes, models, and specifications should be retrieved via [kijiji-ca/get-category](get-category.md).
- Pagination is 1-based using `page`, with page size controlled by `limit` up to a maximum of 40.
- Data comes from Kijiji Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kijiji-ca/search-listings.json`](../../../catalog/models/kijiji-ca/search-listings.json) · Store page: https://www.sandbase.ai/model/kijiji-ca/search-listings
