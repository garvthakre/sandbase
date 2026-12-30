# Fresha Venues Search Venues API: pricing, parameters and code examples

`fresha/venues-search-venues` · data API · Fresha · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fresha.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fresha%2Fvenues-search-venues#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovery: find venues offering a treatment near a place, or check which venues have openings on a date; then pass a venue slug to venue_detail.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fresha%2Fvenues-search-venues#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fresha%2Fvenues-search-venues#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fresha/venues-search-venues", "latitude": 40.7128, "longitude": -74.006}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fresha/venues-search-venues', {'latitude': 40.7128, 'longitude': -74.006})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fresha/venues-search-venues", {
  "latitude": 40.7128,
  "longitude": -74.006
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
	result, err := c.Run(ctx, "fresha/venues-search-venues", sandbase.Params{
		"latitude": 40.7128,
		"longitude": -74.006,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fresha/venues-search-venues` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Free text: a treatment (`massage`), business type or venue name. Pass this and/or treatment_id.  |
| `cursor` | string |  | next_cursor from the previous page.  |
| `latitude` | number | yes | Search centre latitude (WGS84). Always required: without it the site geolocates the proxy exit.  |
| `has_deals` | boolean |  | Only venues with deals. Default false.  |
| `longitude` | number | yes | Search centre longitude (WGS84).  |
| `page_size` | number |  | Venues per page, 1-20 (default 20).  |
| `treatment_id` | string |  | Taxonomy id from autocomplete.taxonomy[].id: `tag:eyelash-extensions`, `category:massage` or a treatment type `treatment:eyebrows-and-eyelashes/hybrid-lash-extensions`. Prefer this over a free-text `query` for a…  |
| `availability_date` | string |  | Venue-local date, YYYY-MM-DD. Adds each matching service's available start times for that day and keeps only venues with availability. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `fresha_verified_only` | boolean |  | Only Fresha-verified venues. Default false.  |
| `availability_start_time_to` | string |  | Latest start time HH:MM (24h, venue-local). Needs availability_date. Pattern: ^[0-9]{2}:[0-9]{2}$.  |
| `availability_start_time_from` | string |  | Earliest start time HH:MM (24h, venue-local). Needs availability_date. Pattern: ^[0-9]{2}:[0-9]{2}$.  |

## Details

Returns a list of up to 20 Fresha venues near specified coordinates alongside matching services, pricing, and ratings. It requires geographic coordinates (`latitude` and `longitude`) and accepts free-text searches or structured taxonomy identifiers. When an availability date is supplied, it filters for venues with open slots and includes available appointment start times.

### Use cases

- Locate nearby salons or wellness spas matching a specific treatment category around geographic coordinates.
- Find venues within a city that offer immediate appointment openings on a designated date.
- Retrieve venue slugs to pass downstream to the venue details endpoint.
- Compare advertised starting prices and ratings across local service providers for a specific treatment.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fresha/venues-search-venues" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latitude": 40.7128, "longitude": -74.006, "query": "massage"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `availability_date` | string | No | Venue-local date, YYYY-MM-DD. Adds each matching service's available start times for that day and keeps only venues with availability. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `availability_start_time_from` | string | No | Earliest start time HH:MM (24h, venue-local). Needs availability_date. Pattern: ^[0-9]{2}:[0-9]{2}$. |
| `availability_start_time_to` | string | No | Latest start time HH:MM (24h, venue-local). Needs availability_date. Pattern: ^[0-9]{2}:[0-9]{2}$. |
| `cursor` | string | No | next_cursor from the previous page. |
| `fresha_verified_only` | boolean | No | Only Fresha-verified venues. Default false. |
| `has_deals` | boolean | No | Only venues with deals. Default false. |
| `latitude` | number | Yes | Search centre latitude (WGS84). Always required: without it the site geolocates the proxy exit. |
| `longitude` | number | Yes | Search centre longitude (WGS84). |
| `page_size` | number | No | Venues per page, 1-20 (default 20). |
| `query` | string | No | Free text: a treatment (`massage`), business type or venue name. Pass this and/or treatment_id. |
| `treatment_id` | string | No | Taxonomy id from autocomplete.taxonomy[].id: `tag:eyelash-extensions`, `category:massage` or a treatment type `treatment:eyebrows-and-eyelashes/hybrid-lash-extensions`. Prefer this over a free-text `query` for a precise treatment match: free text is fuzzy (`eyelash extensions` also matches hair extensions). Pattern: ^((tag/category/type):[a-z0-9]+(-[a-z0-9]+)*/treatment:[a-z0-9]+(-[a-z0-9]+)*/[a-z0-9]+(-[a-z0-9]+)*)$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability_date": null,
  "count": 20,
  "default_currency": "USD",
  "latitude": 40.7128,
  "longitude": -74.006,
  "next_cursor": "WzEuMCwzLjk1OTE0MjkzODkwMTI3NDQsMzIwNzA0NV0=",
  "observed_at_ms": 1798478250411,
  "price_note": "retail_price_formatted is the venue's advertised price (often a 'from' starting price); taxes and fees are not stated by the site.",
  "query": "massage",
  "resolved_treatment": null,
  "search_radius_km": 5,
  "source": "www.fresha.com",
  "total_count": 145,
  "treatment_id": null,
  "venues": [
    {
      "address": {
        "country_code": "US",
        "formatted": "Manhattan, New York",
        "latitude": 40.734073638916016,
        "longitude": -73.99177551269531
      },
      "business_type": "Massage",
      "distance_formatted": "1.6 mi",
      "distance_km": 2.652,
      "featured": false,
      "has_deals": false,
      "id": "1505285",
      "image_url": "https://images.fresha.com/locations/location-profile-images/1429502/2516110/b62890db-1e69-4b14-912c-6b64815e4b75-ChelseaHealingInc-US-NewYork-NewYork-Manhatt...",
      "is_fresha_verified": true,
      "is_new": false,
      "matching_service_count": 11,
      "name": "Chelsea Healing Inc.",
      "rating": 4.9,
      "rating_formatted": "4.9",
      "reviews_count": 905,
      "services": [
        {
          "available_start_times": [],
          "deal_price_formatted": null,
          "duration_caption": "1 hour",
          "has_more_available_start_times": false,
          "id": "s:17419367",
          "name": "Classic Lymphatic Drainage",
          "retail_price_formatted": "$78",
          "service_id": "17419367"
        }
      ],
      "slug": "chelsea-healing-inc-new-york-52-east-13th-street-ht1asshf",
      "url": "https://www.fresha.com/a/chelsea-healing-inc-new-york-52-east-13th-street-ht1asshf"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of matching venues found within the search radius. |
| `next_cursor` | Opaque pagination cursor string to pass into subsequent requests to retrieve the next page of results. |
| `venues[].name` | Commercial business name of the venue. |
| `venues[].slug` | Unique URL identifier for the venue, used to query detailed venue profiles. |
| `venues[].distance_km` | Straight-line distance from the search coordinates to the venue in kilometers. |
| `venues[].rating` | Average user rating score for the venue out of 5. |
| `venues[].services[].name` | Name of the individual service or treatment matching the search criteria. |
| `venues[].services[].retail_price_formatted` | Advertised base or starting price formatted with the venue's local currency symbol. |
| `venues[].services[].available_start_times` | List of available appointment start time strings returned when searching with an availability date. |

### Notes

- `latitude` and `longitude` are required coordinates in WGS84 decimal format.
- To obtain exact taxonomy matches for `treatment_id`, query [fresha/venues-autocomplete](venues-autocomplete.md) beforehand rather than relying on fuzzy free-text search.
- Retrieve complete business profiles and full service menus by passing `venues[].slug` to fresha/venues-venue-detail.
- Pagination is handled via the `cursor` parameter using the `next_cursor` value, with page sizes bounded between 1 and 20.
- Data comes from Fresha and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fresha/venues-search-venues.json`](../../../catalog/models/fresha/venues-search-venues.json) · Store page: https://www.sandbase.ai/model/fresha/venues-search-venues
