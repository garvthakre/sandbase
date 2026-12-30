# MSC shipment tracking and schedules Track Shipment API: pricing, parameters and code examples

`msc/track-shipment` · data API · MSC shipment tracking and schedules · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msc-shipment-tracking-and-schedules.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msc%2Ftrack-shipment#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Any 'where is my container / B/L' question.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msc%2Ftrack-shipment#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msc%2Ftrack-shipment#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msc/track-shipment", "tracking_number": "MSCU5285725"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msc/track-shipment', {'tracking_number': 'MSCU5285725'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msc/track-shipment", {
  "tracking_number": "MSCU5285725"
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
	result, err := c.Run(ctx, "msc/track-shipment", sandbase.Params{
		"tracking_number": "MSCU5285725",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msc/track-shipment` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `mode` | string |  | MSC's tracking mode: container_or_bl (trackingMode 0, default) or booking (trackingMode 1).  |
| `tracking_number` | string | yes | Container number (ISO 6346, e.g. MSCU5285725), bill of lading number (e.g. MEDUADB63037) or booking number. Case and whitespace are normalised. Pattern: ^[A-Za-z0-9 _-]+$.  |

## Details

This API retrieves shipment tracking information for Mediterranean Shipping Company (MSC) shipments using a container number, bill of lading number, or booking number. It returns the route summary, ports of load and discharge, transshipment locations, estimated time of arrival, and chronological event milestones per container. Event milestones include terminal locations, UN/LOCODE codes, handling details, and associated vessel specifications.

### Use cases

- Track the live handling status, current location, and discharge progress of an MSC shipping container.
- Retrieve the bill of lading number associated with a single container to discover all sibling containers traveling on the same shipment.
- Monitor vessel assignments, IMO numbers, and voyage details for ocean legs across intermediate transshipment hubs.
- Verify planned versus actual arrival dates at the destination port of discharge for logistics planning.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msc/track-shipment" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tracking_number": "MSCU5285725"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `mode` | string | No | MSC's tracking mode: container_or_bl (trackingMode 0, default) or booking (trackingMode 1). |
| `tracking_number` | string | Yes | Container number (ISO 6346, e.g. MSCU5285725), bill of lading number (e.g. MEDUADB63037) or booking number. Case and whitespace are normalised. Pattern: ^[A-Za-z0-9 _-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bills_of_lading": [
    {
      "bill_of_lading_number": "MEDUADB63037",
      "containers": [
        {
          "container_number": "MSCU5285725",
          "container_type": "40' HIGH CUBE",
          "delivered": false,
          "events": [
            {
              "date": "2026-12-23",
              "description": "Import Positioning In",
              "detail": [
                "LADEN"
              ],
              "facility": {
                "code": null,
                "code_type": null,
                "name": "MEDLOG POTI",
                "smdg": null
              },
              "intermediary_port_calls": [],
              "location": "POTI, GE",
              "order": 9,
              "un_locode": "GEPTI",
              "vessel": null
            }
          ],
          "latest_move": "POTI, GE",
          "pod_eta_date": null
        }
      ],
      "delivered": false,
      "final_pod_eta_date": null,
      "number_of_containers": 1,
      "port_of_discharge": "POTI, GE",
      "port_of_load": "NEW ORLEANS, US",
      "price_calculation_date": "2026-09-16",
      "shipped_from": "NEW ORLEANS, US",
      "shipped_to": "POTI, GE",
      "transshipments": [
        "GIOIA TAURO, IT"
      ]
    }
  ],
  "mode": "container_or_bl",
  "observed_at_ms": 1798441289465,
  "report_date": "2026-12-28",
  "results_label": "Tracking results provided by MSC on 28.12.2026 at 08:01 Central Europe Standard Time",
  "source_url": "https://www.msc.com/en/track-a-shipment",
  "tracking_number": "MSCU5285725",
  "tracking_type": "Container"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bills_of_lading[].bill_of_lading_number` | The MSC bill of lading identifier associated with the tracked shipment. |
| `bills_of_lading[].port_of_discharge` | The designated final port of discharge for the shipment, formatted as city and ISO country code. |
| `bills_of_lading[].transshipments[]` | Intermediate ports where cargo transfers between vessels, formatted as city and ISO country code. |
| `bills_of_lading[].containers[].container_number` | The ISO 6346 container identification number. |
| `bills_of_lading[].containers[].events[].date` | The local port date when the milestone event occurred, formatted as an ISO YYYY-MM-DD string. |
| `bills_of_lading[].containers[].events[].un_locode` | The 5-letter UN/LOCODE identifying the port or location where the milestone occurred. |
| `bills_of_lading[].containers[].events[].facility.smdg` | The terminal facility's SMDG terminal code, or null if unassigned. |
| `bills_of_lading[].containers[].events[].vessel.imo` | The International Maritime Organization (IMO) identification number of the carrying vessel. |
| `observed_at_ms` | Unix timestamp in milliseconds marking when the tracking data was retrieved. |

### Notes

- The `mode` parameter defaults to `container_or_bl` for container or B/L lookups, but must be explicitly set to `booking` when querying by an MSC booking reference.
- Input tracking numbers are normalized for case and whitespace, and accept alphanumeric characters, spaces, underscores, and hyphens (`^[A-Za-z0-9 _-]+$`).
- Dates in container event objects represent local port dates, whereas `results_label` provides MSC's tracking timestamp formatted in Central European Time.
- To look up prospective voyage timelines and port calls instead of live cargo, use [msc/search-sailing-schedule](search-sailing-schedule.md) or [msc/vessel-schedule](vessel-schedule.md).
- Data comes from MSC shipment tracking and schedules and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msc/track-shipment.json`](../../../catalog/models/msc/track-shipment.json) · Store page: https://www.sandbase.ai/model/msc/track-shipment
