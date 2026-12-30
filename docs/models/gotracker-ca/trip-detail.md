# GO Tracker Trip Detail API: pricing, parameters and code examples

`gotracker-ca/trip-detail` · data API · GO Tracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/go-tracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gotracker-ca%2Ftrip-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

How late is trip 1620 at each stop, or when did a train reach a station.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gotracker-ca%2Ftrip-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gotracker-ca%2Ftrip-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gotracker-ca/trip-detail", "trip_number": "1614"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gotracker-ca/trip-detail', {'trip_number': '1614'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gotracker-ca/trip-detail", {
  "trip_number": "1614"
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
	result, err := c.Run(ctx, "gotracker-ca/trip-detail", sandbase.Params{
		"trip_number": "1614",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gotracker-ca/trip-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `trip_number` | string | yes | GO train trip number, e.g. 1620.  |

## Details

This API returns the stop-by-stop schedule and real-time operational status for a single GO train trip on the current service date. It requires a trip number string as input. The response details scheduled and actual times, delays in seconds, track assignments, and stop cancellation status across the route.

### Use cases

- Check how many seconds a specific train is delayed at each upcoming station along its route.
- Look up historical arrival and departure times for stations a train has already passed today.
- Verify assigned platform tracks and scheduled departure times for intermediate stops.
- Identify whether intermediate station stops have been cancelled or skipped on an active run.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gotracker-ca/trip-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"trip_number": "1614"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `trip_number` | string | Yes | GO train trip number, e.g. 1620. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "engine": "659",
  "name": "West Harbour GO 10:24 - Union Station 11:45",
  "observed_at_ms": 1798476760890,
  "service_date": "2026-12-28",
  "source_url": "https://www.gotracker.ca/gotracker/mobile/proxy/web/Schedule/Today/Trip/1614",
  "stops": [
    {
      "actual_arrival": null,
      "actual_departure": "10:24",
      "actual_track": null,
      "delay_seconds": 21,
      "is_cancelled": false,
      "is_stopping": true,
      "location_id": 5035,
      "name": "West Harbour GO",
      "order": 2,
      "revised_arrival": null,
      "scheduled_arrival": "10:24",
      "scheduled_departure": "10:24",
      "scheduled_track": "1",
      "updated_at": "2026-12-28T10:24:22.317"
    }
  ],
  "timezone": "America/Toronto",
  "trip_number": "1614",
  "updated_at": "2026-12-28T10:24:22.317"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `trip_number` | The trip identifier assigned to the GO train service. |
| `engine` | The locomotive engine number assigned to the train. |
| `service_date` | The operating date of the trip in YYYY-MM-DD format. |
| `stops[].name` | The station name for the scheduled stop. |
| `stops[].order` | The sequential stop order index along the train's route. |
| `stops[].scheduled_departure` | The planned departure time in local 24-hour HH:MM format. |
| `stops[].actual_departure` | The recorded departure time in HH:MM format, or null if the train has not departed. |
| `stops[].delay_seconds` | The recorded schedule variance at the stop, measured in seconds. |
| `stops[].scheduled_track` | The planned platform or track number at the station. |
| `stops[].is_cancelled` | Boolean flag indicating whether service to this stop has been cancelled. |

### Notes

- Trip numbers can be retrieved from endpoints such as [gotracker-ca/station-departures](station-departures.md) or [gotracker-ca/train-positions](train-positions.md).
- Time values use 24-hour HH:MM strings aligned with the America/Toronto timezone, and actual arrival or departure times return null for stops the train has not yet reached.
- Data reflects only the current operating day's service and updates as trains report station arrivals and departures.
- Data comes from GO Tracker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gotracker-ca/trip-detail.json`](../../../catalog/models/gotracker-ca/trip-detail.json) · Store page: https://www.sandbase.ai/model/gotracker-ca/trip-detail
