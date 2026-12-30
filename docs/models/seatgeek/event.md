# SeatGeek Event API: pricing, parameters and code examples

`seatgeek/event` · data API · SeatGeek · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/seatgeek.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=seatgeek%2Fevent#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail for an event id from search_events, suggest or a pasted seatgeek.com event URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fevent#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fevent#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "seatgeek/event", "event_id": 18383561}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('seatgeek/event', {'event_id': 18383561})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("seatgeek/event", {
  "event_id": 18383561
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
	result, err := c.Run(ctx, "seatgeek/event", sandbase.Params{
		"event_id": 18383561,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/seatgeek/event` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A seatgeek.com event URL (https://seatgeek.com/{slug}-tickets/{type}/{date}/{id}); the trailing number is the event id.  |
| `event_id` | number |  | Numeric SeatGeek event id. Exactly one of event_id or url.  |

## Details

Returns detailed information for a single SeatGeek event, including schedule times, venue details, performers, seating map configuration, and cross-platform provider IDs. It also includes an aggregate ticket availability snapshot with listing counts and price statistics. The endpoint requires either a numeric SeatGeek event ID or a full SeatGeek event URL.

### Use cases

- Look up full event details using an ID returned from [seatgeek/search-events](search-events.md).
- Resolve a pasted SeatGeek event page URL into structured event and venue data.
- Monitor high-level ticket price ranges and listing counts for an upcoming event.
- Map an event to external ticketing platforms like StubHub using cross-referenced provider IDs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/seatgeek/event" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"event_id": 18383561}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `event_id` | number | No | Numeric SeatGeek event id. Exactly one of event_id or url. |
| `url` | string | No | A seatgeek.com event URL (https://seatgeek.com/{slug}-tickets/{type}/{date}/{id}); the trailing number is the event id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "all_in_price_on_event_page": true,
  "announce_date": "2026-07-16T00:00:00",
  "availability": {
    "average_price": 658,
    "highest_price": 19606,
    "listing_count": 841,
    "lowest_price": 161,
    "lowest_sg_base_price": 131,
    "median_price": 397,
    "ticket_count": 3980
  },
  "date_tbd": false,
  "datetime_local": "2027-03-25T13:35:00",
  "datetime_tbd": false,
  "datetime_utc": "2027-03-25T17:35:00",
  "description": "",
  "enddatetime_utc": "2027-03-25T18:35:00",
  "external_ids": [
    {
      "id": "162104785",
      "provider": "stubhub"
    }
  ],
  "id": 18383561,
  "is_open": false,
  "observed_at_ms": 1798442652614,
  "performers": [
    {
      "id": 8,
      "name": "New York Yankees",
      "primary": true,
      "slug": "new-york-yankees",
      "type": "mlb",
      "url": "https://seatgeek.com/new-york-yankees-tickets"
    }
  ],
  "sales_end_datetime_utc": "2027-03-25T18:35:00",
  "schedule_status": "as_originally_scheduled",
  "seating_map": {
    "is_ga": false,
    "is_mapped": true,
    "map_config_key": "v8-27717-11",
    "static_map_url": "https://static-maps.seatgeekimages.com/map/venue/27717/526a794a0c68b1184c9ce281d68da52d.png?width=512&height=512"
  },
  "short_title": "Blue Jays at Yankees",
  "source_url": "https://api.seatgeek.com/2/events/18383561?client_id=MTY2MnwxMzgzMzIwMTU4",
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
  "title": "Toronto Blue Jays at New York Yankees",
  "type": "mlb",
  "url": "https://seatgeek.com/new-york-yankees-tickets/3-25-2027-bronx-new-york-yankee-stadium/mlb/18383561",
  "venue": {
    "address": "1 East 161st Street",
    "city": "Bronx",
    "country": "US",
    "display_location": "Bronx, NY",
    "id": 8,
    "latitude": 40.8296,
    "longitude": -73.9262,
    "name": "Yankee Stadium",
    "postal_code": "10451",
    "slug": "yankee-stadium",
    "state": "NY",
    "timezone": "America/New_York",
    "url": "https://seatgeek.com/venues/yankee-stadium/tickets"
  },
  "visible_until_utc": "2027-03-25T18:35:00"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the SeatGeek event. |
| `title` | Full display title of the event. |
| `datetime_utc` | Event start time formatted as an ISO 8601 UTC timestamp. |
| `availability.lowest_price` | Lowest ticket price available across current listings, expressed in USD. |
| `availability.listing_count` | Total number of active ticket listings for the event. |
| `venue.name` | Name of the venue hosting the event. |
| `performers[].name` | Name of an artist, team, or performer participating in the event. |
| `external_ids[].provider` | Name of an external ticketing or sports data service, such as stubhub or sportradar. |
| `seating_map.static_map_url` | URL to a static PNG rendering of the venue seating layout for this event configuration. |

### Notes

- You must provide exactly one of `event_id` or `url` in the request body.
- If an invalid or unknown event identifier is provided, the request returns a `not_found` error.
- Ticket availability represents an aggregate snapshot across the event; individual row, section, and seat-level listings are not included.
- Initial event IDs can be discovered using [seatgeek/search-events](search-events.md) or [seatgeek/suggest](suggest.md).
- Data comes from SeatGeek and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/seatgeek/event.json`](../../../catalog/models/seatgeek/event.json) · Store page: https://www.sandbase.ai/model/seatgeek/event
