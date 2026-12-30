# Campspot Search Parks API: pricing, parameters and code examples

`campspot/search-parks` · data API · Campspot · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/campspot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=campspot%2Fsearch-parks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find parks near a place or coordinates, optionally for a date range and party.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=campspot%2Fsearch-parks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=campspot%2Fsearch-parks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "campspot/search-parks", "location": "Yellowstone National Park, Wyoming"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('campspot/search-parks', {'location': 'Yellowstone National Park, Wyoming'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("campspot/search-parks", {
  "location": "Yellowstone National Park, Wyoming"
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
	result, err := c.Run(ctx, "campspot/search-parks", sandbase.Params{
		"location": "Yellowstone National Park, Wyoming",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/campspot/search-parks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; the continuation cursor is the next page number.  |
| `pets` | number |  | Pets.  |
| `size` | number |  | Results per page (the site caps it at 50).  |
| `sort` | string |  | distance: nearest first; rating: highest Campspot rating first. Price sorting is not offered by this endpoint.  |
| `adults` | number |  | Adults.  |
| `checkin` | string |  | Check-in date (park-local calendar date). Requires checkout. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `checkout` | string |  | Check-out date, after checkin. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `children` | number |  | Children.  |
| `latitude` | number |  | Search centre. Give latitude and longitude together, or `location` instead.  |
| `location` | string |  | Place or park name resolved through the site's autocomplete (first match); not combined with latitude/longitude.  |
| `rv_types` | array |  | RV type names as the site spells them (e.g. "Motorhome", "Travel Trailer").  |
| `amenities` | array |  | Campsite amenity names as the site spells them (e.g. "Wi-Fi", "Electricity").  |
| `longitude` | number |  | Longitude.  |
| `rv_length` | number |  | RV length in feet.  |
| `min_rating` | number |  | Min rating.  |
| `rv_slideout` | number |  | The site's rvSlideoutValue: 0 none, 1 one side, 2 both sides.  |
| `park_features` | array |  | Park feature names as the site spells them (e.g. "Pool", "Bathrooms").  |
| `max_radius_miles` | number |  | Max radius miles.  |
| `min_radius_miles` | number |  | Min radius miles.  |
| `campsite_category` | string |  | Site type filter (the site's campsiteCategory code).  |

## Details

Returns a paginated list of campgrounds and RV parks matching geographic coordinates or a location search term, with optional date ranges and party sizes. Each result includes park identifiers, distances, overall ratings, feature tags, and baseline availability status. Requests require either a latitude and longitude pair or a location string resolved through Campspot autocomplete.

### Use cases

- Find campgrounds within a specific radius of a national park or city.
- Locate RV parks that can accommodate specific vehicle lengths and slideouts.
- Identify available camping sites across an area for explicit check-in and check-out dates.
- Screen regional campgrounds based on guest review ratings and specific park features.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/campspot/search-parks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location": "Yellowstone National Park, Wyoming"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `adults` | number | No | Adults. |
| `amenities` | array<string> | No | Campsite amenity names as the site spells them (e.g. "Wi-Fi", "Electricity"). |
| `campsite_category` | string | No | Site type filter (the site's campsiteCategory code). |
| `checkin` | string | No | Check-in date (park-local calendar date). Requires checkout. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `checkout` | string | No | Check-out date, after checkin. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `children` | number | No | Children. |
| `latitude` | number | No | Search centre. Give latitude and longitude together, or `location` instead. |
| `location` | string | No | Place or park name resolved through the site's autocomplete (first match); not combined with latitude/longitude. |
| `longitude` | number | No | Longitude. |
| `max_radius_miles` | number | No | Max radius miles. |
| `min_radius_miles` | number | No | Min radius miles. |
| `min_rating` | number | No | Min rating. |
| `page` | number | No | 1-based page; the continuation cursor is the next page number. |
| `park_features` | array<string> | No | Park feature names as the site spells them (e.g. "Pool", "Bathrooms"). |
| `pets` | number | No | Pets. |
| `rv_length` | number | No | RV length in feet. |
| `rv_slideout` | number | No | The site's rvSlideoutValue: 0 none, 1 one side, 2 both sides. |
| `rv_types` | array<string> | No | RV type names as the site spells them (e.g. "Motorhome", "Travel Trailer"). |
| `size` | number | No | Results per page (the site caps it at 50). |
| `sort` | string | No | distance: nearest first; rating: highest Campspot rating first. Price sorting is not offered by this endpoint. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adults": 2,
  "checkin": null,
  "checkout": null,
  "children": 0,
  "count": 7,
  "latitude": 44.548992,
  "location": "Yellowstone National Park, Wyoming",
  "longitude": -110.80627,
  "next_page": null,
  "observed_at_ms": 1798476589351,
  "page": 1,
  "parks": [
    {
      "address": "210 S Electric street",
      "aggregator_slug": "yellowstone-grizzly-rv-park",
      "availability": "AVAILABLE",
      "available_campsite_categories": [
        "lodging"
      ],
      "booking_url": "https://www.campspot.com/book/yellowstonegrizzlyrv",
      "city": "West Yellowstone",
      "distance_miles": 16,
      "image_url": "https://images.campspot.com/eyJidWNrZXQiOiJjYW1wc3BvdC1wcm9kdWN0aW9uIiwia2V5IjoiZmU3ZWU5Y2YtODA5ZS00OTg0LWI5NzUtNzQ5Mjg0NzI3Y2MwX0FlcmlhbF8yXzYxMDguanBnIiwiZ...",
      "latitude": 44.655842,
      "longitude": -111.104333,
      "matches_filters": true,
      "name": "Yellowstone Grizzly RV Park - West Yellowstone, MT",
      "organization_id": 3959,
      "overall_rating": 4.9,
      "park_features": [
        "Bathrooms"
      ],
      "park_id": 4250,
      "park_url": "https://www.campspot.com/park/yellowstone-grizzly-rv-park",
      "ratings_count": 44,
      "slug": "yellowstonegrizzlyrv",
      "starting_price": 60,
      "state": "MT"
    }
  ],
  "pets": 0,
  "size": 15,
  "sort": "distance",
  "total_pages": 1,
  "total_results": 7
}
```

### Response fields

| Field | Meaning |
|---|---|
| `parks[].park_id` | Unique integer identifier for the park. |
| `parks[].slug` | URL-friendly booking identifier for the park used in booking endpoints. |
| `parks[].distance_miles` | Distance in miles from the searched coordinates or resolved location. |
| `parks[].availability` | Park-level booking status for the requested dates, such as AVAILABLE or UNAVAILABLE. |
| `parks[].available_campsite_categories[]` | Categories of campsites currently open for booking, such as lodging, rv, or tent. |
| `parks[].overall_rating` | Average user rating score for the park on a numeric scale. |
| `parks[].starting_price` | Lowest base nightly rate available in whole currency units, or null if unavailable. |
| `parks[].matches_filters` | Boolean flag indicating whether the park satisfies non-date criteria, as soft-match failures are still returned. |
| `next_page` | Next page index for pagination, or null if there are no further pages. |
| `total_results` | Total number of parks matching the query radius and search criteria. |

### Notes

- Geographic search requires providing both `latitude` and `longitude`, or supplying a text `location` string resolved via [campspot/suggest-locations](suggest-locations.md).
- Pagination is 1-based using `page` and `size`, with page size capped at 50 results.
- Optional filters like amenities or RV dimensions are soft filters; non-matching properties remain in the response with `matches_filters` set to false.
- Detailed site-level booking and real-time rates for a park can be retrieved using [campspot/get-park-availability](get-park-availability.md).
- Data comes from Campspot and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/campspot/search-parks.json`](../../../catalog/models/campspot/search-parks.json) · Store page: https://www.sandbase.ai/model/campspot/search-parks
