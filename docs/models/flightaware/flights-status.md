# FlightAware Flights Status API: pricing, parameters and code examples

`flightaware/flights-status` · data API · FlightAware · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/flightaware.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flightaware%2Fflights-status#inspect)

**Price:** variable (reference: $0.06) · **Modes:** sync

Get one flight's status by flight number and date: scheduled, estimated and actual times, delay, gates, cancelled or diverted, and for a diversion the airport it actually landed at.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.06)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flightaware%2Fflights-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flightaware%2Fflights-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flightaware/flights-status", "ident": "UAL1234"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flightaware/flights-status', {'ident': 'UAL1234'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flightaware/flights-status", {
  "ident": "UAL1234"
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
	result, err := c.Run(ctx, "flightaware/flights-status", sandbase.Params{
		"ident": "UAL1234",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flightaware/flights-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end` | string |  | Latest scheduled departure, exclusive. ISO 8601 date or date and time, no more than 10 days back or 2 days ahead. A bare date means 00:00 UTC.  |
| `date` | string |  | UTC calendar date of scheduled departure, such as 2026-11-18. Not with start or end.  |
| `ident` | string | yes | Flight number with its airline code, ICAO preferred (UAL1234, or UA1234), an aircraft registration (N123AB), or an fa_flight_id from an earlier result.  |
| `start` | string |  | Earliest scheduled departure, inclusive. ISO 8601 date or date and time, no more than 10 days back or 2 days ahead. A bare date means 00:00 UTC.  |
| `cursor` | string |  | next_cursor from the previous answer, to continue the same list. Omit it for the first page. It expires a few minutes after it was issued; an expired one is refused with cursor_expired.  |
| `max_pages` | number |  | Result sets to fetch in this call, from 1 to 10. One result set is up to 15 flights and is billed on its own. Defaults to 1.  |
| `ident_type` | string |  | How to read ident. designator is a flight number. When omitted, an ident shaped like an airline code and flight number (B6615, JBU615, UA1) is looked up as a designator first, upper-cased; if that finds no flight it is…  |

## Details

Returns scheduled, estimated, and actual times, gate assignments, delays, and cancellation or diversion status for flight legs matching an identifier. It requires an airline flight number, aircraft registration tail number, or internal flight ID. Results are ordered newest scheduled departure first, covering roughly 14 days of history and scheduled departures when no date bounds are passed.

### Use cases

- Track departure and arrival gate changes or delays for a specific flight number.
- Resolve whether a flight was diverted and determine the actual airport it landed at.
- Inspect operational progress, actual runway times, and aircraft type for an active tail registration.
- Follow up on a specific flight record using an `fa_flight_id` obtained from an airport board.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flightaware/flights-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ident": "UAL1234"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ident` | string | Yes | Flight number with its airline code, ICAO preferred (UAL1234, or UA1234), an aircraft registration (N123AB), or an fa_flight_id from an earlier result. |
| `ident_type` | string | No | How to read ident. designator is a flight number. When omitted, an ident shaped like an airline code and flight number (B6615, JBU615, UA1) is looked up as a designator first, upper-cased; if that finds no flight it is looked up again the way FlightAware reads it by default, as a registration when it can, so a tail such as HL7601 or N12345 still resolves. Anything else, such as B-6615 or an fa_flight_id, gets FlightAware's default reading. return ident_type to skip the guess and the second lookup. |
| `date` | string | No | UTC calendar date of scheduled departure, such as 2026-11-18. Not with start or end. |
| `start` | string | No | Earliest scheduled departure, inclusive. ISO 8601 date or date and time, no more than 10 days back or 2 days ahead. A bare date means 00:00 UTC. |
| `end` | string | No | Latest scheduled departure, exclusive. ISO 8601 date or date and time, no more than 10 days back or 2 days ahead. A bare date means 00:00 UTC. |
| `max_pages` | number | No | Result sets to fetch in this call, from 1 to 10. One result set is up to 15 flights and is billed on its own. Defaults to 1. |
| `cursor` | string | No | next_cursor from the previous answer, to continue the same list. Omit it for the first page. It expires a few minutes after it was issued; an expired one is refused with cursor_expired. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "flights": [
    {
      "actual_in": null,
      "actual_off": null,
      "actual_on": null,
      "actual_out": null,
      "actual_runway_off": null,
      "actual_runway_on": null,
      "aircraft_type": "B39M",
      "arrival_delay": 0,
      "atc_ident": null,
      "baggage_claim": null,
      "blocked": false,
      "cancelled": false,
      "codeshares": [],
      "codeshares_iata": [],
      "departure_delay": 0,
      "destination": {
        "city": "Denver",
        "code": "KDEN",
        "code_iata": "DEN",
        "code_icao": "KDEN",
        "code_lid": "DEN",
        "name": "Denver Intl",
        "timezone": "America/Denver"
      },
      "diverted": false,
      "estimated_in": "2026-12-30T15:30:00Z",
      "estimated_off": "2026-12-30T13:10:00Z",
      "estimated_on": "2026-12-30T15:20:00Z",
      "estimated_out": "2026-12-30T13:00:00Z",
      "fa_flight_id": "UAL1234-1798422115-fa-16p",
      "filed_airspeed": 335,
      "filed_altitude": null,
      "filed_ete": 7800,
      "flight_number": "1234",
      "gate_destination": null,
      "gate_origin": null,
      "ident": "UAL1234",
      "ident_iata": "UA1234",
      "ident_icao": "UAL1234",
      "inbound_fa_flight_id": "UAL778-1798358310-airline-586p",
      "operator": "UAL",
      "operator_iata": "UA",
      "operator_icao": "UAL",
      "origin": {
        "city": "Spokane",
        "code": "KGEG",
        "code_iata": "GEG",
        "code_icao": "KGEG",
        "code_lid": "GEG",
        "name": "Spokane Intl",
        "timezone": "America/Los_Angeles"
      },
      "position_only": false,
      "progress_percent": 0,
      "registration": "N17461",
      "route": null
    }
  ],
  "next_cursor": "30902d6edb90ae9",
  "num_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `flights[].ident` | The airline and flight number identifier submitted or resolved for the leg, such as UAL1234. |
| `flights[].fa_flight_id` | Unique internal FlightAware identifier assigned to this specific flight leg. |
| `flights[].status` | Current textual status summary of the flight, such as Scheduled, En Route, or Landed. |
| `flights[].cancelled` | Boolean indicating whether the scheduled flight leg was cancelled. |
| `flights[].diverted` | Boolean flag indicating if the flight was diverted from its scheduled destination. |
| `flights[].scheduled_out` | Scheduled gate departure time as an ISO 8601 UTC timestamp. |
| `flights[].estimated_in` | Estimated gate arrival time as an ISO 8601 UTC timestamp. |
| `flights[].origin.code_iata` | IATA three-letter airport code for the origin airport. |
| `flights[].destination.code_iata` | IATA three-letter airport code for the destination airport. |
| `next_cursor` | Opaque pagination string to fetch the next set of up to 15 results; expires within minutes. |

### Notes

- Date filtering accepts either `date` (UTC departure date) or a range using `start` and `end` spanning at most 10 days in the past to 2 days in the future, but `date` cannot be combined with range parameters.
- When a flight is diverted, the original leg is marked diverted and cancelled with no landing time, while a second record sharing the same `fa_flight_id` reflects the leg to the actual diversion airport.
- Pagination uses `cursor` and returns up to 15 flights per page; cursors expire after a few minutes and will return `cursor_expired` if reused late.
- Data comes from FlightAware and is returned as the source publishes it.

### Pricing

$0.06 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flightaware/flights-status.json`](../../../catalog/models/flightaware/flights-status.json) · Store page: https://www.sandbase.ai/model/flightaware/flights-status
