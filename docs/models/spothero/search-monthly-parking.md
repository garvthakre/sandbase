# SpotHero parking Search Monthly Parking API: pricing, parameters and code examples

`spothero/search-monthly-parking` · data API · SpotHero parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spothero-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spothero%2Fsearch-monthly-parking#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find commuter or resident monthly parking near an address; coordinates come from `cities`, `destination` or `airports`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fsearch-monthly-parking#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fsearch-monthly-parking#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spothero/search-monthly-parking", "latitude": 41.8839288418, "longitude": -87.6309569143, "starts": "2027-01-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spothero/search-monthly-parking', {'latitude': 41.8839288418, 'longitude': -87.6309569143, 'starts': '2027-01-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spothero/search-monthly-parking", {
  "latitude": 41.8839288418,
  "longitude": -87.6309569143,
  "starts": "2027-01-01"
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
	result, err := c.Run(ctx, "spothero/search-monthly-parking", sandbase.Params{
		"latitude": 41.8839288418,
		"longitude": -87.6309569143,
		"starts": "2027-01-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spothero/search-monthly-parking` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | `next_cursor` from a previous page of this function. When given, the other search inputs must be omitted.  |
| `starts` | string |  | Desired start date `YYYY-MM-DD` (midnight local is used) or a local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2})?)?$.  |
| `latitude` | number |  | Latitude.  |
| `oversize` | boolean |  | Oversize.  |
| `longitude` | number |  | Longitude.  |
| `page_size` | number |  | Results per page (default 10, at most 25).  |
| `max_distance_meters` | number |  | Max distance meters.  |

## Details

This endpoint searches for monthly parking facilities near a specified geographic coordinate starting on a target date. It returns a list of facilities with location details, access terms, operational restrictions, and monthly price quotes. Queries require latitude, longitude, and a start date, or a pagination cursor.

### Use cases

