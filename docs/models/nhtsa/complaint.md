# NHTSA Complaint API: pricing, parameters and code examples

`nhtsa/complaint` · data API · NHTSA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhtsa%2Fcomplaint#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an odi_number from vehicle_complaints and need that single record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fcomplaint#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fcomplaint#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhtsa/complaint", "odi_number": 11765004}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhtsa/complaint', {'odi_number': 11765004})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhtsa/complaint", {
  "odi_number": 11765004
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
	result, err := c.Run(ctx, "nhtsa/complaint", sandbase.Params{
		"odi_number": 11765004,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhtsa/complaint` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `odi_number` | number | yes | ODI complaint number, e.g. 11765004.  |

## Details

This API retrieves a single NHTSA consumer complaint record using its Office of Defects Investigation (ODI) identification number. It returns full incident details, affected vehicle components, associated products, and casualty statistics. You provide an ODI number as a numeric input parameter.

### Use cases

- Retrieve the full narrative text and incident dates for a specific defect report.
- Check whether a reported vehicle failure resulted in a crash, fire, injury, or fatality.
- Inspect the specific vehicle components and systems implicated in an identified complaint.
- Verify the make, model, model year, and partial VIN associated with a filed safety complaint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhtsa/complaint" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"odi_number": 11765004}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `odi_number` | number | Yes | ODI complaint number, e.g. 11765004. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "components": [
    "ELECTRICAL SYSTEM"
  ],
  "crash": false,
  "date_filed": "2026-09-17",
  "date_of_incident": "2021-06-01",
  "deaths": 0,
  "fire": false,
  "injuries": 0,
  "manufacturer": "Toyota Motor Corporation",
  "observed_at_ms": 1798442477684,
  "odi_number": 11765004,
  "products": [
    {
      "make": "TOYOTA",
      "manufacturer": "Toyota Motor Corporation",
      "model": "CAMRY",
      "model_year": "2020",
      "type": "Vehicle"
    }
  ],
  "source_url": "https://api.nhtsa.gov/complaints/odinumber?odinumber=11765004",
  "summary": "My car sputters and dies while driving. It looses power when I push the gas to take my turn at a light or intersection. The emergency brake has come on multi...",
  "vin_prefix": "4T1K61AK7LU"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `odi_number` | The unique numerical identifier assigned to the complaint by the NHTSA Office of Defects Investigation. |
| `components[]` | A list of vehicle systems or parts involved in the complaint, such as 'ELECTRICAL SYSTEM' or 'FUEL/PROPULSION SYSTEM'. |
| `crash` | A boolean indicating whether the reported defect resulted in a vehicle crash. |
| `date_filed` | The date when the complaint was submitted to NHTSA, formatted as YYYY-MM-DD. |
| `date_of_incident` | The date when the reported defect or event took place, formatted as YYYY-MM-DD. |
| `products[].make` | The brand or make of the vehicle or equipment associated with the complaint. |
| `products[].model_year` | The four-digit manufacturing model year of the vehicle, represented as a string. |
| `summary` | The narrative description provided by the consumer explaining the incident or defect. |
| `vin_prefix` | The initial characters of the Vehicle Identification Number associated with the complaint. |

### Notes

- The request requires a single numeric identifier passed as the odi_number parameter.
- To search for and collect complaint ODI numbers across makes and models, use [nhtsa/vehicle-complaints](vehicle-complaints.md).
- To look up related manufacturer safety actions for the same vehicle, use [nhtsa/vehicle-recalls](vehicle-recalls.md).
- Data comes from NHTSA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhtsa/complaint.json`](../../../catalog/models/nhtsa/complaint.json) · Store page: https://www.sandbase.ai/model/nhtsa/complaint
