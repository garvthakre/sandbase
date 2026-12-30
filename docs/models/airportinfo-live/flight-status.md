# Airport Flight Boards Flight Status API: pricing, parameters and code examples

`airportinfo-live/flight-status` · data API · Airport Flight Boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/airport-flight-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=airportinfo-live%2Fflight-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Status, delay, cancellation or diversion of a specific flight into or out of a given airport on a given day.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=airportinfo-live%2Fflight-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=airportinfo-live%2Fflight-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "airportinfo-live/flight-status", "flight": "BA117"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('airportinfo-live/flight-status', {'flight': 'BA117'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("airportinfo-live/flight-status", {
  "flight": "BA117"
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
	result, err := c.Run(ctx, "airportinfo-live/flight-status", sandbase.Params{
		"flight": "BA117",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/airportinfo-live/flight-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Board date in the airport's local time, YYYY-MM-DD. Default: the airport's today. Past days stay listed; future days list the schedule. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `flight` | string | yes | Two-character airline code and flight number, e.g. UA702 or BA 285.  |
| `airport` | string |  | Airport IATA code (SFO, JFK, LHR). A US ICAO code (KSFO) also works; other ICAO codes do not, as the site has no ICAO lookup. Optional: without it the flight's page on the site names its departure airport and the…  |
| `direction` | string |  | Only arrivals or only departures; both when omitted. Without airport the departure board is used.  |

## Details

This API retrieves real-time and scheduled status details for a specific flight designator from airport flight boards. It requires a flight designator (airline code plus flight number) and accepts optional parameters to filter by airport code, date, and flight direction.

### Use cases

- Check whether an inbound flight is on time, delayed, or diverted before heading to pick up passengers.
- Monitor departure board schedule changes and status flags for airline operational alerts.
- Identify operating carriers and shared itineraries by cross-referencing codeshare flight numbers.
- Look up scheduled arrival and departure times for a flight on a past or future calendar date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/airportinfo-live/flight-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"flight": "BA117"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `airport` | string | No | Airport IATA code (SFO, JFK, LHR). A US ICAO code (KSFO) also works; other ICAO codes do not, as the site has no ICAO lookup. Optional: without it the flight's page on the site names its departure airport and the flight is read from that airport's departure board. |
| `date` | string | No | Board date in the airport's local time, YYYY-MM-DD. Default: the airport's today. Past days stay listed; future days list the schedule. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `direction` | string | No | Only arrivals or only departures; both when omitted. Without airport the departure board is used. |
| `flight` | string | Yes | Two-character airline code and flight number, e.g. UA702 or BA 285. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "airport": {
    "iata": "LHR",
    "icao": "EGLL",
    "name": null,
    "timezone": "Europe/London"
  },
  "boards": [
    {
      "age_minutes": 104,
      "direction": "departure",
      "sources": null,
      "updated_at": "2026-12-28 05:20:58",
      "url": "https://airportinfo.live/departures/lhr/airport-london-heathrow?date=2026-12-28&hour=24"
    }
  ],
  "count": 1,
  "date": "2026-12-28",
  "flights": [
    {
      "airline": "British Airways",
      "airline_code": "BA",
      "arrival": {
        "delay_minutes": null,
        "latest": null,
        "scheduled": "11:20"
      },
      "codeshares": [
        "AY5517"
      ],
      "delayed": false,
      "departure": {
        "date": null,
        "delay_minutes": null,
        "latest": null,
        "scheduled": "08:20"
      },
      "direction": "departure",
      "diverted_airport": null,
      "diverted_to_origin": false,
      "flight": "BA117",
      "flight_date": null,
      "number": "117",
      "operated_by": "BA117",
      "operator_listed": true,
      "other_airport": {
        "iata": "JFK",
        "name": "New York"
      },
      "punctuality": null,
      "status": "scheduled",
      "status_detail": null,
      "status_text": "SCHEDULED",
      "url": "https://airportinfo.live/flight/ba117"
    }
  ],
  "local_time": "2026-12-28 07:04:37",
  "observed_at_ms": 1798441482098,
  "query": "BA117"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `airport.iata` | Three-letter IATA code of the queried airport. |
| `flights[].flight` | The standard airline designator and flight number, such as BA117. |
| `flights[].status` | Normalized flight status label, such as scheduled, active, or cancelled. |
| `flights[].delayed` | Boolean indicating whether the flight is currently marked as delayed. |
| `flights[].departure.scheduled` | Scheduled departure time in local 24-hour HH:MM format. |
| `flights[].arrival.scheduled` | Scheduled arrival time in local 24-hour HH:MM format. |
| `flights[].codeshares[]` | List of partner airline flight designators mapped to this flight. |
| `flights[].other_airport.iata` | Three-letter IATA code of the origin or destination airport at the other end of the route. |
| `flights[].diverted_to_origin` | Boolean indicating if the aircraft turned back to its departure airport. |

### Notes

- The airport parameter accepts 3-letter IATA codes and 4-letter US ICAO codes (e.g., KSFO); non-US ICAO codes are not supported.
- If the airport parameter is omitted, the API identifies the default departure airport for the flight designator and queries its board.
- Dates must be formatted as YYYY-MM-DD in the target airport's local timezone, defaulting to the airport's current date when omitted.
- The flights array can return multiple results if both an arrival and a departure share the same flight designator on the selected board.
- Data comes from Airport Flight Boards and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/airportinfo-live/flight-status.json`](../../../catalog/models/airportinfo-live/flight-status.json) · Store page: https://www.sandbase.ai/model/airportinfo-live/flight-status
