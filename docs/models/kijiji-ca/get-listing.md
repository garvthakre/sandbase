# Kijiji Canada Listing Details API: pricing, parameters and code examples

`kijiji-ca/get-listing` · data API · Kijiji Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kijiji-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kijiji-ca%2Fget-listing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Verify availability or read the details of a listing found through search_listings, get_similar_listings or get_seller_listings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kijiji-ca%2Fget-listing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kijiji-ca%2Fget-listing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kijiji-ca/get-listing", "listing_id": "1724548750"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kijiji-ca/get-listing', {'listing_id': '1724548750'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kijiji-ca/get-listing", {
  "listing_id": "1724548750"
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
	result, err := c.Run(ctx, "kijiji-ca/get-listing", sandbase.Params{
		"listing_id": "1724548750",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kijiji-ca/get-listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A Kijiji listing page URL (https://www.kijiji.ca/v-.../<id>).  |
| `listing_id` | string |  | Numeric listing id, the last path segment of a /v-... URL. Pattern: ^[0-9]{1,12}$.  |
| `include_mileage_analysis` | boolean |  | Also fetch Kijiji's mileage benchmark for the vehicle (one extra request).  |

## Details

This API retrieves full details for a single Kijiji Canada listing across any category, including vehicles, real estate, and general merchandise. It accepts either a numeric listing ID or the full listing URL, with an optional flag to fetch vehicle mileage benchmark analysis. The response provides ad status, detailed attributes, pricing metadata, seller contact details, and view metrics.

### Use cases

- Verify whether a specific listing found in search results is still active or has expired.
- Retrieve comprehensive vehicle specifications such as mileage, VIN, transmission, and CARFAX report links.
- Extract dealer contact phone numbers, location coordinates, and full listing descriptions.
- Monitor price adjustments, view counts, and promotional badges applied to a posting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kijiji-ca/get-listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": "1724548750"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_mileage_analysis` | boolean | No | Also fetch Kijiji's mileage benchmark for the vehicle (one extra request). |
| `listing_id` | string | No | Numeric listing id, the last path segment of a /v-... URL. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A Kijiji listing page URL (https://www.kijiji.ca/v-.../<id>). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "activation_date": "2024-06-14T01:32:16.000Z",
  "ad_source": "ORGANIC",
  "attributes": [
    {
      "display_values": [
        "B30647"
      ],
      "label": "Stock #",
      "name": "stock",
      "values": [
        "B30647"
      ]
    }
  ],
  "carfax_url": "https://vhr.carfax.ca/?id=+c5Mjf6aUeAFXlOzwpBWq9EVXEpo6mvr",
  "category_id": 174,
  "country": "CA",
  "currency": "CAD",
  "description": "WAS: $27900 NOW: $24900 plus taxes and licensing feesIf you're looking for a versatile work truck that's built to handle demanding jobs, this 2007 Ford F-350...",
  "end_date": null,
  "flags": {
    "category_specific_badge": false,
    "financing_available": false,
    "from_autos_dealer": true,
    "from_dealer": true,
    "highlight": false,
    "price_drop": false,
    "showcase": true,
    "top_ad": false
  },
  "id": "1724548750",
  "image_urls": [
    "https://media.kijiji.ca/api/v1/ca-prod-dealer-ads/images/42/42982fc8-110a-48e8-8e0b-dd9202938336?rule=kijijica-640-webp"
  ],
  "location": {
    "address": "6609 Sparrow Drive, Leduc, AB, T9E 7L1",
    "id": 1700203,
    "latitude": 53.2897733,
    "longitude": -113.5446134,
    "name": "Edmonton"
  },
  "mileage_analysis": null,
  "observed_at_ms": 1798478584675,
  "price": {
    "amount": 24900,
    "amount_cents": 2490000,
    "average_price_cents": null,
    "currency": "CAD",
    "msrp_cents": null,
    "original_amount_cents": null,
    "rating": null,
    "surcharges": "PLUS_GST",
    "type": "FIXED"
  },
  "seller": {
    "id": "COMMERCIAL_16698",
    "phone_number": "+1-XXX-XXX-XXXX",
    "type": "COMMERCIAL",
    "verified": false,
    "website_url": null
  },
  "sorting_date": "2026-12-25T01:32:16.000Z",
  "status": "ACTIVE",
  "title": "2007 Ford F-350 Chassis XL 2007 Ford F-350 XL Crew Cab – Fuel...",
  "type": "OFFER",
  "url": "https://www.kijiji.ca/v-cars-trucks/edmonton/2007-ford-f-350-chassis-xl-2007-ford-f-350-xl-crew-cab-fuel/1724548750",
  "vehicle": {
    "body_type": "othrbdytyp",
    "color": "white",
    "condition": "used",
    "doors": 4,
    "drivetrain": "other",
    "for_sale_by": "delr",
    "fuel_type": "gas",
    "make": "ford",
    "mileage_km": 164195,
    "model": "othrmdl",
    "seats": 5,
    "transmission": "manual",
    "trim": "XL",
    "vin": "1FDWW36Y77EB30647",
    "year": 2007
  },
  "views": 1580,
  "youtube_video_id": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier for the listing as a string. |
| `status` | The current state of the ad, such as ACTIVE or EXPIRED. |
| `price.amount` | The listing price in base units of the local currency (CAD). |
| `price.amount_cents` | The listing price represented in cents. |
| `location.latitude` | The geographic latitude coordinate of the listing's location in decimal degrees. |
| `flags.from_dealer` | Boolean indicator showing whether the listing was posted by a commercial dealer. |
| `vehicle.mileage_km` | The reported vehicle odometer reading measured in kilometers. |
| `vehicle.vin` | The vehicle identification number (VIN) when available for vehicle listings. |
| `carfax_url` | The direct URL to the CARFAX vehicle history report, if linked to the listing. |
| `views` | The total number of times the listing page has been viewed. |

### Notes

- Provide either `listing_id` (a numeric string matching `^[0-9]{1,12}$`) or a full listing `url`; requesting an unknown or removed ad returns a `not_found` error.
- Setting `include_mileage_analysis` to `true` performs an additional request to fetch Kijiji's comparative vehicle mileage benchmark.
- Use listing IDs discovered via [search-listings](search-listings.md) or [get-similar-listings](get-similar-listings.md) to query full listing details.
- Data comes from Kijiji Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kijiji-ca/get-listing.json`](../../../catalog/models/kijiji-ca/get-listing.json) · Store page: https://www.sandbase.ai/model/kijiji-ca/get-listing
