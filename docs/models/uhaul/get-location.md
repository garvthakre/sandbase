# U-Haul Location Details API: pricing, parameters and code examples

`uhaul/get-location` · data API · U-Haul · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-haul.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=uhaul%2Fget-location#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an `entity_id` from `list_locations` (or a pasted uhaul.com/Locations/.../{id}/ URL) and need the location's profile.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=uhaul%2Fget-location#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=uhaul%2Fget-location#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "uhaul/get-location", "entity_id": "002131"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('uhaul/get-location', {'entity_id': '002131'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("uhaul/get-location", {
  "entity_id": "002131"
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
	result, err := c.Run(ctx, "uhaul/get-location", sandbase.Params{
		"entity_id": "002131",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/uhaul/get-location` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `entity_id` | string | yes | Numeric U-Haul location id, padded (`002131`) or not (`2131`). Pattern: ^[0-9]{1,9}$.  |

## Details

This endpoint returns the profile and operational details for a specific U-Haul rental location, including its physical address, coordinates, hours of operation, customer rating, and advertised in-town base rates. It requires a numeric `entity_id` identifying the facility.

### Use cases

- Displaying facility addresses, phone numbers, and daily hours on a local services directory.
- Plotting equipment pickup locations on a map using exact latitude and longitude coordinates.
- Extracting advertised starting rates for different truck and van model codes at a target dealer.
- Evaluating customer satisfaction metrics by inspecting location review scores and counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/uhaul/get-location" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"entity_id": "002131"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entity_id` | string | Yes | Numeric U-Haul location id, padded (`002131`) or not (`2131`). Pattern: ^[0-9]{1,9}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "city": "Phoenix",
    "country": "US",
    "postal_code": "85043",
    "region": "AZ",
    "street": "6403 W Van Buren St"
  },
  "currencies_accepted": "USD",
  "dealer_type": "U-Haul Neighborhood Dealer",
  "departments": [
    {
      "name": "U-Haul: Moving Truck Rental in Phoenix, AZ at Westside Rentals Inc",
      "url": "https://www.uhaul.com/Locations/Truck-Rentals-near-Phoenix-AZ-85043/002131/"
    }
  ],
  "description": "Reserve a moving truck rental, cargo van or pickup truck in Phoenix, AZ. Your truck rental reservation is guaranteed on all rental trucks. Rent a moving truc...",
  "entity_id": "002131",
  "google_maps_url": "https://maps.google.com/maps?cid=16864758874241064044",
  "in_town_base_rates": [
    {
      "availability": "https://schema.org/InStock",
      "body_type": "Pickup Truck",
      "currency": "USD",
      "model_code": "BP",
      "name": "Pickup Truck Rental",
      "offer_url": "https://www.uhaul.com/Locations/Truck-Rentals-near-Phoenix-AZ-85043/002131/",
      "price": 19.95,
      "price_valid_until": "2027-10-05",
      "url": "https://www.uhaul.com/Truck-Rentals/Pickup-Truck/"
    }
  ],
  "latitude": 33.45144615,
  "longitude": -112.19734428,
  "name": "Westside Rentals Inc",
  "observed_at_ms": 1798473231667,
  "opening_hours": [
    "Mon - Fri: 9 am - 4 pm"
  ],
  "payment_accepted": [
    "Cash"
  ],
  "photo_url": "https://www.uhaul.com/Locations/GetPhoto.ashx?id=1066714&size=5",
  "rating": {
    "count": 171,
    "value": 3
  },
  "reviews_url": "https://www.uhaul.com/Locations/Customer-reviews-for-location/002131/",
  "source_url": "https://www.uhaul.com/Locations/Truck-Rentals-near-Phoenix-AZ-85043/002131/",
  "telephone": "+16239361029",
  "url": "https://www.uhaul.com/Locations/Truck-Rentals-near-Phoenix-AZ-85043/002131/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dealer_type` | The classification of the rental location, such as an independent neighborhood dealer or moving center. |
| `address.street` | The street address of the physical facility. |
| `latitude` | The geographic latitude coordinate in decimal degrees. |
| `longitude` | The geographic longitude coordinate in decimal degrees. |
| `opening_hours[]` | A string describing business hours for specific days of the week. |
| `in_town_base_rates[].model_code` | The short code representing the vehicle type, such as 'BP' or 'TM'. |
| `in_town_base_rates[].price` | The advertised starting rental base rate for the vehicle model. |
| `rating.value` | The aggregate average customer rating score. |
| `rating.count` | The total count of customer reviews submitted for this facility. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the location profile was captured. |

### Notes

- The `entity_id` parameter accepts a string of 1 to 9 digits and supports both zero-padded values (such as `002131`) and non-padded values.
- If you do not have an `entity_id`, search for nearby facilities using [uhaul/suggest-locations](suggest-locations.md).
- To access detailed user feedback and full comment text for a location, use [uhaul/get-location-reviews](get-location-reviews.md).
- Data comes from U-Haul and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/uhaul/get-location.json`](../../../catalog/models/uhaul/get-location.json) · Store page: https://www.sandbase.ai/model/uhaul/get-location
