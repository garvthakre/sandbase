# SpotHero parking Facility Quote API: pricing, parameters and code examples

`spothero/facility-quote` · data API · SpotHero parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spothero-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spothero%2Ffacility-quote#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Re-price a facility found by a search for a different window, or read its full details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Ffacility-quote#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Ffacility-quote#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spothero/facility-quote", "ends": "2026-12-29T14:00", "facility_id": "100339", "starts": "2026-12-29T10:00"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spothero/facility-quote', {'ends': '2026-12-29T14:00', 'facility_id': '100339', 'starts': '2026-12-29T10:00'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spothero/facility-quote", {
  "ends": "2026-12-29T14:00",
  "facility_id": "100339",
  "starts": "2026-12-29T10:00"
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
	result, err := c.Run(ctx, "spothero/facility-quote", sandbase.Params{
		"ends": "2026-12-29T14:00",
		"facility_id": "100339",
		"starts": "2026-12-29T10:00",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spothero/facility-quote` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ends` | string | yes | Local wall-clock time at the parking location, `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, no offset (SpotHero interprets it in the facility's time zone). Pattern:…  |
| `starts` | string | yes | Local wall-clock time at the parking location, `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, no offset (SpotHero interprets it in the facility's time zone). Pattern:…  |
| `facility_id` | string | yes | SpotHero facility id (`facility_id` from a search result). Pattern: ^[0-9]{1,12}$.  |

## Details

The SpotHero parking Facility Quote API returns complete details, availability, and itemized pricing quotes for a specific parking facility over a designated time window. It requires a valid `facility_id` along with local start and end timestamps. Use this endpoint to inspect facility rules, amenities, and rate breakdowns or to re-price a facility found via search.

### Use cases

- Re-price an existing facility for updated arrival and departure times without performing a new geographic search.
- Display full facility metadata, including operational hours, entry restrictions, and photo URLs, on a checkout or details page.
- Inspect the itemized breakdown of base rates and mandatory service fees for a given booking window.
- Verify real-time space availability and cancellation policies before confirming a reservation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spothero/facility-quote" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ends": "2026-12-29T14:00", "facility_id": "100339", "starts": "2026-12-29T10:00"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ends` | string | Yes | Local wall-clock time at the parking location, `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, no offset (SpotHero interprets it in the facility's time zone). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}(:[0-9]{2})?$. |
| `facility_id` | string | Yes | SpotHero facility id (`facility_id` from a search result). Pattern: ^[0-9]{1,12}$. |
| `starts` | string | Yes | Local wall-clock time at the parking location, `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, no offset (SpotHero interprets it in the facility's time zone). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}(:[0-9]{2})?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ends": "2026-12-29T14:00:00",
  "facility": {
    "address": {
      "city": "Chicago",
      "country": "US",
      "latitude": 41.886259,
      "longitude": -87.673911,
      "postal_code": "60612",
      "state": "IL",
      "street": "1850 West Walnut Street",
      "time_zone": "America/Chicago"
    },
    "availability": {
      "available": true,
      "available_spaces": 28,
      "unavailable_reasons": []
    },
    "cancellation": {
      "allowed_by_customer": true,
      "minutes_before_start": 0
    },
    "distance": null,
    "facility_id": "100339",
    "facility_type": "lot",
    "hours_of_operation": {
      "always_open": true,
      "text": [
        "This facility is open 24/7."
      ]
    },
    "images": [
      "https://res.cloudinary.com/spothero/image/upload/w_2000,h_1493,q_50,x_1000,y_746,c_fill,g_xy_center,f_auto/v1782286522/eg1qznldyhdyp2gjuchx.png"
    ],
    "operator": "SWL Marketing LLC Parking",
    "quotes": [
      {
        "advertised_price": {
          "amount_minor": 425,
          "currency": "USD"
        },
        "airport": null,
        "amenities": [
          {
            "name": "Self Park",
            "type": "self_park"
          }
        ],
        "ends": "2026-12-29T14:00:00-06:00",
        "items": [
          {
            "label": "Subtotal",
            "price": {
              "amount_minor": 425,
              "currency": "USD"
            },
            "type": "rental"
          }
        ],
        "monthly": null,
        "parking_pass": {
          "name": "Monitored by License Plate",
          "type": "license_plate"
        },
        "quote_valid_until": "2026-12-28T19:49:14Z",
        "rate_id": "126858",
        "rate_kind": "transient",
        "rate_type": "matrix_flex_rates",
        "redemption_type": "self",
        "starts": "2026-12-29T10:00:00-06:00",
        "title": "In & Out",
        "total_price": {
          "amount_minor": 524,
          "currency": "USD"
        }
      }
    ],
    "rating": {
      "average": 4.6,
      "count": 805
    },
    "requirements": {
      "license_plate": true,
      "phone_number": true,
      "printout": false
    },
    "restrictions": [
      "1 reservation includes parking for only 1 vehicle and you must register the plate of this vehicle or you will be towed. You can update it in the app."
    ],
    "slug": "1850-w-walnut-st",
    "spot_url": null,
    "status": "on_sales_allowed",
    "title": "1850 - 1856 W Walnut St.",
    "vehicle_limits": null
  },
  "observed_at_ms": 1798476554610,
  "pricing_note": "Prices are in the currency's minor unit (cents). total_price is what SpotHero charges for the priced window, including its service fee item; advertised_price...",
  "source_url": "https://api.spothero.com/v2/search/transient/100339?show_unavailable=true&starts=2026-12-29T10%3A00%3A00&ends=2026-12-29T14%3A00%3A00",
  "starts": "2026-12-29T10:00:00"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facility.facility_id` | Unique numeric identifier for the parking facility. |
| `facility.availability.available` | Boolean flag indicating whether the facility has open spaces for the requested time window. |
| `facility.availability.available_spaces` | Integer count of parking spaces currently available for booking. |
| `facility.cancellation.minutes_before_start` | Number of minutes prior to reservation start time that a customer is permitted to cancel. |
| `facility.quotes[].rate_id` | Identifier for the specific rate plan being quoted. |
| `facility.quotes[].total_price.amount_minor` | Total reservation cost in minor currency units (such as cents for USD), inclusive of all fees. |
| `facility.quotes[].items[].type` | Classification of the line-item charge, such as rental or blanket_fee. |
| `facility.requirements.license_plate` | Boolean indicating whether the vehicle's license plate must be provided to park. |
| `facility.restrictions[]` | List of textual conditions, size limits, and guidelines enforced by the parking operator. |
| `facility.hours_of_operation.always_open` | Boolean indicating whether the parking facility is open continuously 24/7. |

### Notes

- Timestamps for `starts` and `ends` must be formatted as ISO 8601 strings without UTC offsets (`YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`); they are interpreted in the facility's local time zone.
- To discover facility identifiers across an area before quoting, query [spothero/search-parking](search-parking.md).
- An invalid or non-existent `facility_id` results in a `not_found` error.
- Data comes from SpotHero parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spothero/facility-quote.json`](../../../catalog/models/spothero/facility-quote.json) · Store page: https://www.sandbase.ai/model/spothero/facility-quote
