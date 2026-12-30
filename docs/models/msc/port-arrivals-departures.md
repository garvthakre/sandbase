# MSC shipment tracking and schedules Port Arrivals Departures API: pricing, parameters and code examples

`msc/port-arrivals-departures` · data API · MSC shipment tracking and schedules · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msc-shipment-tracking-and-schedules.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msc%2Fport-arrivals-departures#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What MSC vessels are due at a port in the coming days; port codes come from list_ports or tracking events.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msc%2Fport-arrivals-departures#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msc%2Fport-arrivals-departures#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msc/port-arrivals-departures", "port_code": "NLRTM"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msc/port-arrivals-departures', {'port_code': 'NLRTM'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msc/port-arrivals-departures", {
  "port_code": "NLRTM"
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
	result, err := c.Run(ctx, "msc/port-arrivals-departures", sandbase.Params{
		"port_code": "NLRTM",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msc/port-arrivals-departures` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `language` | string |  | Response language for labels (service names and messages stay as MSC posts them).  |
| `port_code` | string | yes | UN/LOCODE, e.g. USMSY. Pattern: ^[A-Za-z]{5}$.  |

## Details

This API retrieves upcoming MSC vessel arrivals and departures for a specified port using its UN/LOCODE. It provides vessel identification, voyage numbers, service line names, scheduled dates, and export cargo cut-off rules. An optional language parameter can be provided to set the label display language.

### Use cases

- Monitor scheduled MSC vessel arrivals at a destination port to coordinate drayage and warehouse intake.
- Check export cargo cut-offs, such as VGM and Gate-In deadlines, for upcoming departures.
- Identify which specific MSC services and voyages call at a target port in the coming days.
- Verify vessel details like IMO numbers and flags for port agency and terminal planning.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msc/port-arrivals-departures" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"port_code": "NLRTM"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Response language for labels (service names and messages stay as MSC posts them). |
| `port_code` | string | Yes | UN/LOCODE, e.g. USMSY. Pattern: ^[A-Za-z]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "arrival_count": 8,
  "arrivals": [
    {
      "arrival": "2026-12-25T20:00:00",
      "imo": "9933119",
      "port_name": "ROTTERDAM",
      "port_un_locode": "NLRTM",
      "service_name": "SILK SERVICE",
      "vessel_flag": "LR",
      "vessel_name": "ONE INTEGRITY",
      "vessel_year_built": 2023,
      "voyage_number": "011W"
    }
  ],
  "departure_count": 7,
  "departures": [
    {
      "cut_offs": [
        {
          "display": "Liaise with your local office",
          "type": "No Gate In Cut Off Found"
        }
      ],
      "departure": "2026-12-27T07:00:00",
      "imo": "9785483",
      "port_name": "ROTTERDAM",
      "port_un_locode": "NLRTM",
      "service_name": "NWC - USA - SAWC",
      "vessel_flag": "LR",
      "vessel_name": "MSC ALANYA",
      "vessel_year_built": 2021,
      "voyage_number": "NX652A"
    }
  ],
  "language": "en",
  "observed_at_ms": 1798441285712,
  "port_code": "NLRTM",
  "result_timestamp": "Search schedule results provided by MSC on 28.12.2026 at 08:01 Central Europe Standard Time",
  "source_url": "https://www.msc.com/en/search-a-schedule"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `arrival_count` | Total number of upcoming vessel arrivals returned for the port. |
| `arrivals[].arrival` | Scheduled arrival date and time in ISO 8601 format without timezone offset (YYYY-MM-DDTHH:MM:SS). |
| `arrivals[].imo` | Seven-digit International Maritime Organization (IMO) identification number of the arriving vessel. |
| `arrivals[].service_name` | Name of the MSC commercial shipping line or service route operating the call. |
| `arrivals[].voyage_number` | Voyage identifier assigned to the vessel for the specific journey. |
| `departure_count` | Total number of upcoming vessel departures returned for the port. |
| `departures[].departure` | Scheduled departure date and time in ISO 8601 format without timezone offset (YYYY-MM-DDTHH:MM:SS). |
| `departures[].cut_offs[].type` | Category of the cargo cut-off deadline, such as VGM Cut-off or Gate In Cut Off. |
| `departures[].cut_offs[].display` | Specific deadline rule or instructional message for the corresponding cut-off type. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the schedule data was captured. |

### Notes

- The required `port_code` parameter must be a 5-letter UN/LOCODE (e.g., NLRTM); valid codes can be obtained via [msc/list-ports](list-ports.md).
- A `not_found` result is returned both for invalid or unrecognized port codes and for valid ports that have no scheduled MSC calls.
- Detailed port-by-port rotations for a specific ship can be queried using [msc/vessel-schedule](vessel-schedule.md).
- Data comes from MSC shipment tracking and schedules and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msc/port-arrivals-departures.json`](../../../catalog/models/msc/port-arrivals-departures.json) · Store page: https://www.sandbase.ai/model/msc/port-arrivals-departures
