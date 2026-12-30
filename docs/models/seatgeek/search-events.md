# SeatGeek Search Events API: pricing, parameters and code examples

`seatgeek/search-events` · data API · SeatGeek · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/seatgeek.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=seatgeek%2Fsearch-events#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovery: find events for a team, artist, venue, place or date range, then pass an event id to event.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fsearch-events#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fsearch-events#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "seatgeek/search-events", "performer_slug": "new-york-yankees"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('seatgeek/search-events', {'performer_slug': 'new-york-yankees'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("seatgeek/search-events", {
  "performer_slug": "new-york-yankees"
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
	result, err := c.Run(ctx, "seatgeek/search-events", sandbase.Params{
		"performer_slug": "new-york-yankees",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/seatgeek/search-events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; use next_page from the previous call.  |
| `sort` | string |  | Result order. Default is the API's relevance order.  |
| `query` | string |  | Free-text search (team, artist, show, venue).  |
| `end_date` | string |  | Latest local event date, YYYY-MM-DD inclusive (datetime_local.lte). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `latitude` | number |  | Centre of a radius search; requires longitude.  |
| `per_page` | number |  | Results per page; the API caps at 100.  |
| `taxonomy` | string |  | Taxonomy name as the API uses it, e.g. concert, mlb, theater, comedy (taxonomies.name). Pattern: ^[a-z0-9_]+$.  |
| `venue_id` | number |  | Numeric SeatGeek venue id.  |
| `event_ids` | array |  | Explicit event ids to look up in bulk (1-50).  |
| `longitude` | number |  | Longitude.  |
| `start_date` | string |  | Earliest local event date, YYYY-MM-DD (datetime_local.gte). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `range_miles` | number |  | Radius in miles around latitude/longitude (default 30 when a centre is given).  |
| `performer_id` | number |  | Numeric SeatGeek performer id.  |
| `performer_slug` | string |  | Performer URL slug, e.g. new-york-yankees (from performer or search_performers). Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |

## Details

This API searches SeatGeek events across the United States and Canada by text query, performer, venue, geographic coordinates, explicit event IDs, taxonomy, or date range. Each result includes event IDs, venue details, start times, performer lists, and ticket availability snapshots. Queries require at least one filter parameter to return results.

### Use cases

- Find upcoming game and tour dates for a specific performer or sports team.
- Look up events happening within a defined radius around geographic coordinates.
- Retrieve all events scheduled at a specific venue using its venue ID.
- Monitor ticket counts and price ranges for events within a specific date window.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/seatgeek/search-events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"performer_slug": "new-york-yankees"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | No | Latest local event date, YYYY-MM-DD inclusive (datetime_local.lte). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `event_ids` | array<number> | No | Explicit event ids to look up in bulk (1-50). |
| `latitude` | number | No | Centre of a radius search; requires longitude. |
| `longitude` | number | No | Longitude. |
| `page` | number | No | 1-based page; use next_page from the previous call. |
| `per_page` | number | No | Results per page; the API caps at 100. |
| `performer_id` | number | No | Numeric SeatGeek performer id. |
| `performer_slug` | string | No | Performer URL slug, e.g. new-york-yankees (from performer or search_performers). Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `query` | string | No | Free-text search (team, artist, show, venue). |
| `range_miles` | number | No | Radius in miles around latitude/longitude (default 30 when a centre is given). |
| `sort` | string | No | Result order. Default is the API's relevance order. |
| `start_date` | string | No | Earliest local event date, YYYY-MM-DD (datetime_local.gte). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `taxonomy` | string | No | Taxonomy name as the API uses it, e.g. concert, mlb, theater, comedy (taxonomies.name). Pattern: ^[a-z0-9_]+$. |
| `venue_id` | number | No | Numeric SeatGeek venue id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "events": [
    {
      "all_in_price_on_event_page": true,
      "announce_date": "2026-09-04T00:00:00",
      "availability": {
        "average_price": 126,
        "highest_price": 11616,
        "listing_count": 502,
        "lowest_price": 50,
        "lowest_sg_base_price": 37,
        "median_price": 92,
        "ticket_count": 2449
      },
      "date_tbd": false,
      "datetime_local": "2027-02-19T13:07:00",
      "datetime_tbd": false,
      "datetime_utc": "2027-02-19T18:07:00",
      "enddatetime_utc": "2027-02-19T19:07:00",
      "id": 18560151,
      "is_open": false,
      "performers": [
        {
          "id": 17,
          "name": "Toronto Blue Jays",
          "primary": true,
          "slug": "toronto-blue-jays",
          "type": "mlb",
          "url": "https://seatgeek.com/toronto-blue-jays-tickets"
        }
      ],
      "schedule_status": "as_originally_scheduled",
      "short_title": "Spring Training: Yankees at Blue Jays (SS)",
      "status": "normal",
      "taxonomies": [
        {
          "id": 1000000,
          "name": "sports",
          "parent_id": null
        }
      ],
      "time_tbd": false,
      "timezone": "America/New_York",
      "title": "Spring Training: New York Yankees at Toronto Blue Jays (Split Squad)",
      "type": "mlb",
      "url": "https://seatgeek.com/toronto-blue-jays-tickets/2-19-2027-dunedin-florida-td-ballpark/mlb/18560151",
      "venue": {
        "address": "373 Douglas Ave.",
        "city": "Dunedin",
        "country": "US",
        "display_location": "Dunedin, FL",
        "id": 3936,
        "latitude": 28.0036,
        "longitude": -82.7868,
        "name": "TD Ballpark",
        "postal_code": "34698",
        "slug": "td-ballpark",
        "state": "FL",
        "timezone": "America/New_York",
        "url": "https://seatgeek.com/venues/td-ballpark/tickets"
      },
      "visible_until_utc": "2027-02-19T19:07:00"
    }
  ],
  "filters": {
    "end_date": null,
    "event_ids": null,
    "latitude": null,
    "longitude": null,
    "performer_id": null,
    "performer_slug": "new-york-yankees",
    "query": null,
    "range_miles": null,
    "sort": null,
    "start_date": null,
    "taxonomy": null,
    "venue_id": null
  },
  "geolocation": null,
  "next_page": 2,
  "observed_at_ms": 1798442663787,
  "page": 1,
  "per_page": 20,
  "returned": 20,
  "source_url": "https://api.seatgeek.com/2/events?client_id=MTY2MnwxMzgzMzIwMTU4&performers.slug=new-york-yankees&per_page=20&page=1",
  "total": 195
}
```

### Response fields

| Field | Meaning |
|---|---|
| `events[].id` | Unique numeric identifier for the event. |
| `events[].datetime_local` | Local event start date and time in ISO 8601 format. |
| `events[].availability.listing_count` | Total number of distinct ticket listings currently active on the marketplace. |
| `events[].availability.lowest_price` | Lowest ticket price available for the event, without currency metadata. |
| `events[].performers[].slug` | URL-friendly string identifier for the performer. |
| `events[].venue.id` | Unique numeric identifier for the venue where the event takes place. |
| `events[].venue.timezone` | IANA timezone identifier for the venue location. |
| `next_page` | Page number to use in the page parameter to fetch the next set of results, or null if on the last page. |
| `total` | Total number of events matching the supplied query filters. |

### Notes

- At least one filter parameter is required; empty queries will not execute.
- Dates for `start_date` and `end_date` must be formatted as YYYY-MM-DD.
- Pagination uses 1-based indexing with `page` and `per_page`, where `per_page` is capped at 100 results.
- Event IDs from the results can be passed directly to [seatgeek/event](event.md) for detailed single-event lookups.
- Data comes from SeatGeek and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/seatgeek/search-events.json`](../../../catalog/models/seatgeek/search-events.json) · Store page: https://www.sandbase.ai/model/seatgeek/search-events
