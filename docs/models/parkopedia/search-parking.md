# Parkopedia parking Search Parking API: pricing, parameters and code examples

`parkopedia/search-parking` · data API · Parkopedia parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/parkopedia-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=parkopedia%2Fsearch-parking#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List the lots near a place with their operators, sizes and rates, or sweep an area for expansion research; use match_lot to confirm one specific lot.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=parkopedia%2Fsearch-parking#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=parkopedia%2Fsearch-parking#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "parkopedia/search-parking", "latitude": 41.877484, "longitude": -87.6298}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('parkopedia/search-parking', {'latitude': 41.877484, 'longitude': -87.6298})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("parkopedia/search-parking", {
  "latitude": 41.877484,
  "longitude": -87.6298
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
	result, err := c.Run(ctx, "parkopedia/search-parking", sandbase.Params{
		"latitude": 41.877484,
		"longitude": -87.6298,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/parkopedia/search-parking` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results to return, nearest first (default 25).  |
| `latitude` | number |  | Latitude (WGS84) of the place; give with longitude.  |
| `longitude` | number |  | Longitude (WGS84) of the place; give with latitude.  |
| `address_param` | string |  | US street address or place, e.g. '318 S Federal St, Chicago, IL 60604'. Parkopedia geocodes it server-side; when latitude and longitude are also given they set the search point and the address is used only for matching.  |
| `include_on_street` | boolean |  | Include on-street meters and street spaces (default false: lots and garages only).  |
| `max_distance_meters` | number |  | Search radius from the reference point (default 2000).  |

## Details

This API searches for parking lots and garages around a geographic coordinate or a geocoded US street address. Results are sorted by straight-line distance from the search origin and filtered by a maximum radius in meters. Each match provides operator details, capacity, operating schedules, and static pricing tables.

### Use cases

- Locate available off-street parking garages within walking distance of a specific venue or destination.
- Compare hourly, daily maximum, and early bird parking rates across nearby competing operators.
- Analyze parking capacity and pricing structures across an area for commercial real estate research.
- Identify parking facilities that support specific amenities such as electric vehicle charging or valet service.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/parkopedia/search-parking" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latitude": 41.877484, "longitude": -87.6298}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | US street address or place, e.g. '318 S Federal St, Chicago, IL 60604'. Parkopedia geocodes it server-side; when latitude and longitude are also given they set the search point and the address is used only for matching. |
| `include_on_street` | boolean | No | Include on-street meters and street spaces (default false: lots and garages only). |
| `latitude` | number | No | Latitude (WGS84) of the place; give with longitude. |
| `limit` | number | No | Results to return, nearest first (default 25). |
| `longitude` | number | No | Longitude (WGS84) of the place; give with latitude. |
| `max_distance_meters` | number | No | Search radius from the reference point (default 2000). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798476597084,
  "rates_note": "Rates are Parkopedia's published static tariffs in the stated currency units (not minor units), per rate table: eligibility DEFAULT is the public rate; other...",
  "reference_point": {
    "geocoded_query": null,
    "latitude": 41.877484,
    "longitude": -87.6298,
    "source": "input"
  },
  "result_count": 25,
  "results": [
    {
      "accessible_spaces": null,
      "additional_info": "Early bird rate 4 hours minimum stay required.",
      "address": {
        "city": "Chicago",
        "country": "US",
        "lines": [
          "InterPark, LLC"
        ],
        "neighborhood": "Loop",
        "postal_code": "60604",
        "state": "IL",
        "street": "318 S Federal St"
      },
      "distance_meters": 0,
      "facility_type": "Garage",
      "features": [
        "DISABLED_SPACES"
      ],
      "hours": [
        {
          "days": [
            "MON"
          ],
          "from": "0000",
          "to": "2400"
        }
      ],
      "latitude": 41.877484,
      "longitude": -87.6298,
      "lot_id": "176308",
      "max_height_cm": 208,
      "name": "South Loop Garage",
      "operator": "InterPark, LLC",
      "operator_url": "https://www.iparkit.com/locations/south-loop-parking/purchase?start=2026-07-10T11:30:00.000Z&end=2026-07-10T12:30:00.000Z&timezone=America/Chicago",
      "parking_type": "off_street",
      "payment_method": "PAY_ON_FOOT",
      "payment_types": [
        "CARDS"
      ],
      "phone": "+1 312-935-2894",
      "rate_tables": [
        {
          "active_times": [
            {
              "days": [
                "MON"
              ],
              "from": "0000",
              "to": "2400"
            }
          ],
          "eligibility": "DEFAULT",
          "rates": [
            {
              "duration_minutes": 30,
              "label": "30 Mins",
              "price": 7,
              "type": "DURATION",
              "value": "PT30M"
            }
          ]
        }
      ],
      "rates": {
        "currency": "USD",
        "daily_max": 67,
        "daily_max_basis": "24_hour_rate",
        "early_bird": 19,
        "hourly": 45
      },
      "restrictions": [],
      "spaces": 801,
      "time_zone": "America/Chicago",
      "url": "https://en.parkopedia.com/parking/garage/south_loop_garage/60604/chicago/"
    }
  ],
  "search": {
    "address": null,
    "include_on_street": false,
    "latitude": 41.877484,
    "limit": 25,
    "longitude": -87.6298,
    "max_distance_meters": 2000
  },
  "source_url": "https://en.parkopedia.com/web/locations/?location=a1b2dp3wjztfj8vc3d",
  "total_within_radius": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_within_radius` | Total count of matching parking facilities located within the specified search radius before applying the result limit. |
| `results[].lot_id` | The unique Parkopedia identifier for the parking facility. |
| `results[].distance_meters` | Straight-line distance from the reference search coordinates to the facility, measured in meters. |
| `results[].spaces` | Total vehicle capacity of the parking facility, or null if unrecorded. |
| `results[].rates.hourly` | The standard hourly parking rate expressed in the currency specified in results[].rates.currency. |
| `results[].rates.daily_max` | The maximum rate charged for a full day of parking in the lot's local currency. |
| `results[].rate_tables[].rates[].duration_minutes` | The duration threshold in minutes associated with a specific tier in the facility's rate schedule. |
| `results[].hours[].days[]` | Three-letter day codes (e.g., 'MON', 'TUE') indicating when the listed opening and closing times apply. |
| `results[].max_height_cm` | Maximum vehicle clearance height allowed at the facility entrance, measured in centimeters. |

### Notes

- Coordinates must be provided as paired 'latitude' and 'longitude' in WGS84 decimal degrees; if both coordinates and 'address_param' are supplied, coordinates take precedence for positioning.
- Results default to off-street facilities (lots and garages) within 2,000 meters; set 'include_on_street' to true to include metered street spaces.
- To verify or locate a single facility by precise details instead of a broad radius search, use the [match-lot](match-lot.md) API.
- Data comes from Parkopedia parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/parkopedia/search-parking.json`](../../../catalog/models/parkopedia/search-parking.json) · Store page: https://www.sandbase.ai/model/parkopedia/search-parking
