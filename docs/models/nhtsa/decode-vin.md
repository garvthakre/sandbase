# NHTSA VIN Decoder API: pricing, parameters and code examples

`nhtsa/decode-vin` · data API · NHTSA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhtsa%2Fdecode-vin#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a VIN and need the NHTSA vehicle_id(s) to pull recalls or complaints, or the decoded year/make/model.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fdecode-vin#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fdecode-vin#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhtsa/decode-vin", "vin": "1HGCM82633A004352"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhtsa/decode-vin', {'vin': '1HGCM82633A004352'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhtsa/decode-vin", {
  "vin": "1HGCM82633A004352"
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
	result, err := c.Run(ctx, "nhtsa/decode-vin", sandbase.Params{
		"vin": "1HGCM82633A004352",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhtsa/decode-vin` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `vin` | string | yes | 17-character VIN (no I, O or Q). Pattern: ^[A-HJ-NPR-Za-hj-npr-z0-9]{17}$.  |

## Details

This API accepts a 17-character vehicle identification number (VIN) and returns basic vPIC decoded vehicle specifications such as year, make, model, and vehicle type. It also returns matching NHTSA model-level vehicle records broken down by trim or series, complete with associated vehicle IDs and aggregated counts for safety recalls, consumer complaints, investigations, and manufacturer communications.

### Use cases

- Retrieve the NHTSA vehicle ID for a given VIN to query full recall details using [nhtsa/vehicle-recalls](vehicle-recalls.md).
- Decode a VIN into standardized make, model, model year, and vehicle class attributes for inventory intake.
- Obtain total complaint counts for a vehicle model to assess safety track records before querying [nhtsa/vehicle-complaints](vehicle-complaints.md).
- Identify whether specific vehicle trims carry critical safety flags like park-it or park-outside advisories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhtsa/decode-vin" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"vin": "1HGCM82633A004352"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `vin` | string | Yes | 17-character VIN (no I, O or Q). Pattern: ^[A-HJ-NPR-Za-hj-npr-z0-9]{17}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "decoder": {
    "errors": [],
    "make": "HONDA",
    "model": "Accord",
    "model_year": "2003",
    "source": "vPIC",
    "source_url": "https://vpic.nhtsa.dot.gov/api/vehicles/decodevinvalues/1HGCM82633A004352?format=json",
    "vehicle_type": "PASSENGER CAR"
  },
  "observed_at_ms": 1798437507715,
  "vehicles": [
    {
      "active": false,
      "artemis_id": 203662,
      "class": "PASSENGER CAR",
      "counts": {
        "complaints": 2014,
        "investigations": 5,
        "manufacturer_communications": 388,
        "recalls": 24
      },
      "make": "HONDA",
      "manufacturer": "AMERICAN HONDA MOTOR CO., INC",
      "model": "ACCORD",
      "model_year": 2003,
      "ncap_id": 4736,
      "ncap_rated": true,
      "over_the_air_update": false,
      "park_it": false,
      "park_outside": false,
      "picture_url": "https://static.nhtsa.gov/images/vehicles/1746_st0640_046.jpg",
      "series": null,
      "source_url": "https://api.nhtsa.gov/vehicles/2203/details?data=recalls&productDetail=minimal",
      "trim": "2-DR",
      "vehicle_id": 2203
    }
  ],
  "vin": "1HGCM82633A004352"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `vin` | The normalized 17-character VIN queried in the request. |
| `count` | Total number of matching NHTSA vehicle trim variants returned in the vehicles array. |
| `decoder.vehicle_type` | General vehicle classification returned by the vPIC decoder, such as PASSENGER CAR. |
| `vehicles[].vehicle_id` | Internal NHTSA identifier for the specific trim configuration, used in subsequent vehicle-level safety queries. |
| `vehicles[].trim` | The body style or trim designation matching the decoded model record, such as 2-DR or 2-DR W/SAB. |
| `vehicles[].counts.recalls` | Total count of NHTSA recall campaigns logged for this make, model, year, and trim combination. |
| `vehicles[].counts.complaints` | Total count of consumer complaints on file for this specific vehicle record. |
| `vehicles[].park_it` | Boolean flag indicating whether NHTSA has issued a severe safety warning advising owners not to drive the vehicle. |
| `vehicles[].picture_url` | Direct URL to an official NHTSA stock photograph of the vehicle model. |
| `observed_at_ms` | Unix timestamp in milliseconds marking when the data was retrieved. |

### Notes

- The vin parameter must be exactly 17 alphanumeric characters matching the regex ^[A-HJ-NPR-Za-hj-npr-z0-9]{17}$ and cannot contain the letters I, O, or Q.
- Safety counts represent totals across the model and trim level; this endpoint does not verify whether an individual VIN has completed or unrepaired open recalls.
- Use the returned vehicles[].vehicle_id value to look up detailed campaign records with [nhtsa/vehicle-recalls](vehicle-recalls.md) or [nhtsa/vehicle-complaints](vehicle-complaints.md).
- Data comes from NHTSA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhtsa/decode-vin.json`](../../../catalog/models/nhtsa/decode-vin.json) · Store page: https://www.sandbase.ai/model/nhtsa/decode-vin
