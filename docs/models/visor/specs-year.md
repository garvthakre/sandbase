# Visor Specs Year API: pricing, parameters and code examples

`visor/specs-year` · data API · Visor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/visor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=visor%2Fspecs-year#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Read one model year's trims, configurations, options, and colors.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fspecs-year#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fspecs-year#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "visor/specs-year", "make": "audi", "model_param": "q5", "year": "2023"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('visor/specs-year', {'make': 'audi', 'model_param': 'q5', 'year': '2023'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("visor/specs-year", {
  "make": "audi",
  "model_param": "q5",
  "year": "2023"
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
	result, err := c.Run(ctx, "visor/specs-year", sandbase.Params{
		"make": "audi",
		"model_param": "q5",
		"year": "2023",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/visor/specs-year` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string | yes | Make slug, such as ford.  |
| `year` | string | yes | Four-digit model year.  |
| `model_param` | string | yes | Model slug, such as f_150.  |

## Details

The Visor Specs Year API returns vehicle specification data for a single model year, including available trims, configurations, paint colors, and optional equipment. It requires a vehicle make slug, model slug, and a four-digit year string. In the response hierarchy, missing or unknown values are represented as null rather than unequipped or zero.

### Use cases

- Display all available trims and base MSRPs for a specific vehicle model year.
- Present exterior color swatches and their associated upgrade costs for vehicle configuration tools.
- List factory options and packages alongside their standard or optional availability across trim tiers.
- Traverse down the specification tree to fetch individual trim and engine configurations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/visor/specs-year" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "audi", "model_param": "q5", "year": "2023"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | Yes | Make slug, such as ford. |
| `model_param` | string | Yes | Model slug, such as f_150. |
| `year` | string | Yes | Four-digit model year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "children": [
      {
        "name": "Premium",
        "spec_ref": "us/audi/q5/2023/premium"
      }
    ],
    "colors": [
      {
        "availability": {
          "premium": "optional",
          "premium_plus": "optional",
          "prestige": "optional"
        },
        "base_color": "white",
        "category": "exterior_color",
        "code": null,
        "excludes": [],
        "includes": [],
        "msrp": null,
        "name": "Arkona White",
        "paint_finish": "solid",
        "requires": [],
        "slug": "arkona_white"
      }
    ],
    "configurations": [
      {
        "code": "FYGBZY",
        "destination_charge": 1195,
        "msrp": 44200,
        "name": "Premium 40 TFSI",
        "spec_ref": "us/audi/q5/2023/premium/2_0l_40_tfsi",
        "trim": "us/audi/q5/2023/premium"
      }
    ],
    "level": "year",
    "name": "2023",
    "options": [
      {
        "availability": {
          "premium": "optional",
          "premium_plus": "standard",
          "prestige": "standard"
        },
        "category": "audio",
        "code": null,
        "excludes": [],
        "includes": [],
        "msrp": 950,
        "name": "Bang and Olufsen sound system with 3D sound",
        "requires": [],
        "slug": "bang_olufsen_3d_sound"
      }
    ],
    "parent": {
      "name": "Q5",
      "spec_ref": "us/audi/q5"
    },
    "spec_ref": "us/audi/q5/2023",
    "trims": [
      {
        "configuration_count": 3,
        "name": "Premium",
        "spec_ref": "us/audi/q5/2023/premium",
        "starting_msrp": 44200
      }
    ]
  },
  "meta": {
    "attribution": "Contains information from OpenSpec (https://openspec.visor.vin), made available under the Open Database License (ODbL) v1.0. License terms: https://openspec....",
    "explorer_url": "https://openspec.visor.vin/us/audi/q5/2023",
    "release": "04a6b5d"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.spec_ref` | Canonical spec reference path identifying this specific vehicle year node. |
| `data.parent.spec_ref` | Canonical spec reference path pointing to the parent model node. |
| `data.trims[].name` | Name of the trim level available for the vehicle year. |
| `data.trims[].starting_msrp` | Base manufacturer suggested retail price for the trim level in whole US dollars. |
| `data.configurations[].code` | Manufacturer order or package code identifying the specific vehicle configuration. |
| `data.configurations[].destination_charge` | Factory destination and delivery fee in whole US dollars. |
| `data.colors[].availability` | Map of trim slugs to availability statuses, such as 'optional' or 'standard'. |
| `data.colors[].msrp` | Additional cost in whole US dollars for the paint option, or null if included or unknown. |
| `data.options[].category` | Functional categorization of the option, such as 'audio' or 'exterior_accessory'. |
| `meta.explorer_url` | Direct URL to view this vehicle year node on the OpenSpec web explorer. |

### Notes

- The `year` parameter must be a four-digit string matching the spec reference, or include a half-year (such as '.5') when present in the reference.
- A value of `null` indicates that the data point is unknown, not that an option is missing, unequipped, or zero dollars.
- Invalid or unrecognized make, model, or year combinations return an HTTP 404 status code.
- To retrieve granular details for specific child items returned in `trims[]` or `configurations[]`, query [visor/specs-trim](specs-trim.md) or [visor/specs-configuration](specs-configuration.md).
- Data comes from Visor and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/visor/specs-year.json`](../../../catalog/models/visor/specs-year.json) · Store page: https://www.sandbase.ai/model/visor/specs-year