- Locate long-term commuter garages within walking distance of an office address.
- Compare monthly parking subscription rates and activation fees across residential neighborhoods.
- Filter monthly parking facilities that accommodate oversize vehicles or provide 24/7 in/out privileges.
- Check contract duration rules and upcoming valid start dates for recurring garage rentals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spothero/search-monthly-parking" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latitude": 41.8839288418, "longitude": -87.6309569143, "starts": "2027-01-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from a previous page of this function. When given, the other search inputs must be omitted. |
| `latitude` | number | No | Latitude. |
| `longitude` | number | No | Longitude. |
| `max_distance_meters` | number | No | Max distance meters. |
| `oversize` | boolean | No | Oversize. |
| `page_size` | number | No | Results per page (default 10, at most 25). |
| `starts` | string | No | Desired start date `YYYY-MM-DD` (midnight local is used) or a local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2})?)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_cursor": "https://api.spothero.com/v2/search/monthly?after=9042&starts=2027-01-01T00:00:00&oversize=false&sort_by=relevance&include_walking_distance=true&show_unavaila...",
  "observed_at_ms": 1798476576043,
  "pricing_note": "Prices are in the currency's minor unit (cents). total_price is what SpotHero charges for the priced window, including its service fee item; advertised_price...",
  "result_count": 10,
  "results": [
    {
      "address": {
        "city": "Chicago",
        "country": "US",
        "latitude": 41.88541,
        "longitude": -87.6306938,
        "postal_code": "60601",
        "state": "IL",
        "street": "181 North Clark Street",
        "time_zone": "America/Chicago"
      },
      "availability": {
        "available": true,
        "available_spaces": 79,
        "unavailable_reasons": []
      },
      "cancellation": {
        "allowed_by_customer": true,
        "minutes_before_start": 0
      },
      "distance": {
        "linear_meters": 166.131588055773,
        "walking_meters": 163,
        "walking_seconds": 151
      },
      "facility_id": "9001",
      "facility_type": "garage",
      "hours_of_operation": {
        "always_open": true,
        "text": [
          "This facility is open 24/7."
        ]
      },
      "images": [
        "https://res.cloudinary.com/spothero/image/upload/w_700,h_600,q_50,x_350,y_300,c_fill,g_xy_center,f_auto/c_scale,fl_relative,g_south_east,l_logos:spothero_ube..."
      ],
      "operator": "InterPark Parking",
      "quotes": [
        {
          "advertised_price": {
            "amount_minor": 41500,
            "currency": "USD"
          },
          "airport": null,
          "amenities": [
            {
              "name": "Self Park",
              "type": "self_park"
            }
          ],
          "ends": "2027-01-31T23:59:59-06:00",
          "items": [
            {
              "label": "Subtotal",
              "price": {
                "amount_minor": 41500,
                "currency": "USD"
              },
              "type": "rental"
            }
          ],
          "monthly": {
            "activation_fee": {
              "amount_minor": 0,
              "currency": "USD"
            },
            "contract_duration_months": 12,
            "contract_required": false,
            "in_out_allowed": true,
            "pricing_details": "SpotHero will only charge you the first month, pricing after the first month will be set and charged by its garage management: InterPark.",
            "start_date_choices": [
              "2027-01-01"
            ]
          },
          "parking_pass": {
            "name": "Scan In/Out",
            "type": "scan_in_out"
          },
          "quote_valid_until": null,
          "rate_id": "116651",
          "rate_kind": "monthly",
          "rate_type": null,
          "redemption_type": "self",
          "starts": "2027-01-01T00:00:00-06:00",
          "title": "24/7 Parking",
          "total_price": {
            "amount_minor": 42745,
            "currency": "USD"
          }
        }
      ],
      "rating": {
        "average": 3.8,
        "count": 7
      },
      "requirements": {
        "license_plate": true,
        "phone_number": false,
        "printout": false
      },
      "restrictions": [
        "Height Restriction: 7' 0\""
      ],
      "slug": "181-n-clark-st-copy",
      "spot_url": null,
      "status": "on_sales_allowed",
      "title": "181 N Clark St - Government Center (Monthly)",
      "vehicle_limits": {
        "clearance_inches": 84,
        "max_height_inches": null,
        "max_length_inches": null,
        "max_width_inches": null
      }
    }
  ],
  "search": {
    "kind": "monthly",
    "latitude": 41.8839288418,
    "longitude": -87.6309569143,
    "oversize": false,
    "page_size": 10,
    "starts": "2027-01-01T00:00:00"
  },
  "source_url": "https://api.spothero.com/v2/search/monthly?lat=41.8839288418&lon=-87.6309569143&starts=2027-01-01T00%3A00%3A00&oversize=false&sort_by=relevance&include_walki..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_cursor` | Pagination URL string used to fetch the subsequent set of monthly parking results. |
| `results[].facility_id` | Unique identifier string for the parking facility. |
| `results[].distance.walking_meters` | Estimated pedestrian walking distance from the search coordinates to the facility in meters. |
| `results[].quotes[].total_price.amount_minor` | Total initial charge for the first month in the currency's minor units (cents), including service fees. |
| `results[].quotes[].advertised_price.amount_minor` | Base monthly recurring parking rate in minor currency units (cents), excluding one-time service fees. |
| `results[].quotes[].monthly.contract_duration_months` | Length of the standard parking agreement term expressed in months. |
| `results[].quotes[].monthly.in_out_allowed` | Boolean flag indicating whether the monthly parking pass includes unlimited entry and exit privileges. |
| `results[].quotes[].monthly.start_date_choices` | List of permissible start dates for the monthly contract formatted as YYYY-MM-DD. |
| `results[].requirements.license_plate` | Boolean indicating whether entering a vehicle license plate is mandatory to book the spot. |
| `results[].vehicle_limits.clearance_inches` | Maximum vertical vehicle entrance clearance permitted at the facility in inches. |

### Notes

- Dates passed to `starts` must match `YYYY-MM-DD` or include local ISO-8601 time strings.
- When supplying a `cursor` for pagination, all other query parameters such as `latitude`, `longitude`, and `starts` must be omitted.
- Prices are quoted in minor currency units (e.g., cents for USD) and represent the first month's charges, which include platform service fees.
- Search coordinates can be retrieved beforehand using location lookups such as [spothero/cities](cities.md) or [spothero/destination](destination.md).
- Data comes from SpotHero parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spothero/search-monthly-parking.json`](../../../catalog/models/spothero/search-monthly-parking.json) · Store page: https://www.sandbase.ai/model/spothero/search-monthly-parking
