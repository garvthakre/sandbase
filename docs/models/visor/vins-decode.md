# Visor Vins Decode API: pricing, parameters and code examples

`visor/vins-decode` · data API · Visor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/visor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=visor%2Fvins-decode#inspect)

**Price:** variable (reference: $0.2) · **Modes:** sync

Decode any 17-character VIN (beta), including vehicles Visor never listed: OpenSpec spec_ref, candidates, build, and base pricing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.2)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fvins-decode#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fvins-decode#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "visor/vins-decode", "vin": "5YJ3E1EB5KF123456"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('visor/vins-decode', {'vin': '5YJ3E1EB5KF123456'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("visor/vins-decode", {
  "vin": "5YJ3E1EB5KF123456"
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
	result, err := c.Run(ctx, "visor/vins-decode", sandbase.Params{
		"vin": "5YJ3E1EB5KF123456",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/visor/vins-decode` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `vin` | string | yes | 17-character VIN, case-insensitive. I, O, and Q are not valid VIN characters.  |
| `include` | string |  | Comma-separated optional expansions: evidence (VIN-specific trim, colors, installed options, build month, original market, and combined MSRP when available), window_sticker (implies evidence and adds a short-lived…  |

## Details

The Visor Vins Decode API decodes 17-character vehicle identification numbers (VINs) into vehicle specifications, candidate trim configurations, and build details. It requires a 17-character VIN string and supports an optional parameter to request extended evidence, window sticker links, or full specification attributes.

### Use cases

- Identify the make, model, year, and powertrain type from a raw VIN string.
- Validate the check digit and structural validity of an input VIN.
- Retrieve assembly plant and production location details for a specific vehicle.
- List potential vehicle trims and configurations matching a pattern-decoded VIN.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/visor/vins-decode" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"vin": "5YJ3E1EB5KF123456"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `vin` | string | Yes | 17-character VIN, case-insensitive. I, O, and Q are not valid VIN characters. |
| `include` | string | No | Comma-separated optional expansions: evidence (VIN-specific trim, colors, installed options, build month, original market, and combined MSRP when available), window_sticker (implies evidence and adds a short-lived window sticker PDF link), attributes (full OpenSpec attributes). Omit for a free pattern decode. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "basis": "vin_pattern",
    "build": {
      "attributes": null,
      "axis_values": {
        "body_style": "sedan"
      },
      "configuration": null,
      "exterior_color": null,
      "interior_color": null,
      "make": "Tesla",
      "model": "Model 3",
      "options": null,
      "pricing": {
        "base_msrp": null,
        "combined_msrp": null,
        "destination_charge": null
      },
      "production": {
        "build_month": null,
        "build_month_source": null,
        "city": "Fremont",
        "country": "United States",
        "original_market": null,
        "plant": "Fremont",
        "state": "California"
      },
      "summary": {
        "body_style": "sedan",
        "cylinders": null,
        "doors": 4,
        "drivetrain": "awd",
        "engine": null,
        "horsepower": null,
        "powertrain_type": "bev",
        "seating_capacity": 5,
        "transmission": "direct_drive",
        "transmission_speeds": null
      },
      "trim": null,
      "window_sticker": null,
      "year": 2019,
      "year_label": "2019"
    },
    "candidates": [
      "us/tesla/model_3/2019/long_range_awd/base"
    ],
    "check_digit_valid": true,
    "explorer_url": "https://openspec.visor.vin/us/tesla/model-3/2019",
    "grain": "year",
    "release": "04a6b5d",
    "spec_ref": "us/tesla/model_3/2019",
    "unroutable_reason": null,
    "vin": "5YJ3E1EB5KF123456"
  },
  "meta": {
    "attribution": "Catalog fields (identity, attributes, base pricing, and assembly plant) contain information from OpenSpec (https://openspec.visor.vin), made available under ...",
    "billed": false,
    "terms": "https://visor.vin/legal/api-license/2026-12-26.html"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.basis` | The fidelity level used to decode the vehicle, such as 'factory_build', 'market_evidence', 'archive_evidence', 'vin_pattern', or 'unroutable'. |
| `data.build.make` | The manufacturing brand name of the vehicle. |
| `data.build.model` | The model designation of the vehicle. |
| `data.build.production.plant` | The name of the assembly plant where the vehicle was manufactured. |
| `data.build.summary.powertrain_type` | The category of propulsion system, such as 'bev' for battery electric vehicles. |
| `data.candidates[]` | A spec identifier string for a possible trim and configuration variant matching the VIN pattern. |
| `data.check_digit_valid` | A boolean indicating whether the VIN's internal check digit passes validation rules. |
| `data.spec_ref` | The standard OpenSpec catalog reference string representing the resolved vehicle specification. |
| `data.unroutable_reason` | The reason why a VIN could not be decoded, or null if decoding succeeded. |
| `meta.billed` | A boolean indicating whether the API execution counted as a billable transaction. |

### Notes

- Input VINs must be 17 characters, case-insensitive, and cannot contain the letters I, O, or Q.
- When a VIN is invalid or cannot be decoded, `data.basis` returns as 'unroutable' and `data.build` is null.
- To obtain active listing status, dealer information, and vehicle photos for a decoded VIN, use [visor/vins-lookup](vins-lookup.md).
- Data comes from Visor and is returned as the source publishes it.

### Pricing

$0.2 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/visor/vins-decode.json`](../../../catalog/models/visor/vins-decode.json) · Store page: https://www.sandbase.ai/model/visor/vins-decode
