# FAA public records Airport Delays API: pricing, parameters and code examples

`faa/airport-delays` · data API · FAA public records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/faa-public-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=faa%2Fairport-delays#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check whether an airport has an active delay program or closure right now.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=faa%2Fairport-delays#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=faa%2Fairport-delays#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "faa/airport-delays"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('faa/airport-delays', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("faa/airport-delays", {});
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
	result, err := c.Run(ctx, "faa/airport-delays", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/faa/airport-delays` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `airport` | string |  | FAA/IATA airport identifier, e.g. EWR, BOS, SFO. Omit for every airport with an event.  |

## Details

This API returns real-time FAA National Airspace System (NAS) status events, including ground stops, ground delay programs, arrival and departure delays, closures, active NOTAMs, and runway configurations. You can query a single airport by its 3-letter FAA or IATA code, or omit the parameter to retrieve all airports currently experiencing an active event.

### Use cases

- Check whether a specific airport is currently under a ground stop or ground delay program.
- Monitor active airport closures and operational NOTAM restrictions across the National Airspace System.
- Inspect current arrival rates and active runway configurations for major transit hubs.
- Alert dispatch and flight operations teams to airport-level arrival and departure delays.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/faa/airport-delays" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `airport` | string | No | FAA/IATA airport identifier, e.g. EWR, BOS, SFO. Omit for every airport with an event. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "airport": null,
  "airports": [
    {
      "airport": "HNL",
      "arrival_delay": null,
      "closure": null,
      "deicing_reported": false,
      "departure_delay": null,
      "free_form": {
        "end_time": "2027-12-29T18:00:00Z",
        "issued_at": "2026-11-26T12:49:00Z",
        "notam": "!HNL 11/428 HNL AD AP CLSD TO F-35 VTOL 2611261248-2712291800",
        "notam_number": 428,
        "start_time": "2026-11-26T12:48:00Z",
        "text": "TO F-35 VTOL",
        "updated_at": "2026-11-26T12:52:22Z"
      },
      "ground_delay": null,
      "ground_stop": null,
      "has_delay": false,
      "is_closed": false,
      "latitude": 21.3325,
      "longitude": -157.9196,
      "name": "Honolulu International",
      "runway_config": {
        "arrival_rate": 40,
        "arrival_runways": "08L/04R",
        "departure_runways": "08R/08L/04L",
        "source_timestamp": "2026-12-27T20:21:16Z"
      }
    }
  ],
  "count": 4,
  "found": null,
  "observed_at_ms": 1798441140400,
  "source_url": "https://nasstatus.faa.gov/api/airport-events"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `airport` | The requested airport identifier passed in the query, or null when requesting all active airport events. |
| `count` | The total number of airports returned in the current response. |
| `found` | Indicates whether the requested airport had an active event; null on system-wide queries, or false if the queried airport has no active events. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the status data was recorded. |
| `airports[].airport` | The three-letter FAA or IATA identifier for the reporting airport, such as HNL or LAX. |
| `airports[].has_delay` | A boolean indicating whether the airport currently has an active delay program or event. |
| `airports[].is_closed` | A boolean indicating whether the airport is currently closed. |
| `airports[].free_form.notam` | The raw text string of the active Notice to Air Missions (NOTAM) associated with the event. |
| `airports[].runway_config.arrival_rate` | The airport's scheduled arrival acceptance rate as an integer count of aircraft per hour. |
| `airports[].runway_config.arrival_runways` | The identifiers of the runways currently configured for incoming aircraft arrivals. |

### Notes

- Airports without active events are omitted from system-wide responses; querying a specific airport that has no active delays will return found: false rather than an error.
- The airport request parameter accepts a 3-letter FAA/IATA code string, or an empty object {} to return all active events.
- Timestamps within event and runway configuration objects use ISO 8601 UTC format, while observed_at_ms is a millisecond Unix timestamp.
- To review temporary airspace restrictions alongside airport ground delays, use [faa/tfr-list](tfr-list.md).
- Data comes from FAA public records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/faa/airport-delays.json`](../../../catalog/models/faa/airport-delays.json) · Store page: https://www.sandbase.ai/model/faa/airport-delays
