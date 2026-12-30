# Visor Specs Trim API: pricing, parameters and code examples

`visor/specs-trim` · data API · Visor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/visor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=visor%2Fspecs-trim#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Read one trim's configurations, options, and colors.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fspecs-trim#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fspecs-trim#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "visor/specs-trim", "make": "ford", "model_param": "f_150", "year": "2023", "trim": "lariat"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('visor/specs-trim', {'make': 'ford', 'model_param': 'f_150', 'year': '2023', 'trim': 'lariat'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("visor/specs-trim", {
  "make": "ford",
  "model_param": "f_150",
  "year": "2023",
  "trim": "lariat"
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
	result, err := c.Run(ctx, "visor/specs-trim", sandbase.Params{
		"make": "ford",
		"model_param": "f_150",
		"year": "2023",
		"trim": "lariat",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/visor/specs-trim` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string | yes | Make slug, such as ford.  |
| `trim` | string | yes | Trim slug, such as lariat.  |
| `year` | string | yes | Four-digit model year.  |
| `model_param` | string | yes | Model slug, such as f_150.  |

## Details

The Visor Specs Trim API retrieves detailed specification data for a specific vehicle trim level, representing a single node in the OpenSpec hierarchy. It requires four URL slug parameters: make, model, model year, and trim. The response includes available child configurations, paint colors, pricing, factory options, and a reference to the parent year node.

### Use cases

- Display all available exterior colors, paint finishes, and color-specific MSRPs for a vehicle trim.
- List manufacturer options and packages with pricing, option codes, and requirement rules.
- Present a list of distinct body and powertrain configurations belonging to a specific trim level.
- Navigate upward to the model year using [visor/specs-year](specs-year.md) or downward into specific builds using [visor/specs-configuration](specs-configuration.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/visor/specs-trim" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "ford", "model_param": "f_150", "year": "2023", "trim": "lariat"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | Yes | Make slug, such as ford. |
| `model_param` | string | Yes | Model slug, such as f_150. |
| `year` | string | Yes | Four-digit model year. |
| `trim` | string | Yes | Trim slug, such as lariat. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "children": [
      {
        "name": "Lariat 4x2 SuperCrew 5.5ft Bed 2.7L V6 Turbo",
        "spec_ref": "us/ford/f_150/2023/lariat/supercrew_4x2_55_27_ecoboost"
      }
    ],
    "colors": [
      {
        "base_color": "black",
        "category": "exterior_color",
        "code": "UM",
        "excludes": [],
        "includes": [],
        "msrp": null,
        "name": "Agate Black Metallic",
        "paint_finish": "metallic",
        "requires": [],
        "slug": "agate_black_metallic",
        "status": "optional"
      }
    ],
    "configurations": [
      {
        "code": null,
        "destination_charge": 1895,
        "msrp": 57480,
        "name": "Lariat 4x2 SuperCrew 5.5ft Bed 2.7L V6 Turbo",
        "spec_ref": "us/ford/f_150/2023/lariat/supercrew_4x2_55_27_ecoboost"
      }
    ],
    "level": "trim",
    "name": "Lariat",
    "options": [
      {
        "category": "audio",
        "code": "583",
        "excludes": [],
        "includes": [],
        "msrp": 610,
        "name": "B and O Sound System by Bang and Olufsen",
        "requires": [],
        "slug": "b_o_sound_system",
        "status": "optional"
      }
    ],
    "parent": {
      "name": "2023",
      "spec_ref": "us/ford/f_150/2023"
    },
    "spec_ref": "us/ford/f_150/2023/lariat"
  },
  "meta": {
    "attribution": "Contains information from OpenSpec (https://openspec.visor.vin), made available under the Open Database License (ODbL) v1.0. License terms: https://openspec....",
    "explorer_url": "https://openspec.visor.vin/us/ford/f-150/2023?trim=lariat",
    "release": "04a6b5d"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.spec_ref` | The OpenSpec canonical reference path identifying this specific vehicle trim node. |
| `data.name` | The marketing or consumer-facing name of the vehicle trim. |
| `data.children[].spec_ref` | The canonical specification reference identifier for a child configuration under this trim. |
| `data.colors[].paint_finish` | The finish style applied to the exterior paint, such as metallic or solid. |
| `data.colors[].msrp` | The manufacturer suggested retail price for the color option in whole currency units, or null if unknown or standard. |
| `data.configurations[].msrp` | The base manufacturer suggested retail price for the configuration in whole currency units. |
| `data.configurations[].destination_charge` | The manufacturer delivery and destination fee for the configuration in whole currency units. |
| `data.options[].category` | The functional classification category of the option item, such as audio. |
| `data.parent.spec_ref` | The canonical specification reference for the parent node, pointing to the model year. |

### Notes

- A null value represents unknown data rather than an unequipped item or a cost of zero.
- Input slugs like make, model_param, and trim must be formatted in lowercase snake_case (for example, f_150 and lariat).
- Requesting a trim or specification reference that does not exist returns an HTTP 404 response.
- To retrieve full mechanical specifications for any item in `data.configurations`, pass its `spec_ref` to [visor/specs-configuration](specs-configuration.md).
- Data comes from Visor and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/visor/specs-trim.json`](../../../catalog/models/visor/specs-trim.json) · Store page: https://www.sandbase.ai/model/visor/specs-trim
