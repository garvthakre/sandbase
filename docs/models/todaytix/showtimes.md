# TodayTix Showtimes API: pricing, parameters and code examples

`todaytix/showtimes` · data API · TodayTix · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/todaytix.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=todaytix%2Fshowtimes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Availability and prices per performance for a show id; filter by date window to keep pages small.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=todaytix%2Fshowtimes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=todaytix%2Fshowtimes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "todaytix/showtimes", "show_id": 25598}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('todaytix/showtimes', {'show_id': 25598})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("todaytix/showtimes", {
  "show_id": 25598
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
	result, err := c.Run(ctx, "todaytix/showtimes", sandbase.Params{
		"show_id": 25598,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/todaytix/showtimes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A todaytix.com show page URL instead of show_id.  |
| `limit` | number |  | Performances per page.  |
| `offset` | number |  | 0-based offset into the (date-filtered) list; use next_offset.  |
| `date_to` | string |  | Keep performances on or before this local date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `show_id` | number |  | Numeric TodayTix show id (from search_shows or the show page URL /{region}/shows/{id}-{slug}). Exactly one of show_id or url.  |
| `date_from` | string |  | Keep performances on or after this local date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `include_no_inventory` | boolean |  | Also list performances the site reports without any tickets (default true); false asks the site for performances with inventory only.  |

## Details

This API returns scheduled performance showtimes and current ticketing snapshots for a single TodayTix production. It requires either a numeric show ID or a TodayTix show page URL, with optional date filtering and offset pagination. Responses include local dates, entry times, regular ticket pricing tiers, seat counts, and Rush or Lottery booking windows.

### Use cases

- Check ticket availability and starting prices across all upcoming dates for a specific show.
- Monitor active Rush ticket purchase windows and prices for day-of-show performances.
- Inspect available price bands and maximum contiguous seat counts for a given timeslot.
- Filter a show's performance calendar within a defined YYYY-MM-DD date range to feed booking widgets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/todaytix/showtimes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"show_id": 25598}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | No | Keep performances on or after this local date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Keep performances on or before this local date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `include_no_inventory` | boolean | No | Also list performances the site reports without any tickets (default true); false asks the site for performances with inventory only. |
| `limit` | number | No | Performances per page. |
| `offset` | number | No | 0-based offset into the (date-filtered) list; use next_offset. |
| `show_id` | number | No | Numeric TodayTix show id (from search_shows or the show page URL /{region}/shows/{id}-{slug}). Exactly one of show_id or url. |
| `url` | string | No | A todaytix.com show page URL instead of show_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "date_from": null,
  "date_to": null,
  "fees": "unknown",
  "include_no_inventory": true,
  "limit": 50,
  "next_offset": null,
  "observed_at_ms": 1798476556574,
  "offset": 0,
  "returned": 9,
  "show_id": 25598,
  "showtimes": [
    {
      "admission_type": "TIMED",
      "datetime": "2026-12-28T19:00:00-05:00",
      "day_of_week": "MONDAY",
      "daypart": "EVENING",
      "days_out": 0,
      "epoch": 1798502400,
      "id": 2461806,
      "local_date": "2026-12-28",
      "local_time": "19:00",
      "lottery_tickets": null,
      "regular_tickets": {
        "availability_level": "LOW",
        "available_until": "2026-12-28T17:55:00-05:00",
        "discount_percent": 0,
        "fee_text": null,
        "has_no_booking_fee": false,
        "has_promotion": false,
        "low_price": {
          "currency": "USD",
          "display": "$288",
          "value": 288
        },
        "low_price_face_value": {
          "currency": "USD",
          "display": "$288",
          "value": 288
        },
        "max_contiguous_seats": 7,
        "max_tickets": 8,
        "min_tickets": 1,
        "price_bands": [
          {
            "face_value": {
              "currency": "USD",
              "display": "$288",
              "value": 288
            },
            "max_contiguous_seats": 2,
            "price": {
              "currency": "USD",
              "display": "$288",
              "value": 288
            },
            "seats_available": 2
          }
        ],
        "promotion_label": null,
        "savings_message": null,
        "seats_available": 20
      },
      "rush_tickets": {
        "available_after": "2026-12-28T09:00:00-05:00",
        "available_until": "2026-12-28T16:40:00-05:00",
        "banner_text": "$49 Rush tickets",
        "low_price": {
          "currency": "USD",
          "display": "$49",
          "value": 49
        },
        "max_tickets": 2,
        "min_tickets": 1
      },
      "special_performance_info": [],
      "status": "available",
      "ticket_protection_available": false
    }
  ],
  "source_url": "https://api.todaytix.com/api/v2/shows/25598/showtimes?includeNoInventory=true",
  "total": 9
}
```

### Response fields

| Field | Meaning |
|---|---|
| `showtimes[].id` | The unique numeric identifier for the scheduled performance. |
| `showtimes[].datetime` | The local start time of the performance formatted as an ISO 8601 string including the UTC offset. |
| `showtimes[].regular_tickets.low_price.value` | The lowest available regular ticket price as an integer in the show's local currency. |
| `showtimes[].regular_tickets.seats_available` | The total number of regular tickets currently available for purchase for this performance. |
| `showtimes[].regular_tickets.max_contiguous_seats` | The highest number of adjacent seats that can be booked together for this showtime. |
| `showtimes[].regular_tickets.price_bands[]` | The inventory breakdown by price tier, detailing face value, active price, and remaining seat counts. |
| `showtimes[].rush_tickets.available_after` | ISO 8601 timestamp marking when Rush ticket purchasing opens, or null if Rush is not available. |
| `showtimes[].regular_tickets.available_until` | ISO 8601 timestamp indicating when ticket sales close for the performance. |
| `next_offset` | The 0-based offset number to provide in the next request to fetch the following page of showtimes, or null if on the last page. |

### Notes

- Exactly one of `show_id` or `url` is required; show IDs can be retrieved via [todaytix/search-shows](search-shows.md) or [todaytix/show](show.md).
- Dates passed to `date_from` and `date_to` must strictly use the local `YYYY-MM-DD` pattern.
- Seat-level section details are not provided in the response data; seat counts are aggregated into price bands.
- Setting `include_no_inventory` to false excludes sold-out performances where the venue has zero available tickets.
- Data comes from TodayTix and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/todaytix/showtimes.json`](../../../catalog/models/todaytix/showtimes.json) · Store page: https://www.sandbase.ai/model/todaytix/showtimes
