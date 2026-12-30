# Campspot Get Park Availability API: pricing, parameters and code examples

`campspot/get-park-availability` · data API · Campspot · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/campspot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=campspot%2Fget-park-availability#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_parks or get_park, to see which site types and campsites a park has free for given dates and what they cost.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=campspot%2Fget-park-availability#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=campspot%2Fget-park-availability#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "campspot/get-park-availability", "park_id": 384}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('campspot/get-park-availability', {'park_id': 384})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("campspot/get-park-availability", {
  "park_id": 384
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
	result, err := c.Run(ctx, "campspot/get-park-availability", sandbase.Params{
		"park_id": 384,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/campspot/get-park-availability` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pets` | number |  | Pets.  |
| `adults` | number |  | Adults.  |
| `checkin` | string |  | Check-in date (park-local). Requires checkout. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `park_id` | number | yes | Numeric park id from search_parks, suggest_locations or get_park.  |
| `checkout` | string |  | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `children` | number |  | Children.  |

## Details

This endpoint returns available campsite types and individual campsites for a specified park, including pricing, amenities, and RV constraints. It requires a numeric park ID and can optionally take check-in and check-out dates along with party size details. When queried without dates, it lists site types with baseline rates evaluated against the current date.

### Use cases

- Check real-time campsite availability and total trip prices for a specific set of stay dates.
- Retrieve RV dimension and hookup specifications, such as maximum length and slideout limits, for individual spots.
- Determine why specific site types are unavailable by inspecting their reported failure reasons.
- Browse all site types, photos, and baseline nightly rates for a park before selecting travel dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/campspot/get-park-availability" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"park_id": 384}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `adults` | number | No | Adults. |
| `checkin` | string | No | Check-in date (park-local). Requires checkout. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `checkout` | string | No | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `children` | number | No | Children. |
| `park_id` | number | Yes | Numeric park id from search_parks, suggest_locations or get_park. |
| `pets` | number | No | Pets. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adults": 2,
  "available_count": 5,
  "checkin": null,
  "checkout": null,
  "children": 0,
  "count": 5,
  "nights": null,
  "observed_at_ms": 1798476588669,
  "park_id": 384,
  "pets": 0,
  "site_types": [
    {
      "accessible": false,
      "amenities": [
        "Air Conditioning"
      ],
      "availability": "AVAILABLE",
      "average_price_per_night": null,
      "average_price_per_night_without_discounts": null,
      "campsite_count": 3,
      "campsites": [
        {
          "amenities": [
            "Air Conditioning"
          ],
          "availability": "AVAILABLE",
          "failure_reasons": [],
          "id": 104272,
          "map_id": "campsiteID_126_",
          "name": "110",
          "preferred_site_type": "AVAILABLE",
          "rv": null
        }
      ],
      "category_code": "lodging",
      "description": "These cozy studio park model rentals include a queen bed to accommodate 2 guests. Our studio rentals also feature a dining table, cable TV, air conditioning,...",
      "failure_reasons": [],
      "id": 6386,
      "image_url": "https://images.campspot.com/eyJidWNrZXQiOiJjYW1wc3BvdC1wcm9kdWN0aW9uIiwia2V5IjoiMmYzMmQ4MDEtNzQ3Ny00MWRiLWIzMmMtNGIzOTJlNGI0ZDE0X3J2LWF1c3Rpbi1sb25lLXN0YXItM...",
      "lowest_baseline_price": 132,
      "name": "Studio Park Model Rental",
      "pet_friendly": false,
      "total_trip_price": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `park_id` | The unique numeric identifier for the park. |
| `available_count` | The number of site types currently available for booking. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the availability snapshot was recorded. |
| `site_types[].id` | The unique numeric identifier for the site type. |
| `site_types[].lowest_baseline_price` | The lowest starting price per night in the park's local currency unit. |
| `site_types[].total_trip_price` | The total calculated quote for the entire stay duration, or null when dates are not provided. |
| `site_types[].campsites[].id` | The unique numeric identifier for the specific physical campsite. |
| `site_types[].campsites[].name` | The site number or name assigned to the campsite within the park. |
| `site_types[].campsites[].rv.length_max` | The maximum supported RV length in feet for the campsite, or null if not applicable. |
| `site_types[].failure_reasons` | A list of strings explaining why the site type cannot be booked for the specified dates or party. |

### Notes

- Retrieve the required `park_id` using [campspot/search-parks](search-parks.md) or [campspot/get-park](get-park.md).
- Dates must use the `YYYY-MM-DD` format according to the park's local timezone; providing `checkin` requires providing `checkout` as well.
- When dates are omitted, `checkin`, `checkout`, `nights`, and `total_trip_price` return `null`, displaying only baseline prices.
- Data comes from Campspot and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/campspot/get-park-availability.json`](../../../catalog/models/campspot/get-park-availability.json) · Store page: https://www.sandbase.ai/model/campspot/get-park-availability
