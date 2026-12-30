# NHTSA vPIC vehicle decoder List Wmis API: pricing, parameters and code examples

`vpic-nhtsa-dot/list-wmis` · data API · NHTSA vPIC vehicle decoder · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa-vpic-vehicle-decoder.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vpic-nhtsa-dot%2Flist-wmis#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Map a manufacturer to the VIN prefixes it uses, or check which vehicle types a WMI covers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Flist-wmis#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Flist-wmis#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vpic-nhtsa-dot/list-wmis", "manufacturer": "987"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vpic-nhtsa-dot/list-wmis', {'manufacturer': '987'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vpic-nhtsa-dot/list-wmis", {
  "manufacturer": "987"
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
	result, err := c.Run(ctx, "vpic-nhtsa-dot/list-wmis", sandbase.Params{
		"manufacturer": "987",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vpic-nhtsa-dot/list-wmis` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `manufacturer` | string | yes | Numeric Mfr_ID (`987`) or a name fragment (`honda`).  |
| `vehicle_type` | string |  | Vehicle type name or numeric VehicleTypeId (`2` = Passenger Car, `1` = Motorcycle, `3` = Truck, `7` = MPV).  |

## Details

This API returns all World Manufacturer Identifiers (WMIs) assigned by NHTSA to a specific vehicle manufacturer, along with the associated vehicle types and database registration dates. It requires either a numeric manufacturer ID or a manufacturer name fragment, and it can optionally filter results by vehicle type.

### Use cases

- Retrieve all 3-character VIN prefixes (WMIs) associated with a given vehicle manufacturer.
- Determine which vehicle classifications a manufacturer is registered to build under a given WMI.
- Filter a manufacturer's WMI assignments down to a single vehicle category, such as passenger cars or trucks.
- Audit when a manufacturer's WMI records were created, updated, or made publicly available.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vpic-nhtsa-dot/list-wmis" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"manufacturer": "987"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `manufacturer` | string | Yes | Numeric Mfr_ID (`987`) or a name fragment (`honda`). |
| `vehicle_type` | string | No | Vehicle type name or numeric VehicleTypeId (`2` = Passenger Car, `1` = Motorcycle, `3` = Truck, `7` = MPV). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://vpic.nhtsa.dot.gov/api/vehicles/GetWMIsForManufacturer/987?format=json",
  "count": 7,
  "manufacturer": "987",
  "observed_at_ms": 1798476180143,
  "vehicle_type": null,
  "wmis": [
    {
      "country": null,
      "created_on": "2015-03-26",
      "date_available_to_public": "2015-01-01",
      "manufacturer_id": 987,
      "manufacturer_name": "HONDA MOTOR CO., LTD.",
      "updated_on": "2015-06-04",
      "vehicle_type": "Passenger Car",
      "wmi": "JHM"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of WMI records returned in the response. |
| `wmis[].wmi` | The 3-character World Manufacturer Identifier assigned to the manufacturer. |
| `wmis[].manufacturer_id` | NHTSA's unique numeric identifier for the vehicle manufacturer. |
| `wmis[].manufacturer_name` | The registered corporate name of the manufacturer. |
| `wmis[].vehicle_type` | The category of vehicle that the WMI applies to, such as Passenger Car or Multipurpose Passenger Vehicle (MPV). |
| `wmis[].country` | The country where the manufacturer is based, or null if unrecorded. |
| `wmis[].created_on` | The date the WMI record was created in the database, in YYYY-MM-DD format. |
| `wmis[].date_available_to_public` | The date the WMI assignment was made available to the public, in YYYY-MM-DD format. |
| `wmis[].updated_on` | The date the WMI record was last modified in YYYY-MM-DD format, or null if no updates occurred. |

### Notes

- The manufacturer parameter accepts either a numeric Mfr_ID (such as "987") or a text name fragment (such as "honda").
- The optional vehicle_type parameter accepts category names (such as "Passenger Car") or numeric IDs (such as "1" for Motorcycle, "2" for Passenger Car, "3" for Truck, or "7" for MPV).
- To decode a single known WMI code instead of querying by manufacturer, use [vpic-nhtsa-dot/decode-wmi](decode-wmi.md).
- Data comes from NHTSA vPIC vehicle decoder and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vpic-nhtsa-dot/list-wmis.json`](../../../catalog/models/vpic-nhtsa-dot/list-wmis.json) · Store page: https://www.sandbase.ai/model/vpic-nhtsa-dot/list-wmis
