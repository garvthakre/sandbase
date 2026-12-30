# Alaska Airlines Flight Statuses API: pricing, parameters and code examples

`alaskaair/flight-statuses` · data API · Alaska Airlines · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alaska-airlines.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alaskaair%2Fflight-statuses#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Poll many flights cheaply (a few hundred bytes per flight) or enrich `schedule` rows.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Fflight-statuses#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Fflight-statuses#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alaskaair/flight-statuses", "flight_keys": ["AS 505"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alaskaair/flight-statuses', {'flight_keys': ['AS 505']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alaskaair/flight-statuses", {
  "flight_keys": [
    "AS 505"
  ]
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
	result, err := c.Run(ctx, "alaskaair/flight-statuses", sandbase.Params{
		"flight_keys": []any{"AS 505"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alaskaair/flight-statuses` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Calendar date, YYYY-MM-DD. Defaults to today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `flight_keys` | array | yes | Carrier-prefixed flight numbers (`AS 505`, `AA 6279`).  |

## Details

This API returns real-time status details—including delay, cancellation, and diversion flags alongside estimated times—for a batch of flights on a given date. Requests require an array of carrier-prefixed flight keys and accept an optional calendar date. It is designed for low-overhead status polling across multiple flights simultaneously.

### Use cases

- Polling multiple active flights to track estimated departure and arrival time changes.
- Enriching flight listings retrieved from the schedule service with live operational statuses.
- Flagging cancellations and diversions across a list of monitored trips.
- Building multi-flight status boards for airport displays or travel tracking apps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alaskaair/flight-statuses" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"flight_keys": ["AS 505"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Calendar date, YYYY-MM-DD. Defaults to today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `flight_keys` | array<string> | Yes | Carrier-prefixed flight numbers (`AS 505`, `AA 6279`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "date": "2026-12-28",
  "missing_keys": [],
  "observed_at_ms": 1798442763374,
  "source": "alaskaair.com",
  "statuses": [
    {
      "actual_arrival": null,
      "actual_departure": null,
      "cancelled": false,
      "delayed": false,
      "diverted": false,
      "diverted_destination": null,
      "estimated_arrival": "2026-12-28T10:20:00-08:00",
      "estimated_departure": "2026-12-28T07:07:00-05:00",
      "flight_key": "AS 505",
      "gate": null,
      "status": "scheduled",
      "terminal": null
    }
  ],
  "url": "https://www.alaskaair.com/schedule/api/flightStatuses"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of matched flight status records returned in the response. |
| `observed_at_ms` | Epoch timestamp in milliseconds indicating when the status data was retrieved. |
| `statuses[].flight_key` | The carrier-prefixed flight identifier, such as "AS 505". |
| `statuses[].status` | Text description of the flight's current operational state (e.g., "scheduled"). |
| `statuses[].delayed` | Boolean flag indicating whether the flight is currently marked as delayed. |
| `statuses[].cancelled` | Boolean flag indicating whether the flight has been cancelled. |
| `statuses[].estimated_departure` | Estimated departure timestamp in ISO 8601 format with local timezone offset. |
| `statuses[].estimated_arrival` | Estimated arrival timestamp in ISO 8601 format with local timezone offset. |

### Notes

- Accepts up to 50 flight keys per request using carrier-prefixed strings like "AS 505" or "AA 6279".
- The `date` parameter must be in `YYYY-MM-DD` format and defaults to current UTC date if omitted.
- If none of the provided flight keys are recognized, the request returns a `not_found` error instead of an empty list.
- Use [alaskaair/schedule](schedule.md) to obtain scheduled flight keys, or [alaskaair/flight-status](flight-status.md) for individual flight lookups.
- Data comes from Alaska Airlines and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alaskaair/flight-statuses.json`](../../../catalog/models/alaskaair/flight-statuses.json) · Store page: https://www.sandbase.ai/model/alaskaair/flight-statuses
