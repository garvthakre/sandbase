# Copart Location API: pricing, parameters and code examples

`copart/location` · data API · Copart · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/copart.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=copart%2Flocation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After locations, or with a lot's yard_number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=copart%2Flocation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=copart%2Flocation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "copart/location", "facility_id": 181}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('copart/location', {'facility_id': 181})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("copart/location", {
  "facility_id": 181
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
	result, err := c.Run(ctx, "copart/location", sandbase.Params{
		"facility_id": 181,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/copart/location` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `facility_id` | number | yes | Facility id.  |

## Details

This API retrieves detailed profile information for a specific Copart salvage yard using its unique facility identifier. It returns physical address details, geographic coordinates, contact phone and fax numbers, sale schedules, and weekly operating hours. It requires a single numeric facility_id parameter.

### Use cases

- Displaying physical yard addresses and contact details for vehicle pickup or inspection.
- Mapping yard locations using geographic coordinates to estimate buyer towing and transport distances.
- Checking weekly office and yard gate hours to schedule vehicle release appointments.
- Resolving the yard_number field from lot details into complete facility operational metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/copart/location" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facility_id": 181}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `facility_id` | number | Yes | Facility id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address_1": "1701 EAST BELTLINE RD",
  "address_2": null,
  "business_hours": [
    {
      "close": "17:00",
      "day": "MONDAY",
      "open": "08:00",
      "status": "OPEN"
    }
  ],
  "city": "WILMER",
  "country_code": "USA",
  "country_name": "United States",
  "currency": "USD",
  "facility_id": 181,
  "fax": "9725256319",
  "latitude": 32.602,
  "longitude": -96.6653,
  "name": "TX - DALLAS SOUTH",
  "observed_at_ms": 1798478632620,
  "office_hours": [
    {
      "close": "17:00",
      "day": "MONDAY",
      "open": "08:00",
      "status": "OPEN"
    }
  ],
  "phone": "9725256015",
  "postal_code": "75172-1528",
  "sale_day": "MSD",
  "sale_time": "12:00",
  "short_name": "DALLAS SOUTH",
  "state_code": "TX",
  "state_name": "TEXAS",
  "time_zone": "America/Chicago",
  "url": "https://www.copart.com/locations/dallas-south-tx-181",
  "virtual": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facility_id` | The numeric identifier representing the Copart yard facility. |
| `name` | The full commercial name of the Copart yard facility. |
| `address_1` | The primary street address of the facility location. |
| `latitude` | The geographic latitude coordinate of the facility location in decimal degrees. |
| `longitude` | The geographic longitude coordinate of the facility location in decimal degrees. |
| `time_zone` | The IANA time zone identifier for the facility, such as America/Chicago. |
| `business_hours[].day` | The day of the week for the specific business operating schedule. |
| `business_hours[].open` | The opening time for the yard in 24-hour HH:MM format. |
| `sale_time` | The scheduled local auction start time in 24-hour HH:MM format. |
| `virtual` | A boolean indicating whether the location is virtual rather than a physical salvage yard. |

### Notes

- Supply the facility ID as a number using the facility_id parameter; invalid or missing IDs return a not_found error.
- You can obtain valid facility IDs from the list provided by [copart/locations](locations.md) or the yard_number field in [copart/lot](lot.md).
- Operating schedules in business_hours and office_hours use local 24-hour HH:MM time strings matching the facility's time_zone.
- Data comes from Copart and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/copart/location.json`](../../../catalog/models/copart/location.json) · Store page: https://www.sandbase.ai/model/copart/location
