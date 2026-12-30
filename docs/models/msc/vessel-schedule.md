# MSC shipment tracking and schedules Vessel Schedule API: pricing, parameters and code examples

`msc/vessel-schedule` · data API · MSC shipment tracking and schedules · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msc-shipment-tracking-and-schedules.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msc%2Fvessel-schedule#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Where a vessel is and where it calls next; IMO numbers come from list_vessels, tracking events or sailing schedules.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msc%2Fvessel-schedule#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msc%2Fvessel-schedule#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msc/vessel-schedule", "imo": "9720500"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msc/vessel-schedule', {'imo': '9720500'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msc/vessel-schedule", {
  "imo": "9720500"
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
	result, err := c.Run(ctx, "msc/vessel-schedule", sandbase.Params{
		"imo": "9720500",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msc/vessel-schedule` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `imo` | string | yes | IMO number, 7 digits. Pattern: ^[0-9]{7}$.  |
| `language` | string |  | Response language for labels (service names and messages stay as MSC posts them).  |

## Details

This API retrieves the current port-call rotation, active location, and basic profile of an MSC-operated vessel. It requires a seven-digit IMO number to look up the vessel, along with an optional language code for descriptive labels.

### Use cases

- Identify whether a specific vessel is currently berthed or in transit.
- Look up planned arrival and departure dates for upcoming ports in a vessel's rotation.
- Map vessel voyage numbers and service names to specific port legs.
- Verify vessel registry metadata such as vessel name, flag, and build year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msc/vessel-schedule" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"imo": "9720500"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `imo` | string | Yes | IMO number, 7 digits. Pattern: ^[0-9]{7}$. |
| `language` | string | No | Response language for labels (service names and messages stay as MSC posts them). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "imo": "9720500",
  "language": "en",
  "observed_at_ms": 1798441288775,
  "port_calls": [
    {
      "arrival": "2026-11-21T06:48:00",
      "departure": "2026-11-23T13:36:00",
      "is_current_location": false,
      "port_name": "PORT LOUIS",
      "service_name": "AUSTRALIA EXPRESS",
      "un_locode": "MUPLU",
      "voyage_number": "MA641A"
    }
  ],
  "result_timestamp": "Search schedule results provided by MSC on 28.12.2026 at 08:01 Central Europe Standard Time",
  "source_url": "https://www.msc.com/en/search-a-schedule",
  "vessel": {
    "built_year": "2016",
    "flag": "PORTUGAL",
    "flag_code": null,
    "imo": "9720500",
    "name": "MSC SASHA"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `vessel.name` | Registered commercial name of the vessel. |
| `vessel.built_year` | Four-digit year the vessel was constructed. |
| `port_calls[].port_name` | Common name of the calling port. |
| `port_calls[].un_locode` | Five-character UN/LOCODE identifying the port location. |
| `port_calls[].arrival` | Scheduled or actual arrival date and time in local port time without timezone offset. |
| `port_calls[].departure` | Scheduled or actual departure date and time in local port time without timezone offset. |
| `port_calls[].is_current_location` | Boolean flag indicating whether the vessel is currently situated at this port call. |
| `port_calls[].voyage_number` | MSC voyage identifier assigned to this scheduled leg. |
| `observed_at_ms` | Snapshot retrieval time expressed as a Unix epoch timestamp in milliseconds. |

### Notes

- The imo parameter must be an exact 7-digit numeric string matching the vessel's official IMO number.
- Vessel IMO identifiers can be looked up using [msc/list-vessels](list-vessels.md) or obtained from shipment milestones via [msc/track-shipment](track-shipment.md).
- All arrival and departure timestamps are given in the local time of the respective port, without explicit UTC offset indicators.
- Data comes from MSC shipment tracking and schedules and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msc/vessel-schedule.json`](../../../catalog/models/msc/vessel-schedule.json) · Store page: https://www.sandbase.ai/model/msc/vessel-schedule
