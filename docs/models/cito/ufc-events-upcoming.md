# Cito UFC Events Upcoming API: pricing, parameters and code examples

`cito/ufc-events-upcoming` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fufc-events-upcoming#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List scheduled UFC events and cards, soonest first, with venue and location.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-events-upcoming#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-events-upcoming#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/ufc-events-upcoming"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/ufc-events-upcoming', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/ufc-events-upcoming", {});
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
	result, err := c.Run(ctx, "cito/ufc-events-upcoming", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/ufc-events-upcoming` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `limit` | number |  | Rows to return, 1 to 100.  |

## Details

This API returns a paginated list of scheduled UFC fight cards ordered chronologically, starting with the soonest event. Each entry provides the event title, venue name, geographic location, local time zones, and UTC start timestamps. Requests accept optional pagination parameters to adjust the page index and number of records returned.

### Use cases

- Displaying an upcoming UFC schedule on a sports website or calendar widget.
- Scheduling automated notifications or reminders based on event start times.
- Extracting event IDs to query fight cards and match lineups via related bout endpoints.
- Cataloging event locations and venues for regional sports coverage or travel planning.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/ufc-events-upcoming" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page number, from 1. |
| `limit` | number | No | Rows to return, 1 to 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "events": [
    {
      "broadcastInfo": {},
      "city": "Dallas",
      "country": "United States",
      "currentBoutId": null,
      "dataAgeHours": 5.87,
      "dataFreshness": "2026-12-28T10:45:43.590Z",
      "dataId": "5a491000-1297-40ba-a2a9-22579e839f94",
      "eventDate": "2027-01-16",
      "eventDateLabel": "Sat, Jan 16, 2027",
      "eventTimeZone": "America/New_York",
      "eventWeekday": "Saturday",
      "freshnessStatus": "live",
      "hasStats": false,
      "id": "5a491000-1297-40ba-a2a9-22579e839f94",
      "isLive": false,
      "liveSince": null,
      "locationText": "American Airlines Center, Dallas United States",
      "shortTitle": "Rodriguez vs Garcia",
      "slug": "ufc-fight-night-january-16-2027",
      "startsAt": "2027-01-16T22:00:00.000Z",
      "state": "TX",
      "status": "scheduled",
      "title": "UFC Fight Night: Rodriguez vs Garcia",
      "venue": "American Airlines Center",
      "venueDate": "2027-01-16",
      "venueDateLabel": "Sat, Jan 16, 2027",
      "venueTimeZone": "America/Chicago",
      "venueWeekday": "Saturday",
      "warning": null
    }
  ],
  "hasNextPage": false,
  "limit": 25,
  "page": 1,
  "total": 10,
  "totalPages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `events[].id` | Unique identifier string for the scheduled UFC event. |
| `events[].title` | Full official title of the event. |
| `events[].startsAt` | Scheduled start date and time formatted as an ISO 8601 UTC string. |
| `events[].status` | Operational state of the event, such as 'scheduled'. |
| `events[].venue` | Name of the arena or facility hosting the event. |
| `events[].locationText` | Formatted string containing the venue name, city, and host country. |
| `events[].venueTimeZone` | IANA time zone identifier for the host venue, such as 'America/Chicago'. |
| `events[].isLive` | Boolean flag indicating whether the event is currently in progress. |
| `total` | Total number of upcoming events matching the query across all pages. |
| `hasNextPage` | Boolean indicating if there are subsequent pages of events. |

### Notes

- Pagination is configured using the 'page' parameter (minimum 1) and 'limit' parameter (between 1 and 100).
- Events are returned in ascending order by start date, showing the earliest scheduled card first.
- You can pass 'events[].id' to [cito/ufc-event-bouts](ufc-event-bouts.md) to retrieve individual fight matchups for a card, or use [cito/ufc-events-past](ufc-events-past.md) for historical events.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/ufc-events-upcoming.json`](../../../catalog/models/cito/ufc-events-upcoming.json) · Store page: https://www.sandbase.ai/model/cito/ufc-events-upcoming
