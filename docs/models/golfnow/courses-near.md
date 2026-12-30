# GolfNow US Courses Near API: pricing, parameters and code examples

`golfnow/courses-near` · data API · GolfNow US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/golfnow-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=golfnow%2Fcourses-near#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover courses near a place (coordinates from `suggest_locations`); then call `facility_tee_times` with a `facility_id`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Fcourses-near#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Fcourses-near#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "golfnow/courses-near", "latitude": 10, "longitude": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('golfnow/courses-near', {'latitude': 10, 'longitude': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("golfnow/courses-near", {
  "latitude": 10,
  "longitude": 10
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
	result, err := c.Run(ctx, "golfnow/courses-near", sandbase.Params{
		"latitude": 10,
		"longitude": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/golfnow/courses-near` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Play date, `YYYY-MM-DD`. Defaults to tomorrow (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page` | number |  | 0-based page (default 0).  |
| `holes` | string |  | `Any` (default), `9` or `18`.  |
| `players` | number |  | Number of players, 0 = any (default).  |
| `latitude` | number | yes | Latitude.  |
| `time_max` | number |  | Latest tee time as a half-hour slot: 48 = midnight (default 48).  |
| `time_min` | number |  | Earliest tee time as a half-hour slot: 0 = midnight, 14 = 7:00 AM (default 0).  |
| `longitude` | number | yes | Longitude.  |
| `page_size` | number |  | Courses per page, 1-50 (default 20).  |
| `radius_miles` | number |  | Search radius in miles, 1-255 (default 25).  |
| `hot_deals_only` | boolean |  | Only tee times the site flags as Hot Deals (default false).  |

## Details

The GolfNow US Courses Near API retrieves golf courses with available tee times around a specified latitude and longitude for a selected date. Results include course-level availability summaries such as price ranges, ratings, distances, and earliest or latest tee times. Requests require geographic coordinates, with optional filters for search radius, player count, time-of-day windows, and number of holes.

### Use cases

- Locating playable golf courses within a specified driving radius of a user's GPS coordinates.
- Filtering nearby courses by group size and round length (9 or 18 holes) for a specific date.
- Discovering facility IDs around a city to fetch specific tee times using [golfnow/facility-tee-times](facility-tee-times.md).
- Restricting nearby course searches strictly to listings with promotional Hot Deals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/golfnow/courses-near" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latitude": 10, "longitude": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Play date, `YYYY-MM-DD`. Defaults to tomorrow (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `holes` | string | No | `Any` (default), `9` or `18`. |
| `hot_deals_only` | boolean | No | Only tee times the site flags as Hot Deals (default false). |
| `latitude` | number | Yes | Latitude. |
| `longitude` | number | Yes | Longitude. |
| `page` | number | No | 0-based page (default 0). |
| `page_size` | number | No | Courses per page, 1-50 (default 20). |
| `players` | number | No | Number of players, 0 = any (default). |
| `radius_miles` | number | No | Search radius in miles, 1-255 (default 25). |
| `time_max` | number | No | Latest tee time as a half-hour slot: 48 = midnight (default 48). |
| `time_min` | number | No | Earliest tee time as a half-hour slot: 0 = midnight, 14 = 7:00 AM (default 0). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "country": "US",
  "courses": [],
  "date": "2026-12-29",
  "next_page": null,
  "no_results": {
    "message": "No tee times for the next 48 hours",
    "next_available_days_out": -1,
    "type": "HasNoTimes"
  },
  "observed_at_ms": 1798475834571,
  "page": 0,
  "page_size": 20,
  "radius_miles": 25,
  "source": "golfnow.com",
  "start_index": 0,
  "total": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of course objects returned in the current page. |
| `country` | Two-letter country code for the search region, such as US. |
| `courses` | List of golf course objects containing tee-time summaries and facility details. |
| `date` | The target play date in YYYY-MM-DD format. |
| `next_page` | Zero-based index of the next results page, or null if no further pages exist. |
| `no_results.message` | Human-readable explanation of why no courses or tee times were found. |
| `no_results.next_available_days_out` | Number of days from the requested date until the next available tee time, or -1 if unavailable. |
| `observed_at_ms` | Unix timestamp in milliseconds when the query was executed. |
| `radius_miles` | Search radius applied to the query in miles. |
| `total` | Total count of matching courses found across all pages. |

### Notes

- Coordinates can be obtained via [golfnow/suggest-locations](suggest-locations.md), and course listings yield facility IDs to use with [golfnow/facility-tee-times](facility-tee-times.md).
- Pagination uses a 0-based `page` parameter with a configurable `page_size` between 1 and 50.
- Time filters `time_min` and `time_max` accept integer half-hour slots from 0 (midnight) to 48 (end of day), where 14 corresponds to 7:00 AM.
- When no tee times are available, `courses` returns an empty array and `no_results` contains diagnostic details.
- Data comes from GolfNow US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/golfnow/courses-near.json`](../../../catalog/models/golfnow/courses-near.json) · Store page: https://www.sandbase.ai/model/golfnow/courses-near
