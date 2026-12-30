# Cito Ufc Events Past API: pricing, parameters and code examples

`cito/ufc-events-past` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fufc-events-past#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List completed UFC events, newest first.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-events-past#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-events-past#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/ufc-events-past"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/ufc-events-past', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/ufc-events-past", {});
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
	result, err := c.Run(ctx, "cito/ufc-events-past", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/ufc-events-past` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `limit` | number |  | Rows to return, 1 to 100.  |

## Details

This API returns a paginated list of completed UFC events ordered from newest to oldest. Each record includes event identifiers, schedule timestamps, location details, and data freshness metrics. Requests accept optional parameters to specify the page number and result limit.

### Use cases

- Displaying historical UFC event archives on sports media platforms.
- Fetching past event identifiers to query bout-level results with [cito/ufc-event-bouts](ufc-event-bouts.md).
- Tracking historical event distribution by country, city, and venue.
- Auditing past fight card schedules and venue local start times.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/ufc-events-past" \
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
      "city": "Las Vegas",
      "country": "United States",
      "currentBoutId": null,
      "dataAgeHours": 54.86,
      "dataFreshness": "2026-12-26T09:47:02.441Z",
      "dataId": "fa2fca260beeb9c0",
      "eventDate": "2026-12-12",
      "eventDateLabel": "Sat, Dec 12, 2026",
      "eventTimeZone": "America/New_York",
      "eventWeekday": "Saturday",
      "freshnessStatus": "cached",
      "hasStats": true,
      "id": "db421fc1-05eb-47de-be41-21f2c5c313ec",
      "isLive": false,
      "liveSince": null,
      "locationText": "T-Mobile Arena, Las Vegas United States",
      "shortTitle": "UFC 335",
      "slug": "ufc-335",
      "startsAt": "2026-12-12T22:00:00.000Z",
      "state": "NV",
      "status": "completed",
      "title": "UFC 335: Oliveira vs. Lopes",
      "venue": "T-Mobile Arena",
      "venueDate": "2026-12-12",
      "venueDateLabel": "Sat, Dec 12, 2026",
      "venueTimeZone": "America/Los_Angeles",
      "venueWeekday": "Saturday",
      "warning": "Using cached data"
    }
  ],
  "hasNextPage": true,
  "limit": 25,
  "page": 1,
  "total": 919,
  "totalPages": 37
}
```

### Response fields

| Field | Meaning |
|---|---|
| `events[].id` | Unique UUID string identifying the completed UFC event. |
| `events[].title` | Full promotional title of the event, including card number or headlining fighters. |
| `events[].slug` | URL-friendly string identifier for the event. |
| `events[].status` | Completion state of the event, such as 'completed'. |
| `events[].startsAt` | Scheduled event start time as an ISO 8601 UTC timestamp. |
| `events[].venue` | Name of the stadium or arena where the event took place. |
| `events[].hasStats` | Boolean indicating whether detailed fight and bout statistics are recorded for the event. |
| `page` | Current page number returned in the response, starting at 1. |
| `totalPages` | Total number of available pages given the current limit. |
| `total` | Total count of past UFC events recorded across all pages. |

### Notes

- Pagination is controlled using `page` (starting at 1) and `limit` (accepting values from 1 to 100).
- The default response returns 25 items per page when the `limit` parameter is omitted.
- Use the event `id` value with [cito/ufc-event-bouts](ufc-event-bouts.md) to retrieve the fight results and individual bout cards for that event.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/ufc-events-past.json`](../../../catalog/models/cito/ufc-events-past.json) · Store page: https://www.sandbase.ai/model/cito/ufc-events-past
