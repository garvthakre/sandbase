# Parkopedia parking Match Lot API: pricing, parameters and code examples

`parkopedia/match-lot` · data API · Parkopedia parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/parkopedia-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=parkopedia%2Fmatch-lot#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Bulk hygiene or enrichment of a list of known lots (address and/or coordinate, optionally the lot name): one call per lot returns the matched lot's operator, spaces and rates, with a confidence to triage.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=parkopedia%2Fmatch-lot#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=parkopedia%2Fmatch-lot#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "parkopedia/match-lot", "address_param": "318 S Federal St, Chicago, IL 60604", "name": "South Loop Garage"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('parkopedia/match-lot', {'address_param': '318 S Federal St, Chicago, IL 60604', 'name': 'South Loop Garage'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("parkopedia/match-lot", {
  "address_param": "318 S Federal St, Chicago, IL 60604",
  "name": "South Loop Garage"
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
	result, err := c.Run(ctx, "parkopedia/match-lot", sandbase.Params{
		"address_param": "318 S Federal St, Chicago, IL 60604",
		"name": "South Loop Garage",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/parkopedia/match-lot` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Lot or facility name you hold, e.g. 'South Loop Garage' (optional; improves ranking).  |
| `latitude` | number |  | Latitude (WGS84) of the place; give with longitude.  |
| `longitude` | number |  | Longitude (WGS84) of the place; give with latitude.  |
| `address_param` | string |  | US street address or place, e.g. '318 S Federal St, Chicago, IL 60604'. Parkopedia geocodes it server-side; when latitude and longitude are also given they set the search point and the address is used only for matching.  |
| `max_distance_meters` | number |  | How far from the point a lot may be (default 150).  |

## Details

This API verifies if an off-street parking lot exists at a specified address or coordinate and returns the best-matching facility's details, operator, capacity, and rate tables. It accepts a US address string or geographic coordinates, with optional parameters for facility name and maximum search distance in meters. Results include a confidence score, match breakdown signals, and a list of alternative candidate facilities.

### Use cases

- Enriching proprietary location records with parking operator names, total space capacities, and published rate tables.
- Validating whether an address in a fleet or real estate database contains an active commercial parking structure.
- Resolving ambiguous parking facilities by comparing input facility names against nearby lot operators and identifiers.
- Triaging bulk inventory updates by filtering for records with low confidence or unmatched status for manual review.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/parkopedia/match-lot" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "318 S Federal St, Chicago, IL 60604", "name": "South Loop Garage"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | US street address or place, e.g. '318 S Federal St, Chicago, IL 60604'. Parkopedia geocodes it server-side; when latitude and longitude are also given they set the search point and the address is used only for matching. |
| `latitude` | number | No | Latitude (WGS84) of the place; give with longitude. |
| `longitude` | number | No | Longitude (WGS84) of the place; give with latitude. |
| `max_distance_meters` | number | No | How far from the point a lot may be (default 150). |
| `name` | string | No | Lot or facility name you hold, e.g. 'South Loop Garage' (optional; improves ranking). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "candidates": [
    {
      "distance_meters": 34,
      "lot_id": "176308",
      "name": "South Loop Garage",
      "operator": "InterPark, LLC",
      "score": 7.97,
      "street": "318 S Federal St"
    }
  ],
  "candidates_considered": 5,
  "confidence": "high",
  "lot": {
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
    "distance_meters": 34,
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
  },
  "match_signals": {
    "distance_meters": 34,
    "house_number": true,
    "name_similarity": 1,
    "street_name": true
  },
  "matched": true,
  "observed_at_ms": 1798476596558,
  "query": {
    "address": "318 S Federal St, Chicago, IL 60604",
    "latitude": null,
    "longitude": null,
    "max_distance_meters": 150,
    "name": "South Loop Garage"
  },
  "rates_note": "Rates are Parkopedia's published static tariffs in the stated currency units (not minor units), per rate table: eligibility DEFAULT is the public rate; other...",
  "reference_point": {
    "geocoded_query": "318 S Federal St Chicago Il 60604",
    "latitude": 41.87721,
    "longitude": -87.629975,
    "source": "parkopedia_geocoder"
  },
  "source_url": "https://en.parkopedia.com/parking/318_s_federal_st_chicago_il_60604/?country=us"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matched` | Boolean flag indicating whether a parking lot was identified within the specified distance threshold. |
| `confidence` | Assessment of match quality, returning 'high', 'medium', or 'low' based on address agreement, name similarity, and proximity. |
| `lot.lot_id` | Unique string identifier assigned to the matched parking facility. |
| `lot.spaces` | Total number of parking stalls available at the facility. |
| `lot.rates.daily_max` | Maximum published rate for a 24-hour period in the facility's currency units. |
| `match_signals.name_similarity` | Similarity score from 0 to 1 comparing the requested name against the lot and operator names. |
| `candidates[].distance_meters` | Distance in meters from the reference point to the candidate parking facility. |
| `candidates[].score` | Relative ranking score assigned to the candidate based on address match, name match, and distance. |

### Notes

- When both coordinates and an address string are supplied, latitude and longitude determine the search origin while the address string is used solely for matching and scoring.
- If no off-street facilities are found within max_distance_meters (default is 150 meters), matched returns false and lot returns null.
- To look up a known facility directly by identifier or search an area for all available lots, use [parkopedia/lot](lot.md) or [parkopedia/search-parking](search-parking.md).
- Data comes from Parkopedia parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/parkopedia/match-lot.json`](../../../catalog/models/parkopedia/match-lot.json) · Store page: https://www.sandbase.ai/model/parkopedia/match-lot
