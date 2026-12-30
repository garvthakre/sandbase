# FlightStats Flight Status API: pricing, parameters and code examples

`flightstats/flight-status` · data API · FlightStats · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/flightstats.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flightstats%2Fflight-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Status, delay, gate or diversion of a specific flight.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flightstats%2Fflight-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flightstats%2Fflight-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flightstats/flight-status", "flight": "BA285"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flightstats/flight-status', {'flight': 'BA285'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flightstats/flight-status", {
  "flight": "BA285"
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
	result, err := c.Run(ctx, "flightstats/flight-status", sandbase.Params{
		"flight": "BA285",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flightstats/flight-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Local departure date, YYYY-MM-DD, from seven days back to three ahead. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `flight` | string | yes | IATA airline code and number, e.g. UA862 or BA 285. Airlines FlightStats lists under a starred duplicate code keep the star: BS*147 (US-Bangla), 2A*, VQ*.  |

## Details

This API retrieves flight status, schedule updates, terminal and gate assignments, and aircraft details for a specified flight number. It requires an IATA flight designator and accepts an optional departure date. When no date is supplied, it returns flights spanning yesterday, today, and tomorrow in UTC, identifying the instance closest to the current time.

### Use cases

- Display real-time departure gates and terminal assignments on airport transfer apps.
- Monitor flight delays and status changes to automate traveler itinerary alerts.
- Check whether an inbound flight has landed or diverted before sending ground transportation.
- Identify marketing codeshares and operating carriers for a specific scheduled flight.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flightstats/flight-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"flight": "BA285"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Local departure date, YYYY-MM-DD, from seven days back to three ahead. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `flight` | string | Yes | IATA airline code and number, e.g. UA862 or BA 285. Airlines FlightStats lists under a starred duplicate code keep the star: BS*147 (US-Bangla), 2A*, VQ*. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "current_flight_id": 1427323261,
  "date": null,
  "flights": [
    {
      "aircraft": {
        "iata": "388",
        "name": "Airbus A380-800 Passenger"
      },
      "airline": {
        "iata": "BA",
        "name": "British Airways"
      },
      "arrival": {
        "baggage": null,
        "city": "San Francisco",
        "country": "US",
        "gate": null,
        "iata": "SFO",
        "latest_kind": "actual",
        "latest_time": "2026-12-27T15:07:00",
        "latest_time_utc": "2026-12-27T23:07:00Z",
        "name": "San Francisco International Airport",
        "scheduled_time": "2026-12-27T14:55:00",
        "scheduled_time_utc": "2026-12-27T22:55:00Z",
        "terminal": "INTL",
        "timezone": "America/Los_Angeles"
      },
      "arrival_delay_minutes": 12,
      "codeshares": [
        "AA6996"
      ],
      "departure": {
        "baggage": null,
        "city": "London",
        "country": "GB",
        "gate": "C56",
        "iata": "LHR",
        "latest_kind": "actual",
        "latest_time": "2026-12-27T11:42:00",
        "latest_time_utc": "2026-12-27T11:42:00Z",
        "name": "London Heathrow Airport",
        "scheduled_time": "2026-12-27T11:45:00",
        "scheduled_time_utc": "2026-12-27T11:45:00Z",
        "terminal": "5",
        "timezone": "Europe/London"
      },
      "departure_delay_minutes": 0,
      "diverted_airport": null,
      "diverted_to_origin": null,
      "duration": "11h 25m",
      "flight": "BA285",
      "flight_id": 1427185414,
      "operated_by": null,
      "status": "landed",
      "status_description": "On time",
      "status_text": "Arrived",
      "tracker_url": "https://www.flightstats.com/v2/flight-tracker/BA/285?year=2026&month=12&date=27&flightId=1427185414"
    }
  ],
  "observed_at_ms": 1798437669483,
  "query": "BA285",
  "source_url": "https://www.flightstats.com/v2/flight-tracker/BA/285?year=2026&month=12&date=28&flightId=1427323261"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `current_flight_id` | Internal identifier for the flight instance occurring nearest to the current UTC time when no date is specified. |
| `flights[].status` | Operational state of the flight, such as 'scheduled' or 'landed'. |
| `flights[].departure.gate` | Departure gate identifier at the origin airport, or null if unassigned. |
| `flights[].departure.terminal` | Departure terminal at the origin airport. |
| `flights[].departure.latest_time_utc` | Most recent actual or estimated departure timestamp in UTC ISO 8601 format. |
| `flights[].arrival_delay_minutes` | Arrival delay duration expressed in integer minutes. |
| `flights[].aircraft.name` | Manufacturer and model description of the assigned aircraft. |
| `flights[].codeshares[]` | List of partner airline flight numbers marketing the same flight leg. |
| `flights[].diverted_airport` | IATA code or airport details if the flight diverted to an alternate destination, otherwise null. |

### Notes

- The flight parameter accepts standard IATA designators (e.g., BA285) as well as starred duplicate carrier codes (e.g., BS*147).
- The optional date parameter must use the YYYY-MM-DD format and is limited to a window of seven days in the past to three days in the future.
- Omitted departure dates return up to three consecutive days of flight instances, with current_flight_id highlighting the one nearest to current time.
- Data comes from FlightStats and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flightstats/flight-status.json`](../../../catalog/models/flightstats/flight-status.json) · Store page: https://www.sandbase.ai/model/flightstats/flight-status
