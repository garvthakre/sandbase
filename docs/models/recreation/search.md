# Recreation.gov Facility Search API: pricing, parameters and code examples

`recreation/search` · data API · Recreation.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/recreation-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=recreation%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find a campground_id / permit_id / rec area id by name or place; then call `campground`, `campsites`, `campground_availability` or `permit_availability`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "recreation/search", "query": "Yosemite National Park"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('recreation/search', {'query': 'Yosemite National Park'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("recreation/search", {
  "query": "Yosemite National Park"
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
	result, err := c.Run(ctx, "recreation/search", sandbase.Params{
		"query": "Yosemite National Park",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/recreation/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `size` | number |  | Results per page (1-50).  |
| `sort` | string |  | `available` puts entities with availability for the dates first (the site's default with dates); `score` is relevance.  |
| `query` | string |  | Free text: a park, forest, campground, or place name.  |
| `start` | number |  | Offset of the first result; use `next_start` from the previous page.  |
| `state` | string |  | US state name as Recreation.gov spells it, e.g. `Utah`, `California`.  |
| `end_date` | string |  | Departure date YYYY-MM-DD, after `start_date`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `latitude` | number |  | Search centre latitude; requires `longitude`.  |
| `longitude` | number |  | Search centre longitude; requires `latitude`.  |
| `parent_id` | string |  | Restrict to children of this rec area id (e.g. 2991 Yosemite National Park). Pattern: ^[0-9]{1,12}$.  |
| `start_date` | string |  | Arrival date YYYY-MM-DD (facility local calendar date). With `end_date` the index reports availability for that stay. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `entity_type` | string |  | Inventory type to return.  |
| `radius_miles` | number |  | Search radius around the centre, miles (default 50 when coordinates are given).  |

## Details

This API searches the Recreation.gov inventory index across campgrounds, recreation areas, permits, and facilities. It accepts free-text queries, geographical coordinates with a radius, parent area IDs, or optional arrival and departure dates. Responses return matching facility cards with identifiers, coordinates, ratings, campsite capacities, and base price ranges.

### Use cases

- Find campground and facility IDs by location or park name to query detailed resource endpoints.
- Locate campgrounds within a specific radial distance from given latitude and longitude coordinates.
- List all reservable campgrounds and assets located inside a specific parent national park ID.
- Compare average ratings, campsite counts, and baseline nightly rates across facilities in a region.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/recreation/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Yosemite National Park"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | No | Departure date YYYY-MM-DD, after `start_date`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `entity_type` | string | No | Inventory type to return. |
| `latitude` | number | No | Search centre latitude; requires `longitude`. |
| `longitude` | number | No | Search centre longitude; requires `latitude`. |
| `parent_id` | string | No | Restrict to children of this rec area id (e.g. 2991 Yosemite National Park). Pattern: ^[0-9]{1,12}$. |
| `query` | string | No | Free text: a park, forest, campground, or place name. |
| `radius_miles` | number | No | Search radius around the centre, miles (default 50 when coordinates are given). |
| `size` | number | No | Results per page (1-50). |
| `sort` | string | No | `available` puts entities with availability for the dates first (the site's default with dates); `score` is relevance. |
| `start` | number | No | Offset of the first result; use `next_start` from the previous page. |
| `start_date` | string | No | Arrival date YYYY-MM-DD (facility local calendar date). With `end_date` the index reports availability for that stay. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `state` | string | No | US state name as Recreation.gov spells it, e.g. `Utah`, `California`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "end_date": null,
  "entity_type": "campground",
  "latitude": 37.848833,
  "location": "Yosemite National Park, California",
  "longitude": -119.557187,
  "next_start": 20,
  "observed_at_ms": 1798476580347,
  "query": "Yosemite National Park",
  "radius_miles": 400,
  "results": [
    {
      "accessible_campsites_count": 2,
      "availability": null,
      "availability_counts": null,
      "available_dates": [],
      "average_rating": 4.08547,
      "campsite_equipment": [
        "Tent"
      ],
      "campsite_reserve_type": [
        "Site-Specific"
      ],
      "campsite_type_of_use": [
        "Overnight"
      ],
      "campsites_count": 74,
      "city": "Yosemite National Park",
      "country": "United States",
      "description": "Tucked away among the pines is the hidden gem of Yosemite Creek campground. Accessing this campground is an adventure down a rutted, 5-mile, single-lane dirt...",
      "distance_miles": 4.39,
      "entity_type": "campground",
      "has_lottery": false,
      "id": "10083840",
      "index_id": "10083840_asset",
      "latitude": 37.8263,
      "longitude": -119.5983,
      "name": "Yosemite Creek Campground",
      "number_of_ratings": 117,
      "org_id": "128",
      "org_name": "National Park Service",
      "parent_id": "2991",
      "parent_name": "Yosemite National Park",
      "parent_type": "recarea",
      "preview_image_url": "https://cdn.recreation.gov/public/2022/02/28/23/28/10083840_e985580d-31e5-4d71-81d2-cc8d371602a2_1440.webp",
      "price_range": {
        "amount_max": 24,
        "amount_min": 24,
        "currency": "USD",
        "note": null,
        "per_unit": "night"
      },
      "reservable": true,
      "source_url": "https://www.recreation.gov/camping/campgrounds/10083840",
      "state": "California",
      "time_zone": "America/Los_Angeles"
    }
  ],
  "size": 20,
  "source_url": "https://www.recreation.gov/search?q=Yosemite+National+Park",
  "spelling_autocorrected": false,
  "start": 0,
  "start_date": null,
  "total": 529
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of records matching the search criteria across all pages. |
| `next_start` | Offset integer to pass into the `start` parameter to fetch the next page of results. |
| `results[].id` | Unique numeric identifier string for the facility or inventory asset. |
| `results[].name` | Display name of the facility, campground, or recreation entity. |
| `results[].distance_miles` | Straight-line distance from the search center coordinates to the facility, in miles. |
| `results[].average_rating` | Average customer review score on a five-point scale. |
| `results[].campsites_count` | Total number of individual campsites contained within the facility. |
| `results[].parent_id` | Unique identifier of the parent recreation area or national park. |
| `results[].price_range.amount_min` | Lowest base rate charged per reservation unit, in the stated currency. |

### Notes

- Pagination is handled via offset values: supply `next_start` from the current response as the `start` parameter in the next request, setting `size` between 1 and 50.
- Geographic coordinate searches require both `latitude` and `longitude`; `radius_miles` defaults to 50 if omitted.
- To evaluate stay availability directly in search results, provide both `start_date` and `end_date` in `YYYY-MM-DD` format.
- Use the returned `results[].id` to retrieve detailed facility profiles with [recreation/campground](campground.md) or site openings with [recreation/campground-availability](campground-availability.md).
- Data comes from Recreation.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/recreation/search.json`](../../../catalog/models/recreation/search.json) · Store page: https://www.sandbase.ai/model/recreation/search
