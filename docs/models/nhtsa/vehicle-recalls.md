# NHTSA Vehicle Recalls API: pricing, parameters and code examples

`nhtsa/vehicle-recalls` · data API · NHTSA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhtsa%2Fvehicle-recalls#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Dealer service or compliance lookups of recall campaigns for a year/make/model or a vehicle_id from decode_vin or search_vehicles.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fvehicle-recalls#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fvehicle-recalls#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhtsa/vehicle-recalls", "vehicle_id": 12050}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhtsa/vehicle-recalls', {'vehicle_id': 12050})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhtsa/vehicle-recalls", {
  "vehicle_id": 12050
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
	result, err := c.Run(ctx, "nhtsa/vehicle-recalls", sandbase.Params{
		"vehicle_id": 12050,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhtsa/vehicle-recalls` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string |  | Make as NHTSA lists it (case-insensitive), e.g. 'toyota'.  |
| `model_year` | number |  | Model year.  |
| `vehicle_id` | number |  | NHTSA vehicle record id from decode_vin or search_vehicles.  |
| `model_param` | string |  | Model as NHTSA lists it for that year and make (case-insensitive; spaces and punctuation may differ, e.g. 'cr-v' or 'crv'), e.g. 'camry'. vehicle_options with model_year and make lists the names. A name NHTSA does not…  |

## Details

This API returns NHTSA safety recall campaigns for vehicles, including affected components, defect summaries, safety consequences, and manufacturer remedy instructions. Requests require either a numerical NHTSA vehicle identifier or a combination of model year, make, and model name. Results are provided at the model level and do not reflect whether an individual VIN has already completed recall repairs.

### Use cases

- Checking active safety recall campaigns across dealership inventory by vehicle year, make, and model.
- Retrieving manufacturer campaign codes and required remedy procedures using a vehicle ID from a VIN decode.
- Auditing fleet safety compliance and identifying required component replacements.
- Displaying historical recall notices and safety risks to prospective buyers on used-vehicle listing sites.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhtsa/vehicle-recalls" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"vehicle_id": 12050}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | No | Make as NHTSA lists it (case-insensitive), e.g. 'toyota'. |
| `model_param` | string | No | Model as NHTSA lists it for that year and make (case-insensitive; spaces and punctuation may differ, e.g. 'cr-v' or 'crv'), e.g. 'camry'. vehicle_options with model_year and make lists the names. A name NHTSA does not list, or one that matches several listed names (e.g. 'silverado' for 'SILVERADO 1500' and 'SILVERADO 2500'), is rejected with the listed names. |
| `model_year` | number | No | Model year. |
| `vehicle_id` | number | No | NHTSA vehicle record id from decode_vin or search_vehicles. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "observed_at_ms": 1798442549318,
  "recalls": [
    {
      "associated_documents_count": 49,
      "components": [
        "AIR BAGS"
      ],
      "consequence": "An air bag that does not deploy during a crash increases the risk of injury.",
      "manufacturer": "Toyota Motor Engineering & Manufacturing",
      "mfr_campaign_number": "23TA15, 23LA03",
      "nhtsa_campaign_number": "23V865000",
      "notes": "Owners may also contact the National Highway Traffic Safety Administration Vehicle Safety Hotline at 1-888-327-4236 (TTY 1-800-424-9153), or go to www.nhtsa....",
      "over_the_air_update": false,
      "park_it": false,
      "park_outside": false,
      "potential_units_affected": 999901,
      "remedy": "Dealers will inspect and replace the sensor as necessary, free of charge.  Interim letters notifying owners of the safety risk were mailed in February 2024. ...",
      "report_received_date": "2023-12-20",
      "subject": "OCS Sensors May Short Circuit",
      "summary": "Toyota Motor Engineering & Manufacturing (Toyota) is recalling certain 2020-2021 Avalon, Avalon Hybrid, Corolla, Highlander, Highlander Hybrid, RAV4, RAV4 Hy...",
      "url": "https://www.nhtsa.gov/recalls?nhtsaId=23V865000"
    }
  ],
  "source": "vehicles/details",
  "vehicle": {
    "make": "TOYOTA",
    "model": "CAMRY",
    "model_year": 2020,
    "series": "FWD",
    "trim": "4 DR",
    "vehicle_id": 12050
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of recall campaigns returned for the queried vehicle. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the recall data was captured. |
| `recalls[].nhtsa_campaign_number` | Unique identification number assigned to the safety recall campaign by NHTSA. |
| `recalls[].components[]` | Vehicle part or system identified as defective or involved in the recall. |
| `recalls[].consequence` | Description of the operational hazard or injury risk caused by the defect. |
| `recalls[].potential_units_affected` | Estimated total number of vehicle units subject to the recall campaign. |
| `recalls[].remedy` | Corrective action, parts replacement, or inspection procedure provided by the manufacturer. |
| `recalls[].report_received_date` | Date the manufacturer filed the recall notification with NHTSA, formatted as YYYY-MM-DD. |
| `vehicle.vehicle_id` | NHTSA vehicle record identifier matching the query. |

### Notes

- You can supply a `vehicle_id` obtained from [nhtsa/decode-vin](decode-vin.md) or [nhtsa/search-vehicles](search-vehicles.md) to retrieve full campaign details.
- When querying by year, make, and model, the model name must match the NHTSA registry; ambiguous entries that match multiple variations are rejected. Valid model names can be verified using [nhtsa/vehicle-options](vehicle-options.md).
- Data applies to the overall vehicle model and year; it does not indicate whether a specific VIN has been repaired.
- Data comes from NHTSA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhtsa/vehicle-recalls.json`](../../../catalog/models/nhtsa/vehicle-recalls.json) · Store page: https://www.sandbase.ai/model/nhtsa/vehicle-recalls
