# Hipcamp Search Lands API: pricing, parameters and code examples

`hipcamp/search-lands` · data API · Hipcamp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hipcamp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hipcamp%2Fsearch-lands#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find lands near a place; use autocomplete first to turn a place name into coordinates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fsearch-lands#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fsearch-lands#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hipcamp/search-lands", "latitude": 37.8651011, "longitude": -119.5405181}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hipcamp/search-lands', {'latitude': 37.8651011, 'longitude': -119.5405181})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hipcamp/search-lands", {
  "latitude": 37.8651011,
  "longitude": -119.5405181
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
	result, err := c.Run(ctx, "hipcamp/search-lands", sandbase.Params{
		"latitude": 37.8651011,
		"longitude": -119.5405181,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hipcamp/search-lands` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pets` | boolean |  | Only pet-friendly lands (sets the `pets` amenity filter).  |
| `sort` | string |  | Hipcamp sort preset. Default is the site's relevance ranking.  |
| `limit` | number |  | Results per page (the site's own page is 42).  |
| `adults` | number |  | Adults.  |
| `arrive` | string |  | Calendar date, YYYY-MM-DD, in the land's local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `depart` | string |  | Calendar date, YYYY-MM-DD, in the land's local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `offset` | number |  | Result offset; pass next_offset from the previous page.  |
| `children` | number |  | Children.  |
| `latitude` | number |  | Search centroid latitude (from autocomplete or a known place).  |
| `amenities` | array |  | Amenity slugs as Hipcamp uses them in search URLs (pets, toilets, showers, campfires, potable-water, wifi, ...).  |
| `longitude` | number |  | Longitude.  |
| `bounding_box` | object |  | Map viewport search. Lands inside the box only; when given with latitude/longitude, the box filters and the centroid orders by distance.  |
| `accommodations` | array |  | Accommodation keys (tent, rv, cabin, glamping, house, ...).  |

## Details

Returns a list of Hipcamp private lands such as campsites, cabins, glamping, and RV sites matching location and optional reservation criteria. Searches require geographic coordinates or a bounding box, with optional parameters for check-in dates, group size, amenities, and accommodation styles. Each record provides property identifiers, availability status, review metrics, and an itemized price quote.

### Use cases

- Discover available private camping and glamping sites within a specific geographic area or map viewport.
- Filter outdoor lodging options based on accommodation types, pet policies, and specific amenities.
- Estimate trip costs using detailed price breakdowns including base rates, discounts, cleaning fees, and occupancy taxes.
- Retrieve land identifiers across a region to populate downstream property detail and site availability lookups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hipcamp/search-lands" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latitude": 37.8651011, "longitude": -119.5405181}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `accommodations` | array<string> | No | Accommodation keys (tent, rv, cabin, glamping, house, ...). |
| `adults` | number | No | Adults. |
| `amenities` | array<string> | No | Amenity slugs as Hipcamp uses them in search URLs (pets, toilets, showers, campfires, potable-water, wifi, ...). |
| `arrive` | string | No | Calendar date, YYYY-MM-DD, in the land's local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `bounding_box` | object | No | Map viewport search. Lands inside the box only; when given with latitude/longitude, the box filters and the centroid orders by distance. |
| `children` | number | No | Children. |
| `depart` | string | No | Calendar date, YYYY-MM-DD, in the land's local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `latitude` | number | No | Search centroid latitude (from autocomplete or a known place). |
| `limit` | number | No | Results per page (the site's own page is 42). |
| `longitude` | number | No | Longitude. |
| `offset` | number | No | Result offset; pass next_offset from the previous page. |
| `pets` | boolean | No | Only pet-friendly lands (sets the `pets` amenity filter). |
| `sort` | string | No | Hipcamp sort preset. Default is the site's relevance ranking. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "arrive": null,
  "count": 20,
  "depart": null,
  "limit": 20,
  "next_offset": 20,
  "observed_at_ms": 1798476573098,
  "offset": 0,
  "results": [
    {
      "accommodation_keys": [
        "house"
      ],
      "availability_status": "AVAILABLE",
      "available_accommodation_keys": [
        "rv"
      ],
      "available_campsites_count": 149,
      "bookings_count": 312,
      "city": "Bass Lake",
      "country_code": "US",
      "county": "Madera",
      "distance_to_search": "37mi",
      "drive_time_seconds": 7175,
      "id": "206433",
      "is_external": false,
      "is_instant_bookable": true,
      "latitude": 37.32308265930908,
      "location_summary": "Bass Lake, CA",
      "longitude": -119.55195852380372,
      "masked_id": "mxvhye00",
      "name": "Outdoorsy Yosemite Campground",
      "quote": {
        "additional_guests_fee": null,
        "cleaning_fee": {
          "amount": 0,
          "formatted": "$0.00",
          "symbol": "$"
        },
        "fees": [],
        "is_discounted": true,
        "occupancy_tax": {
          "amount": 5.14,
          "formatted": "$5.14",
          "symbol": "$"
        },
        "price_per_night": {
          "amount": 46.75,
          "formatted": "$46.75",
          "symbol": "$"
        },
        "price_per_night_base": {
          "amount": 55,
          "formatted": "$55.00",
          "symbol": "$"
        },
        "service_fee": {
          "amount": 5,
          "formatted": "$5.00",
          "symbol": "$"
        },
        "service_fee_tax": {
          "amount": 0,
          "formatted": "$0.00",
          "symbol": "$"
        },
        "total_nights_discount": {
          "amount": -8.25,
          "formatted": "-$8.25",
          "symbol": "$"
        },
        "total_nights_price": {
          "amount": 46.75,
          "formatted": "$46.75",
          "symbol": "$"
        },
        "total_price": {
          "amount": 56.89,
          "formatted": "$56.89",
          "symbol": "$"
        },
        "total_price_per_night": {
          "amount": 56.89,
          "formatted": "$56.89",
          "symbol": "$"
        }
      },
      "recommends_count": 129,
      "recommends_percentage": 91,
      "state": "CA",
      "total_campsites_count": 149,
      "url": "https://www.hipcamp.com/en-US/land/california-outdoorsy-yosemite-campground-mxvhye00",
      "uuid": "71ac7587-f750-488e-ae82-e6b047c02764"
    }
  ],
  "search_id": "b71daa13-bb1e-4c70-b6cf-3339764b1b8e",
  "total": 645
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].masked_id` | The unique obfuscated string identifier for the land, used as the key for subsequent land and site lookups. |
| `results[].name` | The display name of the Hipcamp property. |
| `results[].availability_status` | The reservation availability state of the property, such as AVAILABLE. |
| `results[].distance_to_search` | The distance from the requested search centroid to the land, formatted as a string with unit measurement (e.g., 37mi). |
| `results[].drive_time_seconds` | The estimated driving time from the search origin to the property, expressed in seconds. |
| `results[].recommends_percentage` | The percentage of positive recommendations given by previous visitors as an integer. |
| `results[].quote.total_price.amount` | The final total quote amount including nightly rates, service fees, cleaning fees, and taxes. |
| `results[].accommodation_keys[]` | Accommodation categories supported on the property, such as tent, rv, cabin, or house. |
| `next_offset` | The offset integer to pass into the next request for pagination. |
| `total` | The total count of properties matching the search query within the designated area. |

### Notes

- Resolve place names to coordinates using [hipcamp/autocomplete](autocomplete.md) before executing a coordinate-based search.
- Date parameters `arrive` and `depart` must follow the `YYYY-MM-DD` calendar format according to the land's local time zone.
- Pagination is controlled using `limit` and `offset`; pass `next_offset` from the response to fetch subsequent result pages.
- Relevance rankings can shift slightly between calls, so deduplicate aggregated pages by `masked_id` before querying [hipcamp/land](land.md).
- Data comes from Hipcamp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hipcamp/search-lands.json`](../../../catalog/models/hipcamp/search-lands.json) · Store page: https://www.sandbase.ai/model/hipcamp/search-lands
