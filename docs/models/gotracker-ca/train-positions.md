# GO Tracker Train Positions API: pricing, parameters and code examples

`gotracker-ca/train-positions` · data API · GO Tracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/go-tracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gotracker-ca%2Ftrain-positions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Where is my GO train now, how late are trains on a line, or which trains are running.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gotracker-ca%2Ftrain-positions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gotracker-ca%2Ftrain-positions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gotracker-ca/train-positions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gotracker-ca/train-positions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gotracker-ca/train-positions", {});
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
	result, err := c.Run(ctx, "gotracker-ca/train-positions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gotracker-ca/train-positions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `line` | string |  | Line code or name: BR Barrie, GT Kitchener, LE Lakeshore East, LW Lakeshore West, MI Milton, RH Richmond Hill, ST Stouffville.  |

## Details

This API returns real-time geographic coordinates, movement status, and schedule adherence for active GO Transit trains across the network. It accepts an optional line code or line name to filter positions to a single rail corridor. If no line is specified, it returns all passenger trains currently running.

### Use cases

- Plot live train locations and movement states on a commuter transit map.
- Monitor delay durations in seconds for active trains along a selected rail line.
- Detect whether a specific trip is currently stopped at a station platform or moving between stops.
- Track equipment identifiers assigned to specific scheduled train trips.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gotracker-ca/train-positions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `line` | string | No | Line code or name: BR Barrie, GT Kitchener, LE Lakeshore East, LW Lakeshore West, MI Milton, RH Richmond Hill, ST Stouffville. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 11,
  "line": null,
  "observed_at_ms": 1798473490024,
  "source_url": "https://www.gotracker.ca/GoTracker/web/GODataAPIProxy.svc/TripLocation/Service/Lang/ALL/en",
  "timezone": "America/Toronto",
  "trains": [
    {
      "at_station": null,
      "delay_minutes": 1,
      "delay_note": null,
      "delay_seconds": 116,
      "destination": "Union Station",
      "destination_time": "11:35",
      "equipment": "621",
      "is_equipment_move": false,
      "is_express": false,
      "is_moving": true,
      "latitude": 43.6940651,
      "line": "GT",
      "line_name": "Kitchener",
      "longitude": -79.72848,
      "name": "Mount Pleasant GO 10:47 - Union Station 11:35",
      "origin": "Mount Pleasant GO",
      "origin_time": "10:47",
      "status": "On Time",
      "trip_number": "3414",
      "updated_at": "2026-12-28T10:57:45.56"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of active trains returned in the response. |
| `trains[].latitude` | Current latitude of the train in decimal degrees. |
| `trains[].longitude` | Current longitude of the train in decimal degrees. |
| `trains[].is_moving` | True if the train is currently in motion, or false if stopped. |
| `trains[].at_station` | Name of the station where the train is stopped, or null if the train is in transit. |
| `trains[].delay_seconds` | Schedule offset in seconds, where positive values denote delays and negative values denote early travel. |
| `trains[].trip_number` | Scheduled trip identifier as a numeric string. |
| `trains[].updated_at` | Local timestamp when the train position and status were last updated, in ISO 8601 format. |

### Notes

- The optional `line` parameter accepts two-letter codes (such as `BR`, `GT`, `LE`, `LW`, `MI`, `RH`, `ST`) or full line names (such as `Kitchener`).
- Between approximately 1:30 AM and 5:00 AM Toronto time, no scheduled trains run and the `trains` array returns empty.
- To view upcoming platform departures for a specific terminal, see [gotracker-ca/union-departures](union-departures.md).
- Data comes from GO Tracker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gotracker-ca/train-positions.json`](../../../catalog/models/gotracker-ca/train-positions.json) · Store page: https://www.sandbase.ai/model/gotracker-ca/train-positions
