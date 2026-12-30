# NHTSA Car Seat Inspection Stations API: pricing, parameters and code examples

`nhtsa/car-seat-inspection-stations` · data API · NHTSA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhtsa%2Fcar-seat-inspection-stations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find where a parent can have a child seat installation checked near a ZIP, or list a state's stations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fcar-seat-inspection-stations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fcar-seat-inspection-stations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhtsa/car-seat-inspection-stations", "zip": "63640"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhtsa/car-seat-inspection-stations', {'zip': '63640'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhtsa/car-seat-inspection-stations", {
  "zip": "63640"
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
	result, err := c.Run(ctx, "nhtsa/car-seat-inspection-stations", sandbase.Params{
		"zip": "63640",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhtsa/car-seat-inspection-stations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | US 5-digit ZIP code. Pattern: ^[0-9]{5}$.  |
| `state` | string |  | Two-letter US state or territory code, e.g. MO. Pattern: ^[A-Za-z]{2}$.  |

## Details

This API returns child car seat inspection stations based on a 5-digit US ZIP code or a two-letter US state code. ZIP code queries return stations serving that specific area along with NHTSA's resolved coordinate center point, while state queries return up to 100 stations located in that state.

### Use cases

- Locate nearby child car seat inspection stations and mobile units for parents and caregivers in a specific ZIP code.
- Compile a statewide directory of certified child passenger safety inspection locations.
- Check whether a local inspection location is participating in dedicated Child Passenger Safety (CPS) Week events.
- Retrieve contact numbers, emails, and physical coordinates for emergency services offering car seat checks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhtsa/car-seat-inspection-stations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"zip": "63640"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `state` | string | No | Two-letter US state or territory code, e.g. MO. Pattern: ^[A-Za-z]{2}$. |
| `zip` | string | No | US 5-digit ZIP code. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "observed_at_ms": 1798442472045,
  "query": {
    "state": null,
    "zip": "63640"
  },
  "start_latitude": 37.7619018,
  "start_longitude": -90.4384765,
  "stations": [
    {
      "address_line1": "1550 Doubet Road",
      "city": "Farmington",
      "counties_served": null,
      "cps_week_event": false,
      "email": null,
      "last_updated": "2026-08-13T00:00:00Z",
      "latitude": 37.7619018,
      "longitude": -90.4384765,
      "mobile_station": true,
      "organization": "St. Francois County Sheriff's Department",
      "phone": "573-756-3252",
      "state": "MO",
      "zip": "63640"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of inspection stations returned in the response array. |
| `start_latitude` | Resolved latitude coordinate representing the geographic center of the searched ZIP code. |
| `start_longitude` | Resolved longitude coordinate representing the geographic center of the searched ZIP code. |
| `stations[].organization` | Name of the agency, department, or organization hosting the inspection station. |
| `stations[].mobile_station` | Boolean flag indicating whether the inspection station operates as a mobile unit. |
| `stations[].cps_week_event` | Boolean flag indicating whether the location is hosting a special Child Passenger Safety Week event. |
| `stations[].last_updated` | UTC timestamp in ISO 8601 format showing when the station record was last modified. |
| `stations[].latitude` | Latitude of the inspection station in decimal degrees. |
| `stations[].longitude` | Longitude of the inspection station in decimal degrees. |

### Notes

- Queries accept either a 5-digit US ZIP code (`zip`) or a 2-letter state or territory code (`state`).
- Queries filtered by state return a maximum of 100 stations.
- Coordinate-based radius searches are not supported because the underlying NHTSA endpoint returns a static list for geographic coordinates.
- For vehicle crash safety information alongside child seat checks, consider using [nhtsa/safety-ratings](safety-ratings.md).
- Data comes from NHTSA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhtsa/car-seat-inspection-stations.json`](../../../catalog/models/nhtsa/car-seat-inspection-stations.json) · Store page: https://www.sandbase.ai/model/nhtsa/car-seat-inspection-stations
