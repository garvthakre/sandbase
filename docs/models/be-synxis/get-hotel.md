# SynXis booking engine (be.synxis.com) Get Hotel API: pricing, parameters and code examples

`be-synxis/get-hotel` · data API · SynXis booking engine (be.synxis.com) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/synxis-booking-engine-be-synxis-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=be-synxis%2Fget-hotel#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Property facts for a hotel id found in a booking URL or in list_chain_hotels.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=be-synxis%2Fget-hotel#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=be-synxis%2Fget-hotel#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "be-synxis/get-hotel", "chain_id": "5154", "hotel_id": "45755"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('be-synxis/get-hotel', {'chain_id': '5154', 'hotel_id': '45755'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("be-synxis/get-hotel", {
  "chain_id": "5154",
  "hotel_id": "45755"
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
	result, err := c.Run(ctx, "be-synxis/get-hotel", sandbase.Params{
		"chain_id": "5154",
		"hotel_id": "45755",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/be-synxis/get-hotel` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Pattern: ^[a-z]{2}-[A-Z]{2}$.  |
| `chain_id` | string | yes | Numeric SynXis chain id the hotel is sold under. Pattern: ^[0-9]{1,8}$.  |
| `hotel_id` | string | yes | Numeric SynXis hotel id. Pattern: ^[0-9]{1,8}$.  |

## Details

The SynXis Get Hotel API returns comprehensive property profile records directly from the booking engine, including address, contact information, policies, amenities, and room type specifications with images. It requires a numeric chain ID and hotel ID, with an optional locale parameter to control language formatting.

### Use cases

- Populate property landing pages with verified amenities, contact information, and coordinates.
- Display detailed room type descriptions, maximum capacities, and room image galleries to prospective guests.
- Extract cancellation policies, check-in schedules, and tax rules prior to generating reservation quotes.
- Enrich hotel identifiers discovered in SynXis booking URLs with brand and chain metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/be-synxis/get-hotel" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"chain_id": "5154", "hotel_id": "45755"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chain_id` | string | Yes | Numeric SynXis chain id the hotel is sold under. Pattern: ^[0-9]{1,8}$. |
| `hotel_id` | string | Yes | Numeric SynXis hotel id. Pattern: ^[0-9]{1,8}$. |
| `locale` | string | No | Pattern: ^[a-z]{2}-[A-Z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "city": "Santa Barbara",
    "country": "United States",
    "country_code": "US",
    "lines": [
      "524 State Street"
    ],
    "postal_code": "93101"
  },
  "amenities": {
    "facilities": "Please contact Hotel for Facilities information.\r\n\r\nFACILITIES\r\nRooms: 45\r\nRestaurants: 2\r\nFloors: 3 \r\nYear Built: 1925\r\nAir Conditioning\r\nMeets Local, State...",
    "recreation": "Please contact Hotel for Recreation information.\r\n\r\nOFF SITE - Boating - Children Activities - Dancing - Fine dining - Fishing - Golf - Museum/gallery viewin...",
    "room_amenities": "Please contact Hotel for Room Amenities information.",
    "services": "Please contact Hotel for Services information."
  },
  "area_info": {
    "attractions": "SBA - Santa Barbara Municipal Airport - 11.0miles - E\r\nLAX - Los Angeles International Airport - 98.0miles - NW\r\nElings Park - 3.0miles - SW\r\nSanta Barbara G...",
    "locations": "Santa Barbara N 0 MI"
  },
  "booking_url": "https://be.synxis.com/?chain=5154&hotel=45755&level=hotel&locale=en-US",
  "brands": [
    {
      "code": "MARRIOTT",
      "id": "32500",
      "name": "Marriott Int."
    }
  ],
  "chain": {
    "code": "DESIGN",
    "id": "5154",
    "name": "Design Hotels Inc."
  },
  "chain_id": "5154",
  "check_in_check_out": "Check-In: 16:00\r\nCheck-Out: 11:00\r\nThe full stay will be charged as per reservation confirmation for any early check out.",
  "code": "SBASBA",
  "contact": {
    "email": "hello@drifthotels.co",
    "phones": [
      {
        "number": "1-805-334-8661",
        "type": "Voice1"
      }
    ],
    "website": "www.drifthotels.co/santabarbara"
  },
  "currency": {
    "code": "USD",
    "name": "US Dollars",
    "symbol": "$"
  },
  "description": "Drift Santa Barbara is a member of Design Hotels",
  "detail": "Property Classification: Luxury \r\nProperty Type: Hotel\r\nYear Built: 1925\r\nYear Renovated: 2023\r\nLocation: City Centre\r\nDistrict: Downtown\r\nTotal Number of Ro...",
  "dining": {
    "meal_plans": "No Meal Plan offered. All Rates Include Room Only.",
    "offsite": "Room Service not available.",
    "onsite": "Room Service not available."
  },
  "general_facilities": [
    {
      "name": "Elevators",
      "value": "True"
    }
  ],
  "hotel_id": "45755",
  "images": [
    "https://controlcenter-p1.synxis.com/hotel/45755/Images/Banner/banner-image_drift_santab_v1.jpg"
  ],
  "languages": [
    "en-US"
  ],
  "latitude": 34.417365,
  "longitude": -119.696223,
  "name": "Drift Santa Barbara",
  "observed_at_ms": 1798441486214,
  "payment_types": [
    {
      "code": "AX",
      "name": "American Express"
    }
  ],
  "policies": {
    "cancel": "Reservations canceled seven or more days prior to arrival are refundable.  Cancellations within 7 days are non refundable. Exceptions may apply - please see ...",
    "check_in": "16:00 PM",
    "check_out": "11:00 AM",
    "commission_percentage": 10,
    "deposit": "50pct due at time of booking. Remaining 50pct due seven days prior to arrival.  Reservations within seven days of arrival pay 100pct at time of booking.",
    "extra_charges": "Extra Adult Charge: USD0\r\nRollaway Adult Charge: USD0\r\nExtra Child Charge: USD0\r\nRollaway Child Charge: USD0\r\nCribs: USD0\r\nSubject to availability",
    "family": "The hotel does not offer a family plan",
    "group": "Full buyouts available. Please contact the property directly.",
    "guarantee": "50% deposit due at time of booking. Charged to CC provided on booking.",
    "no_show": "Reservations canceled 7 or more days prior to arrival are refundable. Cancellations within 7 days are non-refundable. No-Show fee: Full stay including tax.",
    "pet": "No Pets allowed",
    "taxes": "12% Occupancy Tax will be added per room per night on the rate displayed\r\n2% Tourism Business Improvement Fee will be added per room per night on the rate di..."
  },
  "room_types": [
    {
      "category_code": "ROOMS",
      "code": "KSOF",
      "description": "Simple and minimal yet cozy and intimate — a charming downtown hideaway.<br><br>",
      "detailed_description": "Located in the heart of downtown on lively State Street, our ground-floor rooms (129–162 sq. ft.) offer a cozy retreat with a skylight, queen-sized bed, stre...",
      "features": [
        "Telephone"
      ],
      "guest_limit": 2,
      "images": [
        "https://controlcenter-p1.synxis.com/hotel/45755/Images/Room/ground-level-cozy-be-05.jpg"
      ],
      "name": "Ground Level Cozy",
      "size": {
        "max": 162,
        "min": 129,
        "units": "SquareFeet"
      },
      "views": [
        "Limited view"
      ]
    }
  ],
  "status": "Open",
  "travel": {
    "directions": "From SBA - Santa Barbara Municipal Airport to the hotel by car\r\n- Distance: 11 miles - East\r\n- Get on US 101 S in Goleta from CA-217 E Ward Memorial Blvd.\r\n-...",
    "parking": "Off-Site Parking: for a fee",
    "transportation": "Transportations at SBA - Santa Barbara Municipal Airport\r\n\r\nCar Rental\r\n- Alamo\r\n- Avis\r\n- Budget\r\n- Dollar\r\n- Enterprise\r\n- Hertz\r\n- National\r\n- Thrifty\r\n\r\n..."
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chain_id` | The numeric identifier representing the hotel chain within the SynXis system. |
| `hotel_id` | The numeric identifier representing the specific property within the SynXis system. |
| `address.postal_code` | The postal or ZIP code where the hotel property is physically located. |
| `latitude` | The latitude coordinate of the property location in decimal degrees. |
| `longitude` | The longitude coordinate of the property location in decimal degrees. |
| `policies.check_in` | The scheduled check-in time for guests on arrival day. |
| `policies.commission_percentage` | The percentage commission paid on eligible bookings. |
| `room_types[].code` | The unique short alphanumeric code identifying the room type category. |
| `room_types[].guest_limit` | The maximum number of guests permitted in the specified room type. |
| `room_types[].size.units` | The unit of measurement used for the room floor area, such as SquareFeet. |

### Notes

- The chain_id and hotel_id parameters both accept numeric strings containing up to 8 digits.
- The optional locale parameter expects standard language-country format matching the pattern ^[a-z]{2}-[A-Z]{2}$ (for example, en-US).
- Hotel and chain identifiers can be discovered across an entire portfolio using [be-synxis/list-chain-hotels](list-chain-hotels.md).
- Room rates and booking dates are not included in this endpoint; check room inventory using [be-synxis/get-availability](get-availability.md).
- Data comes from SynXis booking engine (be.synxis.com) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/be-synxis/get-hotel.json`](../../../catalog/models/be-synxis/get-hotel.json) · Store page: https://www.sandbase.ai/model/be-synxis/get-hotel
