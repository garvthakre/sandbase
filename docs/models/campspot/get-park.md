# Campspot Park Details API: pricing, parameters and code examples

`campspot/get-park` · data API · Campspot · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/campspot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=campspot%2Fget-park#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details for a park found through search_parks, suggest_locations, list_parks' booking slugs or a pasted https://www.campspot.com/book/{slug} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=campspot%2Fget-park#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=campspot%2Fget-park#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "campspot/get-park", "slug": "rayfordcrossing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('campspot/get-park', {'slug': 'rayfordcrossing'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("campspot/get-park", {
  "slug": "rayfordcrossing"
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
	result, err := c.Run(ctx, "campspot/get-park", sandbase.Params{
		"slug": "rayfordcrossing",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/campspot/get-park` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A https://www.campspot.com/book/{slug} URL.  |
| `slug` | string |  | Booking slug: the path segment of https://www.campspot.com/book/{slug}. Marketplace /park/{aggregator_slug} slugs are not accepted by the booking API. Pattern: ^[A-Za-z0-9-]{1,120}$.  |
| `park_id` | number |  | Numeric park id (from search_parks or suggest_locations). Exactly one of park_id, slug or url.  |

## Details

The Campspot Get Park API returns comprehensive profile data for an individual campground or RV resort, including location coordinates, contact details, site categories, amenities, policies, and imagery. It accepts an identifier via a numeric park ID, a booking slug, or a direct Campspot booking URL.

### Use cases

- Displaying campground overview pages with rules, check-in windows, and contact information.
- Evaluating supported RV types and power amperage hookups before booking.
- Reviewing cancellation and refund policies formatted in HTML.
- Mapping park locations and accessing hosted park map URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/campspot/get-park" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "rayfordcrossing"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `park_id` | number | No | Numeric park id (from search_parks or suggest_locations). Exactly one of park_id, slug or url. |
| `slug` | string | No | Booking slug: the path segment of https://www.campspot.com/book/{slug}. Marketplace /park/{aggregator_slug} slugs are not accepted by the booking API. Pattern: ^[A-Za-z0-9-]{1,120}$. |
| `url` | string | No | A https://www.campspot.com/book/{slug} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "29321 S. Plum Creek Drive, Spring, TX 77386",
  "age_categories": [
    {
      "index": 0,
      "name": "Adults"
    }
  ],
  "aggregator_slug": "rayford-crossing-rv-resort",
  "amenities": [
    "20-Amp"
  ],
  "booking_url": "https://www.campspot.com/book/rayfordcrossing",
  "campsite_categories": [
    {
      "checkin_time": null,
      "checkout_time": null,
      "code": "lodging",
      "description": "Rentals",
      "id": 1939,
      "name": "Lodging"
    }
  ],
  "checkin_time": "1:00pm",
  "checkout_time": "12:00pm",
  "city": "Spring",
  "closed_dates": [
    {
      "end_date": "2027-09-01",
      "end_utc": "2027-09-01T05:00:00Z",
      "start_date": "2019-01-01",
      "start_utc": "2019-01-01T06:00:00Z"
    }
  ],
  "country_code": "US",
  "currency_unit": "USD",
  "description": "2024 CAMPSPOT AWARDS WINNER: Top Campgrounds for Long-Term Stays! \n\nDiscover a luxury RV resort minutes from The Woodlands, Houston, and Conroe, Texas. Enjoy...",
  "discounts": [],
  "display_name": "Rayford Crossing RV Resort",
  "facebook_url": null,
  "images": {
    "background": "https://images.campspot.com/eyJidWNrZXQiOiJjYW1wc3BvdC1wcm9kdWN0aW9uIiwia2V5IjoiYmFja2dyb3VuZC1yYXlmb3JkY3Jvc3NpbmcuanBnIiwiZWRpdHMiOnsicmVzaXplIjp7IndpZHRoI...",
    "logo": "https://images.campspot.com/eyJidWNrZXQiOiJjYW1wc3BvdC1wcm9kdWN0aW9uIiwia2V5IjoiMjI5NGI1MTUtZTA2Mi00Y2Q5LThkZGUtNmIxNDM3ZjY4ZTc4X1pCWkFpZ21nLnBuZyIsImVkaXRzI...",
    "main": "https://images.campspot.com/eyJidWNrZXQiOiJjYW1wc3BvdC1wcm9kdWN0aW9uIiwia2V5IjoiYjkwNDk2ZGItYzk3OC00MTBlLWI0NDMtNjkwNGNlZmExMzQ3X3JheWZvcmQtY3Jvc3NpbmctcnYtc...",
    "slideshow": [
      "https://images.campspot.com/eyJidWNrZXQiOiJjYW1wc3BvdC1wcm9kdWN0aW9uIiwia2V5IjoiYjkwNDk2ZGItYzk3OC00MTBlLWI0NDMtNjkwNGNlZmExMzQ3X3JheWZvcmQtY3Jvc3NpbmctcnYtc..."
    ]
  },
  "latitude": 30.11116,
  "legacy_aggregator_slugs": [],
  "legal_name": "Rayford RV, LLC",
  "longitude": -95.414299,
  "map_url": "https://park-maps.campspot.com/7eb5e73f-5c69-4aa0-8492-20a84ecca462",
  "name": "Rayford Crossing RV Resort",
  "nearby_activities": [
    {
      "additional_cost": false,
      "id": 5410,
      "name": "Biking"
    }
  ],
  "observed_at_ms": 1798476583287,
  "online_cancellation_enabled": false,
  "online_check_in_enabled": false,
  "organization_id": 176,
  "overall_rating": 4.6,
  "park_features": [
    {
      "additional_cost": true,
      "id": 13911,
      "name": "Arcade"
    }
  ],
  "park_id": 303,
  "park_url": "https://www.campspot.com/park/rayford-crossing-rv-resort",
  "pets_allowed": true,
  "phone": "2812988008",
  "policies": [
    {
      "html": "<p>Cancellation Policy</p><p>Daily/Weekly RV Cancellation Policy: $25 cancellation fee, no refund 48 hours. prior to check-in, no refund on Holiday weekends....",
      "name": "Cancellation Policy",
      "route": "cancellation-policy"
    }
  ],
  "postal_code": "77386",
  "ratings_count": 12,
  "rv_slideouts": [
    {
      "label": "None",
      "value": 0
    }
  ],
  "rv_types": [
    "Motorhome"
  ],
  "slug": "rayfordcrossing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `park_id` | Unique integer identifier for the park. |
| `slug` | Booking path slug used in direct booking URLs. |
| `latitude` | Geographic latitude coordinate in decimal degrees. |
| `longitude` | Geographic longitude coordinate in decimal degrees. |
| `campsite_categories[]` | List of site types offered by the park, such as RV sites or lodging, including unique IDs and internal codes. |
| `closed_dates[]` | Date ranges when the park is unavailable for booking, with ISO 8601 UTC timestamps. |
| `policies[]` | Campground guidelines such as cancellation and refund policies, containing HTML-formatted descriptions. |
| `park_features[].additional_cost` | Boolean flag indicating whether a specific on-site feature incurs an extra charge. |
| `overall_rating` | Average user review score on a 5-point scale. |

### Notes

- Requests require exactly one of `park_id`, `slug`, or `url`.
- The `slug` parameter only accepts booking slugs (like those from `https://www.campspot.com/book/{slug}`); marketplace slugs from `/park/{aggregator_slug}` are not accepted.
- Park identifiers and slugs can be discovered via [campspot/search-parks](search-parks.md) or [campspot/list-parks](list-parks.md).
- Data comes from Campspot and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/campspot/get-park.json`](../../../catalog/models/campspot/get-park.json) · Store page: https://www.sandbase.ai/model/campspot/get-park
