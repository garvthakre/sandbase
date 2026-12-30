# MSC shipment tracking and schedules Search Sailing Schedule API: pricing, parameters and code examples

`msc/search-sailing-schedule` · data API · MSC shipment tracking and schedules · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msc-shipment-tracking-and-schedules.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msc%2Fsearch-sailing-schedule#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Planning a shipment: which MSC sailings connect two ports from a date, how long they take and when cargo must be at the terminal.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msc%2Fsearch-sailing-schedule#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msc%2Fsearch-sailing-schedule#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msc/search-sailing-schedule", "from_port": "78", "to_port": "GEPTI"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msc/search-sailing-schedule', {'from_port': '78', 'to_port': 'GEPTI'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msc/search-sailing-schedule", {
  "from_port": "78",
  "to_port": "GEPTI"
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
	result, err := c.Run(ctx, "msc/search-sailing-schedule", sandbase.Params{
		"from_port": "78",
		"to_port": "GEPTI",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msc/search-sailing-schedule` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to_port` | string | yes | Destination port: MSC port id or UN/LOCODE (e.g. GEPTI). Pattern: ^([0-9]{1,6}\|[A-Za-z]{5})$.  |
| `language` | string |  | Response language for labels (service names and messages stay as MSC posts them).  |
| `from_date` | string |  | Earliest departure date, YYYY-MM-DD; defaults to today (UTC). MSC rejects past dates (invalid_input). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from_port` | string | yes | Origin port: MSC port id (digits, e.g. 78) or UN/LOCODE (5 letters, e.g. USMSY). Pattern: ^([0-9]{1,6}\|[A-Za-z]{5})$.  |
| `include_port_calls` | boolean |  | Include every intermediate port call per leg (large).  |

## Details

Returns MSC point-to-point container shipping schedules between an origin and destination port starting from a specified departure date. The response includes direct and transhipment routes, sailing dates, operational cut-off deadlines, vessel details, estimated transit times, and estimated carbon emissions. It requires origin and destination ports supplied as numeric MSC port IDs or standard 5-letter UN/LOCODEs.

### Use cases

- Identify available MSC vessel departures connecting two ports on or after a target date.
- Calculate total transit time and carbon footprint estimates across alternative routes.
- Retrieve operational cargo hand-over cut-off deadlines including container yard and VGM cut-offs.
- Map transhipment connection points, intermediate port legs, and assigned feeder vessels.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msc/search-sailing-schedule" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"from_port": "78", "to_port": "GEPTI"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from_date` | string | No | Earliest departure date, YYYY-MM-DD; defaults to today (UTC). MSC rejects past dates (invalid_input). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `from_port` | string | Yes | Origin port: MSC port id (digits, e.g. 78) or UN/LOCODE (5 letters, e.g. USMSY). Pattern: ^([0-9]{1,6}/[A-Za-z]{5})$. |
| `include_port_calls` | boolean | No | Include every intermediate port call per leg (large). |
| `language` | string | No | Response language for labels (service names and messages stay as MSC posts them). |
| `to_port` | string | Yes | Destination port: MSC port id or UN/LOCODE (e.g. GEPTI). Pattern: ^([0-9]{1,6}/[A-Za-z]{5})$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "from_date": "2026-12-28",
  "from_port": {
    "facility": null,
    "name": "NEW ORLEANS",
    "port_id": 78,
    "un_locode": "USMSY"
  },
  "language": "en",
  "observed_at_ms": 1798441286877,
  "result_timestamp": "Search schedule results provided by MSC on 28.12.2026 at 08:01 Central Europe Standard Time",
  "route_count": 1,
  "routes": [
    {
      "co2_footprint": "2.0308 Tons",
      "estimated_departure": "2026-12-30T23:00:00",
      "is_direct": false,
      "port_of_discharge": {
        "facility": null,
        "name": "POTI",
        "port_id": 13,
        "un_locode": "GEPTI"
      },
      "port_of_loading": {
        "facility": null,
        "name": "NEW ORLEANS",
        "port_id": 78,
        "un_locode": "USMSY"
      },
      "route_header_id": 9301015,
      "routing_type": "Transhipment",
      "sailings": [
        {
          "co2_footprint": "2.0308 Tons",
          "cut_offs": {
            "container_yard": "Wed 23rd Dec 2026 16:00",
            "dangerous_cargo": "Tue 22nd Dec 2026 16:00",
            "reefer": "Wed 23rd Dec 2026 16:00",
            "shipping_instructions": "Tue 22nd Dec 2026 16:00",
            "verified_gross_mass": "Wed 23rd Dec 2026 12:00"
          },
          "estimated_arrival": "2027-01-29T12:30:00",
          "estimated_departure": "2026-12-30T23:00:00",
          "legs": [
            {
              "arrival_port": null,
              "co2_footprint": "0.8237 Tons",
              "departure_port": {
                "facility": "NAPOLEON AVENUE TERMINAL",
                "name": "NEW ORLEANS",
                "port_id": 78,
                "un_locode": "USMSY"
              },
              "estimated_arrival": null,
              "estimated_departure": "2026-12-30T23:00:00",
              "last_leg": false,
              "port_calls": [],
              "sequence": 1,
              "service_name": "MEDGULF SERVICE",
              "vessel": {
                "built_year": "2012",
                "flag": "LIBERIA",
                "flag_code": null,
                "imo": "9619452",
                "name": "MSC ARICA"
              },
              "voyage_number": "MG651E"
            }
          ],
          "total_transit_time": "30 days",
          "total_transit_time_hours": 720,
          "vessel_name": "MSC ARICA",
          "voyage_number": "MG651E"
        }
      ],
      "service_name": "MEDGULF SERVICE",
      "transit_time": "30 days",
      "transit_time_hours": 720
    }
  ],
  "sailing_count": 9,
  "source_url": "https://www.msc.com/en/search-a-schedule",
  "to_port": {
    "facility": null,
    "name": "POTI",
    "port_id": 13,
    "un_locode": "GEPTI"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `routes[].routing_type` | Indicates whether the route is direct or requires cargo transfer, such as 'Transhipment'. |
| `routes[].co2_footprint` | Estimated total carbon dioxide emissions for the cargo route, formatted as a quantity with units (e.g., '2.0308 Tons'). |
| `routes[].sailings[].estimated_departure` | Estimated departure date and time from the origin port in ISO 8601 format. |
| `routes[].sailings[].estimated_arrival` | Estimated arrival date and time at the final discharge port in ISO 8601 format. |
| `routes[].sailings[].total_transit_time_hours` | Total duration of the voyage between origin and destination expressed in integer hours. |
| `routes[].sailings[].cut_offs` | Terminal deadlines for documentation, dangerous goods, container yard gate-in, and verified gross mass (VGM) submission. |
| `routes[].sailings[].legs[].service_name` | Commercial name of the maritime liner service operating that specific voyage leg. |
| `routes[].sailings[].legs[].vessel.imo` | Seven-digit International Maritime Organization (IMO) identification number of the assigned vessel. |

### Notes

- Origin (`from_port`) and destination (`to_port`) accept either 5-letter UN/LOCODEs or internal numeric MSC port IDs, which can be validated using [msc/list-ports](list-ports.md).
- The `from_date` must be formatted as YYYY-MM-DD and cannot be in the past; past dates result in an `invalid_input` error.
- Setting `include_port_calls` to true populates intermediate stops within each voyage leg, which significantly increases response payload size.
- For ongoing tracking of existing containers on these vessels, use [msc/track-shipment](track-shipment.md).
- Data comes from MSC shipment tracking and schedules and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msc/search-sailing-schedule.json`](../../../catalog/models/msc/search-sailing-schedule.json) · Store page: https://www.sandbase.ai/model/msc/search-sailing-schedule
