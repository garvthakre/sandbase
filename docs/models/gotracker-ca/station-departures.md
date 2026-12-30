# GO Tracker Station Departures API: pricing, parameters and code examples

`gotracker-ca/station-departures` · data API · GO Tracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/go-tracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gotracker-ca%2Fstation-departures#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When is the next GO train from a station, is it late, and which track.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gotracker-ca%2Fstation-departures#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gotracker-ca%2Fstation-departures#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gotracker-ca/station-departures", "station": "OA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gotracker-ca/station-departures', {'station': 'OA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gotracker-ca/station-departures", {
  "station": "OA"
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
	result, err := c.Run(ctx, "gotracker-ca/station-departures", sandbase.Params{
		"station": "OA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gotracker-ca/station-departures` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `line` | string |  | Line code or name: BR Barrie, GT Kitchener, LE Lakeshore East, LW Lakeshore West, MI Milton, RH Richmond Hill, ST Stouffville.  |
| `station` | string | yes | Station code such as OA, or a station name such as 'Oakville GO' or 'Oakville'. lines lists every code.  |

## Details

This API provides live GO train departure board data for a specific station over roughly the next two hours, including track numbers, scheduled times, delays, and coach counts. It accepts a station code or name, along with an optional line code filter.

### Use cases

- Displaying upcoming departures and platform track assignments on physical digital signs at a GO station.
- Alerting commuters when their upcoming train from a local station is delayed or running on an altered platform.
- Showing remaining downstream stops and express status for trains approaching a passenger's boarding station.
- Surfacing active station-level and corridor service announcements alongside departure schedules.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gotracker-ca/station-departures" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"station": "OA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `line` | string | No | Line code or name: BR Barrie, GT Kitchener, LE Lakeshore East, LW Lakeshore West, MI Milton, RH Richmond Hill, ST Stouffville. |
| `station` | string | Yes | Station code such as OA, or a station name such as 'Oakville GO' or 'Oakville'. lines lists every code. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "departures": [
    {
      "coach_count": 12,
      "delay_minutes": 2,
      "destination": "Union",
      "direction": "Inbound",
      "direction_text": "Eastbound towards Union",
      "expected": "2026-12-28T11:03:24",
      "is_express": false,
      "line": "LW",
      "remarks": [],
      "scheduled": "2026-12-28T11:01:00",
      "scheduled_coach_count": 12,
      "status": null,
      "stops": [
        {
          "code": "OA",
          "name": "Oakville",
          "status": null
        }
      ],
      "track": "3",
      "trip_number": "1614"
    }
  ],
  "lines": [
    "LW"
  ],
  "messages": [
    {
      "category": "RAILCORRIDOR",
      "sub_category": "General",
      "text": "We are running on a Saturday schedule today for the statutory holiday.",
      "text_fr": "Nous suivons aujourd’hui l’horaire du samedi à l’occasion du jour férié."
    }
  ],
  "observed_at_ms": 1798473490421,
  "source_urls": [
    "https://www.gotracker.ca/gotracker/mobile/proxy/web/Messages/Signage/Rail/LW/OA"
  ],
  "station": {
    "code": "OA",
    "name": "Oakville GO"
  },
  "timezone": "America/Toronto"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of upcoming train departures returned for the station. |
| `departures[].delay_minutes` | The current departure delay relative to the schedule, measured in minutes. |
| `departures[].expected` | The estimated departure timestamp in ISO 8601 format. |
| `departures[].is_express` | A boolean indicating whether the trip skips certain standard stops along the route. |
| `departures[].stops[].code` | The two-letter station identifier code for each upcoming stop on the train's route. |
| `departures[].track` | The platform or track number assigned for boarding at the station. |
| `departures[].trip_number` | The unique numerical transit identifier for the specific train trip. |
| `messages[].text` | The plain-text English service announcement or safety advisory active for the corridor or station. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the live departure board data was captured. |

### Notes

- Stations can be specified using short two-letter codes (such as 'OA') or full names (such as 'Oakville GO'); use [gotracker-ca/lines](lines.md) to look up valid codes.
- An empty departures list indicates that no trains are scheduled to depart from the station within the upcoming two-hour window.
- For departures specifically departing from Toronto Union Station, use [gotracker-ca/union-departures](union-departures.md).
- Data comes from GO Tracker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gotracker-ca/station-departures.json`](../../../catalog/models/gotracker-ca/station-departures.json) · Store page: https://www.sandbase.ai/model/gotracker-ca/station-departures
