# Recreation.gov Campsite API: pricing, parameters and code examples

`recreation/campsite` · data API · Recreation.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/recreation-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=recreation%2Fcampsite#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full detail and open nights for one campsite_id from `campsites` or `campground_availability`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fcampsite#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fcampsite#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "recreation/campsite", "campsite_id": "105"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('recreation/campsite', {'campsite_id': '105'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("recreation/campsite", {
  "campsite_id": "105"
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
	result, err := c.Run(ctx, "recreation/campsite", sandbase.Params{
		"campsite_id": "105",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/recreation/campsite` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `campsite_id` | string | yes | Recreation.gov campsite id (digits), e.g. from `search`, or a pasted https://www.recreation.gov/camping/campsites/{id} URL.  |

## Details

The Recreation.gov Campsite API returns detailed specifications, rules, equipment restrictions, and published booking availability for a single campsite. It requires a numeric campsite ID or a direct Recreation.gov campsite URL as input. Unrecognized identifiers return a not_found error status.

### Use cases

- Verify maximum vehicle length and allowed equipment types before booking an RV site.
- Display check-in times, fire regulations, and accessibility features for a specific site.
- Inspect the full calendar list of unreserved nights across a campsite's published schedule.
- Confirm site-specific geographic coordinates, loop locations, and visitor capacity limits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/recreation/campsite" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"campsite_id": "105"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `campsite_id` | string | Yes | Recreation.gov campsite id (digits), e.g. from `search`, or a pasted https://www.recreation.gov/camping/campsites/{id} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability_summary": {
    "available_dates": [
      "2026-12-29"
    ],
    "first_date": "2026-12-18",
    "last_date": "2028-12-31",
    "nights_published": 745,
    "status_counts": {
      "available": 9,
      "closed": 6,
      "not_reservable": 0,
      "not_yet_released": 584,
      "open": 7,
      "other": 0,
      "reserved": 139
    }
  },
  "campground_id": "232447",
  "campground_source_url": "https://www.recreation.gov/camping/campgrounds/232447",
  "campsite_id": "105",
  "campsite_type": "STANDARD NONELECTRIC",
  "capacity_rating": "Single",
  "equipment_details": [
    {
      "code": "driveway_entry",
      "name": "Driveway Entry",
      "value": "Back-in"
    }
  ],
  "is_accessible": false,
  "latitude": 37.73799345,
  "longitude": -119.5643068,
  "loop": "Upper Pines",
  "max_people": 6,
  "min_people": 0,
  "name": "001",
  "notices": [
    {
      "text": "<p><strong>If arriving one or more days late, call (209) 372-8502; your reservation will be cancelled if we do not hear from you by 12 PM (Noon) PST on the d...",
      "type": "info"
    }
  ],
  "observed_at_ms": 1798473192992,
  "permitted_equipment": [
    {
      "max_length": 0,
      "name": "Tent"
    }
  ],
  "reserve_type": "Site-Specific",
  "site_details": [
    {
      "code": "campfire_allowed",
      "name": "Campfire Allowed",
      "value": "Yes"
    }
  ],
  "source_url": "https://www.recreation.gov/camping/campsites/105",
  "status": "Open",
  "type_of_use": "Overnight"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `campsite_id` | The unique numeric identifier of the campsite as a string. |
| `campground_id` | The identifier of the parent campground containing this campsite. |
| `campsite_type` | The classification of the site, such as STANDARD NONELECTRIC. |
| `is_accessible` | Boolean flag indicating whether the campsite meets accessibility standards. |
| `latitude` | The geographic latitude coordinate of the site in decimal degrees. |
| `longitude` | The geographic longitude coordinate of the site in decimal degrees. |
| `availability_summary.available_dates[]` | List of calendar dates in YYYY-MM-DD format where the site is currently available to book. |
| `availability_summary.status_counts` | Object detailing the total count of nights broken down by status, such as available, reserved, or not_yet_released. |
| `permitted_equipment[].max_length` | Maximum allowable equipment length in feet, where 0 indicates no length restriction applies. |
| `site_details[].value` | Specific campsite attribute values, such as check-in times or campfire allowances. |

### Notes

- The `campsite_id` parameter accepts raw digits (e.g., '105') or a full URL like `https://www.recreation.gov/camping/campsites/105`.
- Use [recreation/campsites](campsites.md) to discover valid site IDs within a campground, or [recreation/campground-availability](campground-availability.md) to view multi-site calendars.
- Passing an invalid or nonexistent identifier returns a `not_found` response.
- Data comes from Recreation.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/recreation/campsite.json`](../../../catalog/models/recreation/campsite.json) · Store page: https://www.sandbase.ai/model/recreation/campsite
