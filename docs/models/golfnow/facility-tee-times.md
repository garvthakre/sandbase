# GolfNow US Facility Tee Times API: pricing, parameters and code examples

`golfnow/facility-tee-times` · data API · GolfNow US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/golfnow-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=golfnow%2Ffacility-tee-times#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Availability and displayed prices for a known `facility_id` on one day.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Ffacility-tee-times#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Ffacility-tee-times#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "golfnow/facility-tee-times", "facility_id": 877}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('golfnow/facility-tee-times', {'facility_id': 877})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("golfnow/facility-tee-times", {
  "facility_id": 877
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
	result, err := c.Run(ctx, "golfnow/facility-tee-times", sandbase.Params{
		"facility_id": 877,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/golfnow/facility-tee-times` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A golfnow.com facility URL (`/tee-times/facility/{id}-{slug}/search` or `/tee-times/facility/{id}/tee-time/{teeTimeId}`) instead of `facility_id`.  |
| `date` | string |  | Play date, `YYYY-MM-DD`. Defaults to tomorrow (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `holes` | string |  | `Any` (default), `9` or `18`.  |
| `limit` | number |  | Return at most this many tee times (earliest first). `total` still counts the whole day; default all.  |
| `players` | number |  | Number of players, 0 = any (default).  |
| `time_max` | number |  | Latest tee time as a half-hour slot: 48 = midnight (default 48).  |
| `time_min` | number |  | Earliest tee time as a half-hour slot: 0 = midnight, 14 = 7:00 AM (default 0).  |
| `facility_id` | number |  | GolfNow facility id, from `search_courses`, `courses_near` or a `/tee-times/facility/{id}-...` URL. Give this or `url`.  |
| `hot_deals_only` | boolean |  | Only tee times the site flags as Hot Deals (default false).  |

## Details

This API returns all available tee times and displayed pricing for a single golf facility on a specific date. It requires either a GolfNow facility ID or a facility search URL, and supports optional filters for player counts, hole options, and time intervals. All returned rates are for discovery purposes and do not hold or reserve tee times.

### Use cases

- Listing open morning tee times and advertised green fees for a specific course on an upcoming weekend.
- Filtering a facility's daily schedule to show only 18-hole tee times that accommodate a four-player group.
- Tracking discounted rates by isolating tee times flagged as Hot Deals for a target facility.
- Extracting per-player price breakdowns, including cart inclusions and mandatory transaction fees, for external display.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/golfnow/facility-tee-times" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facility_id": 877}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Play date, `YYYY-MM-DD`. Defaults to tomorrow (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `facility_id` | number | No | GolfNow facility id, from `search_courses`, `courses_near` or a `/tee-times/facility/{id}-...` URL. Give this or `url`. |
| `holes` | string | No | `Any` (default), `9` or `18`. |
| `hot_deals_only` | boolean | No | Only tee times the site flags as Hot Deals (default false). |
| `limit` | number | No | Return at most this many tee times (earliest first). `total` still counts the whole day; default all. |
| `players` | number | No | Number of players, 0 = any (default). |
| `time_max` | number | No | Latest tee time as a half-hour slot: 48 = midnight (default 48). |
| `time_min` | number | No | Earliest tee time as a half-hour slot: 0 = midnight, 14 = 7:00 AM (default 0). |
| `url` | string | No | A golfnow.com facility URL (`/tee-times/facility/{id}-{slug}/search` or `/tee-times/facility/{id}/tee-time/{teeTimeId}`) instead of `facility_id`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 14,
  "country": "US",
  "date": "2026-12-29",
  "facility": {
    "address": {
      "city": "Orlando",
      "country_code": "US",
      "line1": "549 West Par Street",
      "postal_code": "32804",
      "state": "Florida",
      "state_code": "FL"
    },
    "average_rating": 4.534,
    "course_statistics": null,
    "facility_id": 877,
    "is_active": true,
    "is_private": false,
    "latitude": 28.582455,
    "longitude": -81.386986,
    "name": "Dubsdread Golf Course",
    "phone": "407-246-2551",
    "product_review_id": 1028365,
    "review_count": 1761,
    "seo_name": "877-dubsdread-golf-course",
    "timezone_offset_hours": -5,
    "url": "https://www.golfnow.com/tee-times/facility/877-dubsdread-golf-course/search",
    "website": "http://www.golfdubsdread.com"
  },
  "facility_id": 877,
  "limit_reached": false,
  "max_daily_rate": {
    "amount": 75.99,
    "currency": "USD"
  },
  "min_daily_rate": {
    "amount": 38.04,
    "currency": "USD"
  },
  "no_results": null,
  "observed_at_ms": 1798478243840,
  "source": "golfnow.com",
  "tee_times": [
    {
      "currency": "USD",
      "detail_url": "https://www.golfnow.com/tee-times/facility/877/tee-time/-1057348589",
      "display_rate": {
        "amount": 60,
        "currency": "USD"
      },
      "facility_id": 877,
      "has_more_rates": true,
      "hole_options": "18/9",
      "is_reservation_restricted": false,
      "local_time": "2026-12-29T07:40:00",
      "max_rate": {
        "amount": 75.99,
        "currency": "USD"
      },
      "min_rate": {
        "amount": 45.99,
        "currency": "USD"
      },
      "player_rule": "One",
      "rates": [
        {
          "cart_included": true,
          "currency": "USD",
          "detail_url": "https://www.golfnow.com/tee-times/facility/877/tee-time/-1057348589",
          "due_at_course": 0,
          "due_online": 0,
          "greens_fee": 60,
          "holes": 18,
          "is_hot_deal": false,
          "name": "Resident",
          "percent_discount": 12,
          "player_rule": "One",
          "rate_id": -1057348589,
          "rate_set_type": "Course",
          "regular_price": 68,
          "sales_tax": 0,
          "tags": [],
          "taxes_and_fees": 0,
          "transaction_fees": 2.99,
          "transportation": "Cart Included"
        }
      ],
      "tee_time_id": -1057348589
    }
  ],
  "total": 14
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facility.facility_id` | Unique numeric identifier for the golf facility. |
| `min_daily_rate.amount` | Lowest base rate available across all tee times at the facility on the queried date. |
| `tee_times[].local_time` | Tee time start time in local ISO 8601 format (YYYY-MM-DDTHH:MM:SS). |
| `tee_times[].display_rate.amount` | Advertised rate for the tee time in the currency specified by the currency field. |
| `tee_times[].player_rule` | Allowed booking group sizes for the tee time, such as One, OneTwo, or all player slots. |
| `tee_times[].rates[].cart_included` | Boolean flag indicating whether golf cart usage is included in the rate. |
| `tee_times[].rates[].greens_fee` | Base greens fee portion of the rate per golfer. |
| `total` | Total number of tee times matching the criteria for the full day, regardless of the limit parameter. |

### Notes

- You must provide either `facility_id` or a GolfNow facility `url`; identifiers can be found using [golfnow/search-courses](search-courses.md) or [golfnow/courses-near](courses-near.md).
- Dates must be provided in `YYYY-MM-DD` format and default to tomorrow in UTC if omitted.
- The `time_min` and `time_max` parameters use half-hour index integers ranging from 0 (midnight) to 48 (following midnight), where 14 represents 7:00 AM.
- Setting `limit` truncates the returned `tee_times` array to the earliest slots, while `total` remains the true count of all matching times for the day.
- Data comes from GolfNow US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/golfnow/facility-tee-times.json`](../../../catalog/models/golfnow/facility-tee-times.json) · Store page: https://www.sandbase.ai/model/golfnow/facility-tee-times
