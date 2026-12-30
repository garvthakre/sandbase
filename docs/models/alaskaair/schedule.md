# Alaska Airlines Schedule API: pricing, parameters and code examples

`alaskaair/schedule` · data API · Alaska Airlines · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alaska-airlines.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alaskaair%2Fschedule#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find which flights operate between two airports on a date (no prices).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Fschedule#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Fschedule#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alaskaair/schedule", "destination": "LAX", "origin": "SEA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alaskaair/schedule', {'destination': 'LAX', 'origin': 'SEA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alaskaair/schedule", {
  "destination": "LAX",
  "origin": "SEA"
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
	result, err := c.Run(ctx, "alaskaair/schedule", sandbase.Params{
		"destination": "LAX",
		"origin": "SEA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alaskaair/schedule` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Calendar date, YYYY-MM-DD. Defaults to today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `limit` | number |  | Maximum number of itineraries to return, in the site's order.  |
| `origin` | string | yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$.  |
| `destination` | string | yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$.  |

## Details

Returns all nonstop and connecting flight schedules sold by Alaska Airlines between an origin and destination airport on a given date. It requires 3-letter IATA codes for origin and destination, and accepts an optional departure date in YYYY-MM-DD format. Each result includes departure and arrival times in UTC with local timezones, aircraft models, segment details, and live status information when available.

### Use cases

- Look up all scheduled Alaska Airlines flights and connections operating between two airports on a travel date.
- Inspect aircraft models and operating carriers assigned to specific routes.
- Determine meal service codes across cabin classes for scheduled flights.
- Verify whether a scheduled flight on a given date has active delay or cancellation flags.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alaskaair/schedule" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"destination": "LAX", "origin": "SEA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Calendar date, YYYY-MM-DD. Defaults to today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `destination` | string | Yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$. |
| `limit` | number | No | Maximum number of itineraries to return, in the site's order. |
| `origin` | string | Yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 45,
  "date": "2026-12-28",
  "destination": "LAX",
  "flights": [
    {
      "aircraft": [
        "7M9"
      ],
      "arrival_time": "2026-12-28T16:44:00.000Z",
      "arrival_timezone": "America/Los_Angeles",
      "brand": "AS",
      "carriers": [
        {
          "code": "AS",
          "name": "Alaska"
        }
      ],
      "connecting_cities": [],
      "connecting_city_names": null,
      "departure_time": "2026-12-28T14:00:00.000Z",
      "departure_timezone": "America/Los_Angeles",
      "destination": "LAX",
      "destination_name": "Los Angeles, CA",
      "flight_number": "AS 524",
      "meals": {
        "coach": "None",
        "first": "B"
      },
      "origin": "SEA",
      "origin_name": "Seattle, WA",
      "segments": [
        {
          "arrival_time": "2026-12-28T16:44:00.000Z",
          "arrival_timezone": "America/Los_Angeles",
          "departure_time": "2026-12-28T14:00:00.000Z",
          "departure_timezone": "America/Los_Angeles"
        }
      ],
      "status": {
        "cancelled": false,
        "delayed": false,
        "diverted": false,
        "estimated_arrival": "2026-12-28T08:44:00-08:00",
        "estimated_departure": "2026-12-28T06:00:00-08:00",
        "status": "scheduled"
      },
      "status_url": "https://www.alaskaair.com/status/524/2026-12-28",
      "stops": 0,
      "weekly_schedule": [
        false
      ]
    }
  ],
  "observed_at_ms": 1798441208392,
  "origin": "SEA",
  "source": "alaskaair.com",
  "total": 45,
  "url": "https://www.alaskaair.com/schedule/results?from=SEA&to=LAX&date=2026-12-28"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of itineraries returned in the response array. |
| `flights[].flight_number` | Marketing airline code and flight number string, such as AS 524. |
| `flights[].departure_time` | Scheduled departure time represented as an ISO 8601 UTC timestamp. |
| `flights[].arrival_timezone` | IANA timezone identifier for the destination airport. |
| `flights[].aircraft[]` | IATA aircraft equipment code, such as 7M9 or 7M8. |
| `flights[].stops` | Total count of intermediate stops in the itinerary. |
| `flights[].meals` | Object detailing meal service codes available for coach and first class. |
| `flights[].status.status` | Current operational status string of the flight, such as scheduled. |
| `flights[].weekly_schedule[]` | Array of boolean flags indicating operational service across the days of the week. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the schedule data was recorded. |

### Notes

- Origin and destination inputs must be 3-letter IATA station codes; invalid or unknown codes return a not_found error.
- Valid airport pairs without scheduled service on the requested date return an empty flights array.
- The date parameter defaults to the current UTC date if omitted and must follow the YYYY-MM-DD format.
- To retrieve ticket pricing for these itineraries, query [alaskaair/fare-search](fare-search.md), or use [alaskaair/flight-status](flight-status.md) for detailed gate and terminal updates on a specific flight.
- Data comes from Alaska Airlines and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alaskaair/schedule.json`](../../../catalog/models/alaskaair/schedule.json) · Store page: https://www.sandbase.ai/model/alaskaair/schedule
