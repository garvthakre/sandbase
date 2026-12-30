# GO Tracker Union Departures API: pricing, parameters and code examples

`gotracker-ca/union-departures` · data API · GO Tracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/go-tracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gotracker-ca%2Funion-departures#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which platform is my GO train at Union, or what leaves Union next on a line.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gotracker-ca%2Funion-departures#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gotracker-ca%2Funion-departures#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gotracker-ca/union-departures"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gotracker-ca/union-departures', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gotracker-ca/union-departures", {});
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
	result, err := c.Run(ctx, "gotracker-ca/union-departures", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gotracker-ca/union-departures` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `line` | string |  | Line code or name: BR Barrie, GT Kitchener, LE Lakeshore East, LW Lakeshore West, MI Milton, RH Richmond Hill, ST Stouffville.  |
| `limit` | number |  | Most departures to return.  |

## Details

This API returns upcoming live GO train departures from Union Station in Toronto. It provides line details, scheduled departure times, boarding statuses, platform assignments, coach counts, and route stops. Requests can be filtered by specific rail lines and capped with a result limit.

### Use cases

- Check the assigned departure platform and boarding status for an upcoming train at Union Station.
- Display a real-time departure board for a specific line like Lakeshore West or Kitchener.
- Identify whether the next departing train is an express service or makes all local stops.
- Monitor train lengths by comparing active coach counts against scheduled coach counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gotracker-ca/union-departures" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Most departures to return. |
| `line` | string | No | Line code or name: BR Barrie, GT Kitchener, LE Lakeshore East, LW Lakeshore West, MI Milton, RH Richmond Hill, ST Stouffville. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 13,
  "departures": [
    {
      "coach_count": 12,
      "is_express": true,
      "line": "LW",
      "line_name": "Lakeshore West",
      "platform": "5 & 6",
      "scheduled": "2026-12-28T11:09:00",
      "scheduled_coach_count": 10,
      "status": "Proceed",
      "stops": [
        "Express To"
      ],
      "trip_number": "1965"
    }
  ],
  "line": null,
  "observed_at_ms": 1798473492895,
  "source_url": "https://www.gotracker.ca/gotracker/mobile/proxy/web/Messages/DeparturesWithCoachCount/UN",
  "timezone": "America/Toronto",
  "total": 13,
  "updated_at": "2026-12-28T10:58:12.8710788-05:00"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of departure records included in the current response. |
| `departures[].line` | The two-letter code identifying the rail line, such as 'LW' for Lakeshore West or 'GT' for Kitchener. |
| `departures[].scheduled` | The scheduled departure date and time formatted in ISO 8601 local time without an explicit offset. |
| `departures[].platform` | The assigned platform number or numbers, or null if the track has not yet been posted. |
| `departures[].status` | The current boarding instruction, showing values such as 'Proceed' or 'Wait'. |
| `departures[].is_express` | Boolean indicating whether the train operates as an express service bypassing certain stops. |
| `departures[].coach_count` | The actual number of rail cars currently assigned to the train. |
| `departures[].stops[]` | Ordered list of station stops or service markers served by the departing train. |
| `departures[].trip_number` | The transit agency's identifier string for the specific train trip. |
| `updated_at` | The timestamp when the departure board was last refreshed, including an offset from UTC. |

### Notes

- You can filter results using standard line codes like 'BR', 'GT', 'LE', 'LW', 'MI', 'RH', and 'ST', or leave the parameter empty to return all lines.
- The platform field remains null until boarding track assignments are finalized, at which point status changes from 'Wait' to 'Proceed'.
- For departures outside of Union Station, use [gotracker-ca/station-departures](station-departures.md), or query [gotracker-ca/trip-detail](trip-detail.md) using the trip_number for route-level tracking.
- Data comes from GO Tracker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gotracker-ca/union-departures.json`](../../../catalog/models/gotracker-ca/union-departures.json) · Store page: https://www.sandbase.ai/model/gotracker-ca/union-departures
