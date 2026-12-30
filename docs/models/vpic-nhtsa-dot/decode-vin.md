# NHTSA vPIC vehicle decoder Decode Vin API: pricing, parameters and code examples

`vpic-nhtsa-dot/decode-vin` · data API · NHTSA vPIC vehicle decoder · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa-vpic-vehicle-decoder.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vpic-nhtsa-dot%2Fdecode-vin#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Dealer inventory intake, title or listing checks: turn a 17-character VIN into structured vehicle identity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Fdecode-vin#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Fdecode-vin#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vpic-nhtsa-dot/decode-vin", "vin": "1HGCM82633A004352"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vpic-nhtsa-dot/decode-vin', {'vin': '1HGCM82633A004352'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vpic-nhtsa-dot/decode-vin", {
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
	result, err := c.Run(ctx, "vpic-nhtsa-dot/decode-vin", sandbase.Params{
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

Same call via the path form: `POST /v1/api/vpic-nhtsa-dot/decode-vin` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `vin` | string | yes | Full 17-character VIN, or a partial VIN with `*` in unknown positions (e.g. `5UXWX7C5*BA`). Case-insensitive. Pattern: ^[A-Za-z0-9*]{5,17}$.  |
| `extended` | boolean |  | Use DecodeVinValuesExtended, which adds NCSA mapping fields and additional error details.  |
| `model_year` | number |  | Model year hint sent as vPIC's `modelyear`; improves partial decodes and disambiguates the 10th VIN character.  |

## Details

This API decodes full or partial Vehicle Identification Numbers (VINs) using the NHTSA vPIC database into standardized vehicle specifications. It accepts a 5-to-17 character VIN string along with an optional model year hint to resolve ambiguous characters. Responses provide normalized vehicle details including make, model, year, body class, powertrain, manufacturing plant location, and raw vPIC decoding error codes.

### Use cases

- Populating year, make, model, and trim details automatically during automotive dealer inventory intake.
- Validating VIN check digits and vehicle metadata during insurance quote underwriting or title transfers.
- Resolving partial VIN patterns with wildcards to identify compatible vehicle trims and engine variants.
- Extracting gross vehicle weight rating (GVWR) and vehicle class for commercial transport compliance checks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vpic-nhtsa-dot/decode-vin" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"vin": "1HGCM82633A004352"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `extended` | boolean | No | Use DecodeVinValuesExtended, which adds NCSA mapping fields and additional error details. |
| `model_year` | number | No | Model year hint sent as vPIC's `modelyear`; improves partial decodes and disambiguates the 10th VIN character. |
| `vin` | string | Yes | Full 17-character VIN, or a partial VIN with `*` in unknown positions (e.g. `5UXWX7C5*BA`). Case-insensitive. Pattern: ^[A-Za-z0-9*]{5,17}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "model_year_hint": null,
  "observed_at_ms": 1798478655983,
  "vehicle": {
    "additional_error_text": null,
    "api_url": "https://vpic.nhtsa.dot.gov/api/vehicles/DecodeVinValues/1HGCM82633A004352?format=json",
    "attributes": {
      "AirBagLocCurtain": "1st and 2nd Rows",
      "AirBagLocFront": "1st Row (Driver and Passenger)",
      "AirBagLocSide": "1st Row (Driver and Passenger)",
      "BedType": "Not Applicable",
      "BodyCabType": "Not Applicable",
      "BodyClass": "Coupe",
      "BusFloorConfigType": "Not Applicable",
      "BusType": "Not Applicable",
      "CustomMotorcycleType": "Not Applicable",
      "DisplacementCC": "2998.832712",
      "DisplacementCI": "183",
      "DisplacementL": "2.998832712",
      "Doors": "2",
      "EngineConfiguration": "V-Shaped",
      "EngineCylinders": "6",
      "EngineHP": "240",
      "EngineModel": "J30A4",
      "ErrorCode": "0",
      "ErrorText": "0 - VIN decoded clean. Check Digit (9th position) is correct",
      "FuelTypePrimary": "Gasoline",
      "GVWR": "Class 1C: 4,001 - 5,000 lb (1,814 - 2,268 kg)",
      "GVWR_to": "Class 1: 6,000 lb or less (2,722 kg or less)",
      "Make": "HONDA",
      "MakeID": "474",
      "Manufacturer": "AMERICAN HONDA MOTOR CO., INC.",
      "ManufacturerId": "988",
      "Model": "Accord",
      "ModelID": "1861",
      "ModelYear": "2003",
      "MotorcycleChassisType": "Not Applicable",
      "MotorcycleSuspensionType": "Not Applicable",
      "OtherRestraintSystemInfo": "Seat Belt (Rr center position)",
      "PlantCity": "MARYSVILLE",
      "PlantCountry": "UNITED STATES (USA)",
      "PlantState": "OHIO",
      "SeatBeltsAll": "Manual",
      "TrailerBodyType": "Not Applicable",
      "TrailerType": "Not Applicable",
      "TransmissionSpeeds": "5",
      "TransmissionStyle": "Automatic"
    },
    "base_price": null,
    "battery_kwh": null,
    "body_cab_type": "Not Applicable",
    "body_class": "Coupe",
    "decoded": true,
    "decoded_clean": true,
    "destination_market": null,
    "displacement_cc": "2998.832712",
    "displacement_l": "2.998832712",
    "doors": "2",
    "drive_type": null,
    "electrification_level": null,
    "engine_configuration": "V-Shaped",
    "engine_cylinders": "6",
    "engine_hp": "240",
    "engine_kw": null,
    "engine_manufacturer": null,
    "engine_model": "J30A4",
    "error_codes": [
      "0"
    ],
    "error_text": "0 - VIN decoded clean. Check Digit (9th position) is correct",
    "fuel_type_primary": "Gasoline",
    "fuel_type_secondary": null,
    "gvwr": "Class 1C: 4,001 - 5,000 lb (1,814 - 2,268 kg)",
    "make": "HONDA",
    "make_id": 474,
    "manufacturer": "AMERICAN HONDA MOTOR CO., INC.",
    "manufacturer_id": 988,
    "model": "Accord",
    "model_id": 1861,
    "model_year": 2003,
    "ncsa_body_type": null,
    "ncsa_make": null,
    "ncsa_model": null,
    "plant_city": "MARYSVILLE",
    "plant_company_name": null,
    "plant_country": "UNITED STATES (USA)",
    "plant_state": "OHIO"
  },
  "vin": "1HGCM82633A004352"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `vehicle.vin` | The VIN string that was submitted and processed. |
| `vehicle.decoded_clean` | Boolean flag indicating whether the VIN decoded successfully without check digit or formatting errors. |
| `vehicle.error_codes[]` | Array of vPIC error code strings, where '0' indicates a clean decode and '6' indicates an incomplete VIN. |
| `vehicle.make` | Standardized vehicle manufacturer brand name, such as 'HONDA'. |
| `vehicle.model` | Specific vehicle model name, such as 'Accord'. |
| `vehicle.model_year` | Four-digit vehicle model year as an integer. |
| `vehicle.body_class` | Normalized vehicle body category, such as 'Coupe' or 'Sedan'. |
| `vehicle.engine_hp` | Engine power rating in brake horsepower as a numeric string. |
| `vehicle.plant_country` | Country where the vehicle was assembled. |
| `vehicle.attributes` | Key-value map containing all populated raw vPIC attribute strings returned for the vehicle. |

### Notes

- The `vin` parameter accepts 5 to 17 alphanumeric characters and allows `*` as a wildcard for unknown positions.
- Providing `model_year` helps resolve partial VINs and disambiguates the 10th character across multi-decade year cycles.
- Set `extended` to `true` to include additional NCSA mapping fields and expanded error descriptions.
- To look up valid vehicle makes or browse available variables, use [vpic-nhtsa-dot/list-makes](list-makes.md) or [vpic-nhtsa-dot/list-variables](list-variables.md).
- Data comes from NHTSA vPIC vehicle decoder and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vpic-nhtsa-dot/decode-vin.json`](../../../catalog/models/vpic-nhtsa-dot/decode-vin.json) · Store page: https://www.sandbase.ai/model/vpic-nhtsa-dot/decode-vin
