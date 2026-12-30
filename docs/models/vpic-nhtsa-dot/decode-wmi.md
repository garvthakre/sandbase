# NHTSA vPIC vehicle decoder Decode Wmi API: pricing, parameters and code examples

`vpic-nhtsa-dot/decode-wmi` · data API · NHTSA vPIC vehicle decoder · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa-vpic-vehicle-decoder.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vpic-nhtsa-dot%2Fdecode-wmi#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Identify who built a vehicle from a VIN prefix without a full VIN, or check whether a WMI is registered with NHTSA.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Fdecode-wmi#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Fdecode-wmi#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vpic-nhtsa-dot/decode-wmi", "wmi": "1HG"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vpic-nhtsa-dot/decode-wmi', {'wmi': '1HG'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vpic-nhtsa-dot/decode-wmi", {
  "wmi": "1HG"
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
	result, err := c.Run(ctx, "vpic-nhtsa-dot/decode-wmi", sandbase.Params{
		"wmi": "1HG",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vpic-nhtsa-dot/decode-wmi` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `wmi` | string | yes | Three-character WMI such as `1HG`, or a six-character WMI with extension. Case-insensitive. Pattern: ^([A-Za-z0-9]{3}\|[A-Za-z0-9]{6})$.  |

## Details

This API decodes a World Manufacturer Identifier (WMI) into its official NHTSA registration details. It requires a single 3-character WMI code or a 6-character extended WMI. The response provides the legal manufacturer name, common brand name, make, and registered vehicle type.

### Use cases

- Identify a vehicle manufacturer and brand using only the first three characters of a VIN.
- Verify whether a newly observed WMI prefix is officially registered with the NHTSA.
- Classify vehicle makes and vehicle types at the entry stage of an inventory intake pipeline.
- Map formal corporate manufacturer entities to consumer-facing brand names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vpic-nhtsa-dot/decode-wmi" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"wmi": "1HG"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `wmi` | string | Yes | Three-character WMI such as `1HG`, or a six-character WMI with extension. Case-insensitive. Pattern: ^([A-Za-z0-9]{3}/[A-Za-z0-9]{6})$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://vpic.nhtsa.dot.gov/api/vehicles/DecodeWMI/1HG?format=json",
  "common_name": "Honda",
  "created_on": "2015-03-26",
  "date_available_to_public": "2015-01-01",
  "make": "HONDA",
  "manufacturer_name": "AMERICAN HONDA MOTOR CO., INC.",
  "observed_at_ms": 1798476170622,
  "parent_company_name": null,
  "updated_on": null,
  "url": null,
  "vehicle_type": "Passenger Car",
  "wmi": "1HG"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `wmi` | The queried three- or six-character World Manufacturer Identifier code. |
| `manufacturer_name` | The full legal registered name of the manufacturing company. |
| `common_name` | The common trade or commercial name associated with the manufacturer. |
| `make` | The registered vehicle make associated with this identifier. |
| `vehicle_type` | The primary category of vehicle registered under this WMI, such as Passenger Car. |
| `parent_company_name` | The corporate parent organization of the manufacturer, or null if unlisted. |
| `created_on` | The date the record was entered into the registry, formatted as YYYY-MM-DD. |
| `date_available_to_public` | The effective public release date of the registration, formatted as YYYY-MM-DD. |

### Notes

- The `wmi` parameter accepts either 3 or 6 alphanumeric characters and is case-insensitive.
- Fields such as `parent_company_name`, `updated_on`, and `url` return null if the manufacturer has not provided that information to NHTSA.
- To look up full vehicle specifications from an entire 17-character VIN rather than just the prefix, use [vpic-nhtsa-dot/decode-vin](decode-vin.md).
- To search or retrieve all registered WMI codes across manufacturers, use [vpic-nhtsa-dot/list-wmis](list-wmis.md).
- Data comes from NHTSA vPIC vehicle decoder and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vpic-nhtsa-dot/decode-wmi.json`](../../../catalog/models/vpic-nhtsa-dot/decode-wmi.json) · Store page: https://www.sandbase.ai/model/vpic-nhtsa-dot/decode-wmi
