# Alaska Airlines Fare Search API: pricing, parameters and code examples

`alaskaair/fare-search` · data API · Alaska Airlines · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alaska-airlines.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alaskaair%2Ffare-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare prices or points for a city pair and date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Ffare-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Ffare-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alaskaair/fare-search", "destination": "LAX", "origin": "SEA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alaskaair/fare-search', {'destination': 'LAX', 'origin': 'SEA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alaskaair/fare-search", {
  "destination": "LAX",
  "origin": "SEA"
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
	result, err := c.Run(ctx, "alaskaair/fare-search", sandbase.Params{
		"destination": "LAX",
		"origin": "SEA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alaskaair/fare-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `award` | boolean |  | true to price in Atmos Rewards points (`ShoppingMethod=onlineaward`).  |
| `limit` | number |  | Maximum itineraries, in the site's order.  |
| `adults` | number |  | Adults.  |
| `origin` | string | yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$.  |
| `children` | number |  | Seated children (2-17).  |
| `depart_date` | string |  | Departure date, YYYY-MM-DD. Defaults to 30 days from today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `destination` | string | yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$.  |
| `return_date` | string |  | Set for a round trip; omit or null for one way. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns available flight itineraries and bookable fares for the outbound portion of one-way or round-trip journeys. Requests require 3-letter IATA airport codes for origin and destination, with options for departure dates, passenger counts, and loyalty points pricing. Results include segment-level flight details, on-time performance metrics, and pricing across all available fare classes.

### Use cases

- Compare cash and Atmos Rewards points pricing across fare classes for a specific city pair and date.
- Track remaining seat inventory for specific booking codes and cabins.
- Retrieve operational flight details such as aircraft types, layover durations, and historical on-time percentages.
- Filter itineraries by refundability and fare class restrictions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alaskaair/fare-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"destination": "LAX", "origin": "SEA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `adults` | number | No | Adults. |
| `award` | boolean | No | true to price in Atmos Rewards points (`ShoppingMethod=onlineaward`). |
| `children` | number | No | Seated children (2-17). |
| `depart_date` | string | No | Departure date, YYYY-MM-DD. Defaults to 30 days from today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `destination` | string | Yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$. |
| `limit` | number | No | Maximum itineraries, in the site's order. |
| `origin` | string | Yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$. |
| `return_date` | string | No | Set for a round trip; omit or null for one way. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adults": 1,
  "advisories": [],
  "award": false,
  "children": 0,
  "count": 45,
  "currency": "USD",
  "depart_date": "2027-01-27",
  "destination": "LAX",
  "fare_classes": [
    "SAVER"
  ],
  "itineraries": [
    {
      "destination": "LAX",
      "distance_miles": 1015,
      "duration_minutes": 267,
      "fares": [
        {
          "all_passengers_points": null,
          "booking_codes": [
            "I"
          ],
          "cabins": [
            "FIRST"
          ],
          "discounted": false,
          "fare_basis_codes": [
            "GH5YXUFN"
          ],
          "fare_class": "FIRST",
          "fare_family_tag": null,
          "mixed_cabin": false,
          "points": null,
          "price_usd": 348.21,
          "refundable": false,
          "seats_remaining": 5,
          "segment_fares": [
            {
              "booking_code": "I",
              "cabin": "FIRST",
              "fare_basis_code": "GH5YXUFN",
              "segment_hash": "Gw9GdqMoVOP-uJey"
            }
          ],
          "solution_id": "OKTNPlX5Q7ETglqfwHHKqA02w",
          "special_fare_types": [
            "None"
          ]
        }
      ],
      "id": 0,
      "lowest_points": null,
      "lowest_price_usd": 121.2,
      "operational_disclosures": [],
      "origin": "SEA",
      "segments": [
        {
          "aircraft": "Boeing 737-800 (Winglets) Passenger",
          "aircraft_code": "73H",
          "amenities": [
            "Entertainment on demand"
          ],
          "arrival_station": "SFO",
          "arrival_station_name": "San Francisco, CA (SFO-San Francisco Intl.)",
          "arrival_time": "2027-01-27T09:45:00-08:00",
          "cancelled_percent": 0,
          "carrier_code": "AS",
          "carrier_name": "Alaska Airlines",
          "departure_station": "SEA",
          "departure_station_name": "Seattle Area (SEA-Seattle/Tacoma Intl.)",
          "departure_time": "2027-01-27T07:30:00-08:00",
          "distance_miles": 678,
          "duration_minutes": 135,
          "flight_number": "619",
          "late_30_plus_percent": 37,
          "next_day_arrival": false,
          "on_time_percent": 62,
          "operated_by": "Operated by Alaska",
          "operating_carrier_code": null,
          "segment_hash": "Gw9GdqMoVOP-uJey",
          "stopover_minutes": 42
        }
      ],
      "stops": 1
    }
  ],
  "observed_at_ms": 1798441204236,
  "origin": "SEA",
  "return_date": null,
  "solution_set_id": "1WhnGJMVxSwHTxKM5tDsSiI",
  "source": "alaskaair.com",
  "total": 45,
  "trip_type": "one_way",
  "url": "https://www.alaskaair.com/search/results?O=SEA&D=LAX&OD=2027-01-27&A=1&RT=false&locale=en-us"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `itineraries[].duration_minutes` | Total travel time for the itinerary in minutes. |
| `itineraries[].lowest_price_usd` | Lowest available fare across all cabin classes for the itinerary, in USD. |
| `itineraries[].fares[].fare_class` | The fare tier name, such as SAVER, MAIN, PREMIUM, or FIRST. |
| `itineraries[].fares[].price_usd` | Total cost for the itinerary in USD for the requested passenger count. |
| `itineraries[].fares[].seats_remaining` | Number of available seats remaining at this specific fare level. |
| `itineraries[].fares[].refundable` | Boolean flag indicating if the fare option permits refunds. |
| `itineraries[].segments[].departure_time` | Scheduled local departure date and time in ISO 8601 format with timezone offset. |
| `itineraries[].segments[].on_time_percent` | Historical percentage of flights on this segment that arrived on time. |
| `itineraries[].segments[].stopover_minutes` | Layover duration in minutes following the flight segment, or 0 if it is the final segment. |

### Notes

- Airport codes must be 3-letter IATA identifiers (such as SEA or LAX), and dates must match the YYYY-MM-DD format.
- When return_date is provided, the response includes outbound flight options priced for the entire round trip.
- Set award to true to return pricing in Atmos Rewards points rather than USD.
- To retrieve flight timetables without pricing or seat inventory, use [alaskaair/schedule](schedule.md).
- Data comes from Alaska Airlines and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alaskaair/fare-search.json`](../../../catalog/models/alaskaair/fare-search.json) · Store page: https://www.sandbase.ai/model/alaskaair/fare-search
