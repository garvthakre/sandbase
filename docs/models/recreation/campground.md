# Recreation.gov Campground API: pricing, parameters and code examples

`recreation/campground` · data API · Recreation.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/recreation-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=recreation%2Fcampground#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details, rules and prices for a campground_id from `search`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fcampground#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fcampground#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "recreation/campground", "campground_id": "232447"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('recreation/campground', {'campground_id': '232447'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("recreation/campground", {
  "campground_id": "232447"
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
	result, err := c.Run(ctx, "recreation/campground", sandbase.Params{
		"campground_id": "232447",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/recreation/campground` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `campground_id` | string | yes | Recreation.gov campground id (digits), e.g. from `search`, or a pasted https://www.recreation.gov/camping/campgrounds/{id} URL.  |
| `include_rates` | boolean |  | Also fetch the seasonal rate table (one extra request).  |
| `next_available_from` | string |  | Also list the next available stay windows on or after this date (one extra request). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API retrieves comprehensive details for a specific Recreation.gov campground using its unique facility ID or public URL. It returns metadata such as geographic coordinates, operational rules, booking release schedules, amenities, aggregate visitor ratings, and seasonal base rates by site type. You can also optionally query upcoming available stay windows from a given date.

### Use cases

- Displaying campground amenities, contact info, and booking rules on a park detail page.
- Tracking future booking window release dates to alert users when new reservation slots open.
- Evaluating seasonal per-night base rates across different site types like tent or RV sites.
- Checking policy warnings, cancellation terms, and stay limits before initiating a booking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/recreation/campground" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"campground_id": "232447"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `campground_id` | string | Yes | Recreation.gov campground id (digits), e.g. from `search`, or a pasted https://www.recreation.gov/camping/campgrounds/{id} URL. |
| `include_rates` | boolean | No | Also fetch the seasonal rate table (one extra request). |
| `next_available_from` | string | No | Also list the next available stay windows on or after this date (one extra request). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "activities": [
    "Camping"
  ],
  "ada_access": "N",
  "addresses": [
    {
      "city": "Yosemite National Park",
      "country": "USA",
      "postal_code": "95389",
      "state": "CA",
      "street": [
        "PO BOX 577"
      ],
      "type": "mailing_address"
    }
  ],
  "alternate_names": "Yosemite National Park,The Valley",
  "amenities": [
    "Accessible Campsites"
  ],
  "booking_windows": {
    "current_release": {
      "bookable_through": "2027-05-14",
      "group_bookable_through": "2027-12-14",
      "group_release_time": "2026-12-28T10:00:00-05:00",
      "release_time": "2026-12-28T10:00:00-05:00",
      "sliding_through": "2027-05-28"
    },
    "next_release": {
      "bookable_through": "2027-06-14",
      "group_bookable_through": "2028-01-14",
      "group_release_time": "2027-01-15T10:00:00-05:00",
      "release_time": "2027-01-15T10:00:00-05:00",
      "sliding_through": "2027-06-28"
    }
  },
  "campground_id": "232447",
  "cancellation_policy": " Cancellations more than 48 hours in advance of arrival date only incur a $10 transaction fee.  Within 48 hours, $10 and the first night's fee are charged (E...",
  "city": "Yosemite National Park",
  "currency": "USD",
  "descriptions": [
    {
      "html": "For facility specific information, please call (209) 372-8502.",
      "title": "Contact Info"
    }
  ],
  "directions": "Take Highway 41 north from Fresno, Highway 140 east from Merced, or Highway 120 east from Manteca into Yosemite National Park. Follow signs to Yosemite Valle...",
  "email": null,
  "facility_type": "STANDARD",
  "fees_note": "Base use fees published by Recreation.gov, USD. The per-reservation fee and any taxes are unknown and not included.",
  "is_commercially_managed": false,
  "is_deactivated": false,
  "latitude": 37.7361111,
  "links": [
    {
      "description": "Yosemite Park Lodging",
      "title": "National Park Services Concessionaire",
      "type": "Other",
      "url": "http://www.yosemitepark.com/"
    }
  ],
  "longitude": -119.5625,
  "name": "Upper Pines Campground",
  "notices": [
    {
      "text": "<p><strong>You are responsible</strong> for reading the site alerts and booking a site that will accommodate your equipment.</p>\n",
      "type": "warning"
    }
  ],
  "observed_at_ms": 1798473193068,
  "org_code": "NPS",
  "org_id": "128",
  "parent_id": "2991",
  "phone": "(209)372-8502",
  "rates": [
    {
      "season_end": "2026-12-31",
      "season_name": "Peak Season",
      "season_start": "2026-01-01",
      "season_type": "Peak",
      "site_types": [
        {
          "deposit": 0,
          "holiday": 0,
          "per_night": 36,
          "per_person": 0,
          "site_type": "RV NONELECTRIC",
          "weekend": 0
        }
      ]
    }
  ],
  "rating": {
    "average_rating": 4.3840732910500355,
    "number_of_ratings": 4257,
    "star_counts": {
      "1": 122,
      "2": 168,
      "3": 371,
      "4": 888,
      "5": 2708
    }
  },
  "rules": [
    {
      "description": null,
      "end_date": null,
      "key": "allowMachineToken",
      "secondary_value": null,
      "start_date": null,
      "units": null,
      "value": 1
    }
  ],
  "source_url": "https://www.recreation.gov/camping/campgrounds/232447",
  "state": "California",
  "stay_limit": null,
  "time_zone": "America/Los_Angeles",
  "updated_at": "2026-11-06T19:39:35.749624837Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `campground_id` | The numeric ID string identifying the facility on Recreation.gov. |
| `booking_windows.current_release.release_time` | ISO 8601 timestamp with timezone offset indicating when the current reservation window became available. |
| `rates[].site_types[].per_night` | Base nightly fee for the specified site type, expressed as an integer in the currency indicated by the top-level currency field. |
| `rating.average_rating` | Mean visitor review score on a 5-point scale. |
| `rules[].description` | Human-readable explanation of specific reservation policies, such as batch release dates or modification limits. |
| `notices[].text` | HTML-formatted alert text containing operational, safety, or check-in instructions. |
| `latitude` | Latitude coordinate of the campground in decimal degrees. |
| `longitude` | Longitude coordinate of the campground in decimal degrees. |

### Notes

- The `campground_id` accepts numeric ID strings (obtainable via [recreation/search](search.md)) or full Recreation.gov campground URLs.
- The `next_available_from` parameter requires a date formatted as YYYY-MM-DD.
- Passing invalid or nonexistent IDs returns a `not_found` error.
- To view real-time space openings for individual sites within the facility, query [recreation/campground-availability](campground-availability.md).
- Data comes from Recreation.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/recreation/campground.json`](../../../catalog/models/recreation/campground.json) · Store page: https://www.sandbase.ai/model/recreation/campground
