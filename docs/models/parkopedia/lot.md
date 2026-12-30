# Parkopedia parking Lot API: pricing, parameters and code examples

`parkopedia/lot` · data API · Parkopedia parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/parkopedia-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=parkopedia%2Flot#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Refresh a known lot (hygiene on an existing book) from the lot_id a search or match returned, or read a Parkopedia lot page someone pasted.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=parkopedia%2Flot#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=parkopedia%2Flot#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "parkopedia/lot", "lot_id": "176308"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('parkopedia/lot', {'lot_id': '176308'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("parkopedia/lot", {
  "lot_id": "176308"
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
	result, err := c.Run(ctx, "parkopedia/lot", sandbase.Params{
		"lot_id": "176308",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/parkopedia/lot` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A Parkopedia lot page, e.g. https://en.parkopedia.com/parking/garage/south_loop_garage/60604/chicago/.  |
| `lot_id` | string |  | Parkopedia location id (e.g. 176308), from lot_id in search_parking or match_lot, or rid= in Parkopedia booking links. Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves detailed operational data for a single parking facility, including its address, geographic coordinates, operating hours, capacity, clearance limits, and full tariff tables. Requests require either a numeric Parkopedia location identifier or a full Parkopedia lot page URL.

### Use cases

- Refresh static facility data and tariff schedules for a known lot already stored in an internal database.
- Verify vehicle height restrictions and physical amenities before dispatching service or delivery vehicles to a garage.
- Extract structured rate tables and contact details from a lot page link submitted by a user.
- Display granular pricing breakdowns across 30-minute, 1-hour, or daily durations for a selected parking site.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/parkopedia/lot" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lot_id": "176308"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lot_id` | string | No | Parkopedia location id (e.g. 176308), from lot_id in search_parking or match_lot, or rid= in Parkopedia booking links. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A Parkopedia lot page, e.g. https://en.parkopedia.com/parking/garage/south_loop_garage/60604/chicago/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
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
    "distance_meters": null,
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
  "observed_at_ms": 1798476596122,
  "rates_note": "Rates are Parkopedia's published static tariffs in the stated currency units (not minor units), per rate table: eligibility DEFAULT is the public rate; other...",
  "source_url": "https://en.parkopedia.com/parking/garage/south_loop_garage/60604/chicago/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `lot.lot_id` | The unique numeric identifier for the parking facility as a string. |
| `lot.facility_type` | Physical type of the parking facility, such as 'Garage'. |
| `lot.max_height_cm` | Maximum vehicle clearance height allowed inside the facility, in centimeters. |
| `lot.spaces` | Total number of parking spaces available at the facility. |
| `lot.features[]` | List of available facility amenities and characteristics, such as EV charging or accessible stalls. |
| `lot.hours[].days[]` | Three-letter day abbreviations (e.g., 'MON', 'TUE') indicating when the corresponding operating hours apply. |
| `lot.rate_tables[].rates[].duration_minutes` | Duration threshold in minutes for a specific pricing tier. |
| `lot.rate_tables[].rates[].price` | Price charged for the specified duration tier in major currency units. |
| `lot.rates.currency` | Three-letter ISO currency code applied to all rates at this facility. |

### Notes

- Supply either `lot_id` (a numeric string of up to 12 digits) or a direct Parkopedia `url`. The `lot_id` can be discovered using [parkopedia/search-parking](search-parking.md) or [parkopedia/match-lot](match-lot.md).
- Prices across `rates` and `rate_tables` are formatted in major currency units rather than minor units (e.g., 7 represents 7 USD, not 7 cents).
- Daily operating hours are represented in four-digit 24-hour military time strings, such as '0000' to '2400'.
- Data comes from Parkopedia parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/parkopedia/lot.json`](../../../catalog/models/parkopedia/lot.json) · Store page: https://www.sandbase.ai/model/parkopedia/lot
