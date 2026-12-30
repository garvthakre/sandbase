# SpotHero parking Search Parking API: pricing, parameters and code examples

`spothero/search-parking` · data API · SpotHero parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spothero-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spothero%2Fsearch-parking#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find parking near a place or venue for a specific arrival and departure time and compare quoted prices; follow `facility_id` into facility_quote or facility_reviews.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fsearch-parking#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fsearch-parking#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spothero/search-parking", "ends": "2026-12-28T21:00", "latitude": 41.883929, "longitude": -87.630957, "starts": "2026-12-28T18:00"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spothero/search-parking', {'ends': '2026-12-28T21:00', 'latitude': 41.883929, 'longitude': -87.630957, 'starts': '2026-12-28T18:00'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spothero/search-parking", {
  "ends": "2026-12-28T21:00",
  "latitude": 41.883929,
  "longitude": -87.630957,
  "starts": "2026-12-28T18:00"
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
	result, err := c.Run(ctx, "spothero/search-parking", sandbase.Params{
		"ends": "2026-12-28T21:00",
		"latitude": 41.883929,
		"longitude": -87.630957,
		"starts": "2026-12-28T18:00",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spothero/search-parking` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ends` | string |  | Local wall-clock time at the parking location, `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, no offset (SpotHero interprets it in the facility's time zone). Pattern:…  |
| `cursor` | string |  | `next_cursor` from a previous page of this function. When given, the other search inputs must be omitted.  |
| `starts` | string |  | Local wall-clock time at the parking location, `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, no offset (SpotHero interprets it in the facility's time zone). Pattern:…  |
| `latitude` | number |  | Latitude.  |
| `oversize` | boolean |  | Search for an oversize vehicle (default false).  |
| `longitude` | number |  | Longitude.  |
| `page_size` | number |  | Results per page (default 10, at most 25).  |
| `destination_id` | number |  | SpotHero destination id (e.g. 2 United Center, 583 O'Hare); from `destination_id` fields of events, airports or a pasted `/search?kind=destination&id=` URL.  |
| `show_unavailable` | boolean |  | Include facilities that cannot be booked for the window, with their `unavailable_reasons` (default false).  |
| `max_distance_meters` | number |  | Search radius; SpotHero's default is used when omitted.  |

## Details

This endpoint searches for transient, hourly, and daily parking facilities around geographic coordinates for a designated arrival and departure window. It returns a list of matching facilities with details on live availability, location, vehicle dimensions, operating hours, and itemized pricing quotes. Searches can be performed using latitude and longitude or anchored to a specific venue using a destination identifier.

### Use cases

- Find and compare parking rates near an event venue or business address for specific hours.
- Filter available parking facilities that can accommodate oversized or tall vehicles based on clearance limits.
- Locate nearby garages that offer flexible amenities such as covered parking, valet service, or touchless entry.
- Obtain facility identifiers to retrieve detailed reviews or secondary quotes via related endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spothero/search-parking" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ends": "2026-12-28T21:00", "latitude": 41.883929, "longitude": -87.630957, "starts": "2026-12-28T18:00"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from a previous page of this function. When given, the other search inputs must be omitted. |
| `destination_id` | number | No | SpotHero destination id (e.g. 2 United Center, 583 O'Hare); from `destination_id` fields of events, airports or a pasted `/search?kind=destination&id=` URL. |
| `ends` | string | No | Local wall-clock time at the parking location, `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, no offset (SpotHero interprets it in the facility's time zone). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}(:[0-9]{2})?$. |
| `latitude` | number | No | Latitude. |
| `longitude` | number | No | Longitude. |
| `max_distance_meters` | number | No | Search radius; SpotHero's default is used when omitted. |
| `oversize` | boolean | No | Search for an oversize vehicle (default false). |
| `page_size` | number | No | Results per page (default 10, at most 25). |
| `show_unavailable` | boolean | No | Include facilities that cannot be booked for the window, with their `unavailable_reasons` (default false). |
| `starts` | string | No | Local wall-clock time at the parking location, `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, no offset (SpotHero interprets it in the facility's time zone). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}(:[0-9]{2})?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_cursor": "https://api.spothero.com/v2/search/transient?after=4534&oversize=false&show_unavailable=false&sort_by=relevance&page_size=10&lat=41.883929&starts=2026-12-28T...",
  "observed_at_ms": 1798476554478,
  "pricing_note": "Prices are in the currency's minor unit (cents). total_price is what SpotHero charges for the priced window, including its service fee item; advertised_price...",
  "result_count": 10,
  "results": [
    {
      "address": {
        "city": "Chicago",
        "country": "US",
        "latitude": 41.882467,
        "longitude": -87.630794,
        "postal_code": "60602",
        "state": "IL",
        "street": "13 North Clark Street",
        "time_zone": "America/Chicago"
      },
      "availability": {
        "available": true,
        "available_spaces": 4,
        "unavailable_reasons": []
      },
      "cancellation": {
        "allowed_by_customer": true,
        "minutes_before_start": 0
      },
      "distance": {
        "linear_meters": 163.1262889716352,
        "walking_meters": 151,
        "walking_seconds": 133
      },
      "facility_id": "2231",
      "facility_type": "garage",
      "hours_of_operation": {
        "always_open": false,
        "text": []
      },
      "images": [
        "https://res.cloudinary.com/spothero/image/upload/w_4000,h_3000,q_50,x_2000,y_1500,c_fill,g_xy_center,f_auto/c_scale,fl_relative,g_south_east,l_logos:spothero..."
      ],
      "operator": "LAZ Parking",
      "quotes": [
        {
          "advertised_price": {
            "amount_minor": 2400,
            "currency": "USD"
          },
          "airport": null,
          "amenities": [
            {
              "name": "Valet",
              "type": "valet"
            }
          ],
          "ends": "2026-12-29T00:00:00-06:00",
          "items": [
            {
              "label": "Subtotal",
              "price": {
                "amount_minor": 2400,
                "currency": "USD"
              },
              "type": "rental"
            }
          ],
          "monthly": null,
          "parking_pass": {
            "name": "VendGate with Scan",
            "type": "vendgate_with_scan"
          },
          "quote_valid_until": "2026-12-29T00:00:00-06:00",
          "rate_id": "112403",
          "rate_kind": "transient",
          "rate_type": "matrix_flex_rates",
          "redemption_type": "valet",
          "starts": "2026-12-28T18:00:00-06:00",
          "title": "Standard",
          "total_price": {
            "amount_minor": 2544,
            "currency": "USD"
          }
        }
      ],
      "rating": {
        "average": 4.5,
        "count": 1525
      },
      "requirements": {
        "license_plate": true,
        "phone_number": true,
        "printout": false
      },
      "restrictions": [
        "Due to size constraints, this location is unable to accommodate extended cab pickup trucks, large passenger vans, and large SUVs (Suburban, Escalade, etc)."
      ],
      "slug": "70-w-madison-st",
      "spot_url": null,
      "status": "on_sales_allowed",
      "title": "13 N Clark St. (70 W Madison St.) - Garage",
      "vehicle_limits": {
        "clearance_inches": 72,
        "max_height_inches": 72,
        "max_length_inches": 230,
        "max_width_inches": 84
      }
    }
  ],
  "search": {
    "destination_id": null,
    "ends": "2026-12-28T21:00:00",
    "kind": "transient",
    "latitude": 41.883929,
    "longitude": -87.630957,
    "oversize": false,
    "page_size": 10,
    "show_unavailable": false,
    "starts": "2026-12-28T18:00:00"
  },
  "source_url": "https://api.spothero.com/v2/search/transient?lat=41.883929&lon=-87.630957&starts=2026-12-28T18%3A00%3A00&ends=2026-12-28T21%3A00%3A00&oversize=false&sort_by=..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].facility_id` | Unique string identifier for the parking facility, usable in subsequent facility endpoints. |
| `results[].distance.walking_meters` | Estimated walking distance from the search coordinates to the parking facility in meters. |
| `results[].availability.available_spaces` | Number of open parking spaces currently available for booking during the requested time frame. |
| `results[].vehicle_limits.clearance_inches` | Maximum vertical vehicle clearance supported by the facility, expressed in inches. |
| `results[].quotes[].total_price.amount_minor` | Total cost charged for the parking window in minor currency units (cents), including service fees. |
| `results[].quotes[].advertised_price.amount_minor` | Base rate displayed before adding service fees, formatted in minor currency units (cents). |
| `results[].quotes[].starts` | Local ISO 8601 timestamp with UTC offset indicating when the quoted parking rate window starts. |
| `results[].quotes[].items[].label` | Description of the line item included in the price breakdown, such as Subtotal or Service Fee. |
| `next_cursor` | URL cursor string used to request the next page of search results. |

### Notes

- Timestamps for `starts` and `ends` must use local wall-clock time formatted as `YYYY-MM-DDTHH:mm` without UTC offsets, as the API interprets them in the target facility's time zone.
- Pagination is handled via `next_cursor`; when passing a `cursor` token, all other search query parameters must be omitted.
- Prices are reported in the minor unit (cents) of USD in the United States and CAD in Canada, with taxes included but not broken out.
- You can use the returned `facility_id` to query detailed pricing using [spothero/facility-quote](facility-quote.md) or inspect customer ratings using [spothero/facility-reviews](facility-reviews.md).
- Data comes from SpotHero parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spothero/search-parking.json`](../../../catalog/models/spothero/search-parking.json) · Store page: https://www.sandbase.ai/model/spothero/search-parking
