# Alaska Airlines Flight Status API: pricing, parameters and code examples

`alaskaair/flight-status` · data API · Alaska Airlines · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alaska-airlines.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alaskaair%2Fflight-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You know a flight number (`1`, `AS 505`) and a date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Fflight-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Fflight-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alaskaair/flight-status", "flight_number": "505"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alaskaair/flight-status', {'flight_number': '505'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alaskaair/flight-status", {
  "flight_number": "505"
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
	result, err := c.Run(ctx, "alaskaair/flight-status", sandbase.Params{
		"flight_number": "505",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alaskaair/flight-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Calendar date, YYYY-MM-DD. Defaults to today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `flight_number` | string | yes | Flight number, digits only (`505`) or with the carrier prefix (`AS 505`); the prefix is dropped because the status route is keyed by number. Pattern: ^(?:[A-Za-z]{2}\s*)?[0-9]{1,4}$.  |

## Details

This API returns real-time flight status and operational details for a specific Alaska Airlines or codeshare-operated flight on a given date. It provides information for each leg of the journey, including scheduled and estimated departure and arrival times, gates, terminals, baggage carousels, aircraft type, and cabin capacity metrics. Requests require a flight number and optionally accept a target date.

### Use cases

- Displaying gate assignments, terminals, and baggage carousel numbers to travelers on their day of travel.
- Tracking real-time departure and arrival delays for pickup coordination and itinerary monitoring.
- Checking first-class availability, upgrade waitlist sizes, and standby counts for elite status flyers.
- Identifying the assigned aircraft model and tail number for aviation tracking dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alaskaair/flight-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"flight_number": "505"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Calendar date, YYYY-MM-DD. Defaults to today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `flight_number` | string | Yes | Flight number, digits only (`505`) or with the carrier prefix (`AS 505`); the prefix is dropped because the status route is keyed by number. Pattern: ^(?:[A-Za-z]{2}\s*)?[0-9]{1,4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "any_cancels": false,
  "date": "2026-12-28",
  "flight_number": "505",
  "legs": [
    {
      "aircraft_name": "737-900",
      "aircraft_type": "737-900R",
      "arrival_delay": null,
      "arrival_gate": "N2",
      "arrival_on_time": null,
      "arrival_terminal": null,
      "baggage_carousel": "15",
      "boarding_time_local": "6:27 AM",
      "cancelled": false,
      "capacity": 178,
      "capacity_first": 16,
      "capacity_main": 162,
      "carrier_code": "AS",
      "carrier_name": "Alaska",
      "checked_in_first": 12,
      "checked_in_percent": 1,
      "codeshares": [
        {
          "carrier_code": "AS",
          "flight_number": "505"
        }
      ],
      "departure_date": "2026-12-28",
      "departure_delay": null,
      "departure_gate": "A2",
      "departure_on_time": null,
      "departure_terminal": "1",
      "destination": "SEA",
      "diverted_to": null,
      "duration_minutes": 373,
      "estimated_arrival_local": "12/28/2026 10:20:00 AM",
      "estimated_departure_local": "12/28/2026 07:07:00 AM",
      "first_class_seats_available": 2,
      "flight_number": "505",
      "is_hawaiian": false,
      "operating_airline_code": "AS",
      "operating_airline_name": "Alaska Airlines",
      "origin": "RDU",
      "returned_to_gate": null,
      "scheduled_arrival_local": "10:20 am",
      "scheduled_departure_local": "7:07 am",
      "standby_waitlist_count": 4,
      "status_criticality": "success",
      "status_explanation": null,
      "status_message": "On time"
    }
  ],
  "observed_at_ms": 1798441205278,
  "round_robin": false,
  "source": "alaskaair.com",
  "url": "https://www.alaskaair.com/status/505/2026-12-28"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `any_cancels` | Boolean indicating whether any leg in the queried flight is cancelled. |
| `legs[].origin` | Three-letter IATA airport code for the departure station. |
| `legs[].destination` | Three-letter IATA airport code for the arrival station. |
| `legs[].status_message` | Human-readable status summary for the flight leg, such as 'On time'. |
| `legs[].estimated_departure_local` | Estimated local departure date and time formatted as MM/DD/YYYY hh:mm:ss AM/PM. |
| `legs[].estimated_arrival_local` | Estimated local arrival date and time formatted as MM/DD/YYYY hh:mm:ss AM/PM. |
| `legs[].baggage_carousel` | Assigned baggage claim carousel identifier at the destination airport. |
| `legs[].tail_number` | Aircraft registration tail number assigned to the leg. |
| `legs[].capacity` | Total passenger seating capacity of the assigned aircraft. |
| `legs[].upgrade_waitlist_count` | Total number of passengers currently waitlisted for a cabin upgrade on this leg. |

### Notes

- The `flight_number` parameter accepts plain numbers (e.g., `505`) or values with airline prefixes (e.g., `AS 505`), as carrier prefixes are stripped automatically.
- The `date` parameter defaults to today (UTC) in YYYY-MM-DD format if omitted.
- To look up flight numbers between city pairs, use [alaskaair/schedule](schedule.md), or use [alaskaair/flight-statuses](flight-statuses.md) to check status across multiple flights at once.
- Data comes from Alaska Airlines and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alaskaair/flight-status.json`](../../../catalog/models/alaskaair/flight-status.json) · Store page: https://www.sandbase.ai/model/alaskaair/flight-status
