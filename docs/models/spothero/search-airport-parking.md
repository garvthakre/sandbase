# SpotHero parking Search Airport Parking API: pricing, parameters and code examples

`spothero/search-airport-parking` · data API · SpotHero parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spothero-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spothero%2Fsearch-airport-parking#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare off-airport and on-airport parking prices for a trip; airports and their codes come from `airports`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fsearch-airport-parking#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fsearch-airport-parking#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spothero/search-airport-parking", "ends": "2027-01-18T10:00", "iata": "ORD", "starts": "2027-01-15T10:00"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spothero/search-airport-parking', {'ends': '2027-01-18T10:00', 'iata': 'ORD', 'starts': '2027-01-15T10:00'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spothero/search-airport-parking", {
  "ends": "2027-01-18T10:00",
  "iata": "ORD",
  "starts": "2027-01-15T10:00"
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
	result, err := c.Run(ctx, "spothero/search-airport-parking", sandbase.Params{
		"ends": "2027-01-18T10:00",
		"iata": "ORD",
		"starts": "2027-01-15T10:00",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spothero/search-airport-parking` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ends` | string |  | Local wall-clock time at the parking location, `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, no offset (SpotHero interprets it in the facility's time zone). Pattern:…  |
| `iata` | string |  | Airport IATA code, e.g. ORD, LAX, YYZ. Pattern: ^[A-Za-z]{3}$.  |
| `cursor` | string |  | `next_cursor` from a previous page of this function. When given, the other search inputs must be omitted.  |
| `starts` | string |  | Local wall-clock time at the parking location, `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, no offset (SpotHero interprets it in the facility's time zone). Pattern:…  |
| `oversize` | boolean |  | Oversize.  |
| `page_size` | number |  | Results per page (default 10, at most 25).  |
| `show_unavailable` | boolean |  | Include facilities that cannot be booked for the window (sold out, blacked out), with their `unavailable_reasons` (default false).  |

## Details

Returns airport parking facilities near a specified airport along with pricing quotes, availability, and facility metadata for a drop-off and pick-up window. Searches require an airport IATA code and ISO 8601 start and end timestamps in the facility's local time zone. Each result provides itemized fees, distance from the airport, operator details, and booking restrictions.

### Use cases

- Compare off-airport and hotel parking rates against terminal lots for upcoming travel itineraries.
- Display parking availability and shuttle amenity options for a specific departure and arrival time window.
- Filter for accessible or self-park options close to an airport terminal using linear distance measurements.
- Audit all potential parking inventory at an airport by querying unavailable facilities and their lockout reasons.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spothero/search-airport-parking" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ends": "2027-01-18T10:00", "iata": "ORD", "starts": "2027-01-15T10:00"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from a previous page of this function. When given, the other search inputs must be omitted. |
| `ends` | string | No | Local wall-clock time at the parking location, `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, no offset (SpotHero interprets it in the facility's time zone). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}(:[0-9]{2})?$. |
| `iata` | string | No | Airport IATA code, e.g. ORD, LAX, YYZ. Pattern: ^[A-Za-z]{3}$. |
| `oversize` | boolean | No | Oversize. |
| `page_size` | number | No | Results per page (default 10, at most 25). |
| `show_unavailable` | boolean | No | Include facilities that cannot be booked for the window (sold out, blacked out), with their `unavailable_reasons` (default false). |
| `starts` | string | No | Local wall-clock time at the parking location, `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, no offset (SpotHero interprets it in the facility's time zone). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}(:[0-9]{2})?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "airport": {
    "code": "ORD",
    "latitude": 41.97671486983269,
    "longitude": -87.8842329447998,
    "name": "O'Hare International Airport",
    "short_name": "O'Hare"
  },
  "next_cursor": "https://api.spothero.com/v2/search/airport?after=686&oversize=false&show_unavailable=false&page_size=10&iata=ORD&starts=2027-01-15T10:00:00&ends=2027-01-18T1...",
  "observed_at_ms": 1798476575744,
  "pricing_note": "Prices are in the currency's minor unit (cents). total_price is what SpotHero charges for the priced window, including its service fee item; advertised_price...",
  "result_count": 10,
  "results": [
    {
      "address": {
        "city": "Rosemont",
        "country": "US",
        "latitude": 41.9776028,
        "longitude": -87.864367,
        "postal_code": "60018",
        "state": "IL",
        "street": "5440 North River Road",
        "time_zone": "America/Chicago"
      },
      "availability": {
        "available": true,
        "available_spaces": 62,
        "unavailable_reasons": []
      },
      "cancellation": {
        "allowed_by_customer": true,
        "minutes_before_start": 0
      },
      "distance": {
        "linear_meters": 1645.1579604858755,
        "walking_meters": null,
        "walking_seconds": null
      },
      "facility_id": "3609",
      "facility_type": "lot",
      "hours_of_operation": {
        "always_open": true,
        "text": [
          "This facility is open 24/7."
        ]
      },
      "images": [
        "https://res.cloudinary.com/spothero/image/upload/w_4000,h_1868,q_50,x_2000,y_934,c_fill,g_xy_center,f_auto/c_scale,fl_relative,g_south_east,l_logos:spothero_..."
      ],
      "operator": "F and F Realty Parking",
      "quotes": [
        {
          "advertised_price": {
            "amount_minor": 1165,
            "currency": "USD"
          },
          "airport": {
            "lowest_daily_rate": {
              "amount_minor": 0,
              "currency": "USD"
            },
            "tag": "Best Value"
          },
          "amenities": [
            {
              "name": "Self Park",
              "type": "self_park"
            }
          ],
          "ends": "2027-01-18T10:00:00-06:00",
          "items": [
            {
              "label": "$11.65 x 3 days",
              "price": {
                "amount_minor": 3497,
                "currency": "USD"
              },
              "type": "rental"
            }
          ],
          "monthly": null,
          "parking_pass": {
            "name": "Self Park / See Attendant",
            "type": "self_park_see_attendant"
          },
          "quote_valid_until": "2027-01-18T10:00:00-06:00",
          "rate_id": "1100166372",
          "rate_kind": "airport",
          "rate_type": null,
          "redemption_type": "self",
          "starts": "2027-01-15T10:00:00-06:00",
          "title": "Best Value",
          "total_price": {
            "amount_minor": 4307,
            "currency": "USD"
          }
        }
      ],
      "rating": {
        "average": 4.7,
        "count": 1212
      },
      "requirements": {
        "license_plate": false,
        "phone_number": true,
        "printout": false
      },
      "restrictions": [
        "Due to size constraints, this location is unable to accommodate passenger vans and large SUVs (Suburban, Escalade, etc)."
      ],
      "slug": "5440-n-e-river-rd",
      "spot_url": "https://spothero.com/search?kind=airport&id=ord&airport=true&starts=2027-01-15T10:00&ends=2027-01-18T10:00&view=dl&spot-id=3609",
      "status": "on_sales_allowed",
      "title": "Crowne Plaza O'Hare - Uncovered Self Park",
      "vehicle_limits": {
        "clearance_inches": 76,
        "max_height_inches": 76,
        "max_length_inches": 230,
        "max_width_inches": 84
      }
    }
  ],
  "search": {
    "ends": "2027-01-18T10:00:00",
    "iata": "ORD",
    "kind": "airport",
    "oversize": false,
    "page_size": 10,
    "show_unavailable": false,
    "starts": "2027-01-15T10:00:00"
  },
  "source_url": "https://api.spothero.com/v2/search/airport?iata=ORD&starts=2027-01-15T10%3A00%3A00&ends=2027-01-18T10%3A00%3A00&oversize=false&show_unavailable=false&page_si..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `airport.code` | The 3-letter IATA code corresponding to the requested airport. |
| `results[].facility_id` | Unique string identifier for the parking facility. |
| `results[].distance.linear_meters` | Straight-line distance from the airport coordinates to the parking facility, measured in meters. |
| `results[].availability.available_spaces` | Number of reservable parking spots remaining for the given time window. |
| `results[].quotes[].total_price.amount_minor` | Total cost for the stay including rental rates, facility fees, and service fees, in the currency's minor unit (cents). |
| `results[].quotes[].advertised_price.amount_minor` | Headline daily parking rate charged by the facility, formatted in minor currency units (cents). |
| `results[].quotes[].items[].type` | Classification of the line-item charge, such as rental, reservation_fee, or blanket_fee. |
| `results[].rating.average` | Average customer review score for the parking facility on a 5-point scale. |
| `results[].vehicle_limits.max_height_inches` | Maximum allowable vehicle clearance height in inches. |

### Notes

- IATA codes can be discovered using [spothero/airports](airports.md); passing an invalid code returns a not_found error.
- The `starts` and `ends` timestamps must use the `YYYY-MM-DDTHH:mm` format without a UTC offset, as they are interpreted in the parking facility's local time zone.
- Results omit sold-out or blacked-out locations by default unless `show_unavailable` is set to `true`.
- Pagination is handled using `cursor`; when providing a cursor token to fetch the next page, all other search parameters must be omitted.
- Data comes from SpotHero parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spothero/search-airport-parking.json`](../../../catalog/models/spothero/search-airport-parking.json) · Store page: https://www.sandbase.ai/model/spothero/search-airport-parking
