# Visor Specs Model API: pricing, parameters and code examples

`visor/specs-model` · data API · Visor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/visor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=visor%2Fspecs-model#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Read one model's years, with trim and configuration counts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fspecs-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fspecs-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "visor/specs-model", "make": "audi", "model_param": "q5"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('visor/specs-model', {'make': 'audi', 'model_param': 'q5'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("visor/specs-model", {
  "make": "audi",
  "model_param": "q5"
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
	result, err := c.Run(ctx, "visor/specs-model", sandbase.Params{
		"make": "audi",
		"model_param": "q5",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/visor/specs-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string | yes | Make slug, such as ford.  |
| `model_param` | string | yes | Model slug, such as f_150.  |

## Details

This API returns specification data for a single vehicle model node, listing its available model years along with trim and configuration counts. It requires a vehicle make slug and a model slug as request parameters.

### Use cases

- Populate model year filter dropdowns on automotive inventory and search platforms.
- Display available trim and configuration counts across all production years of a model.
- Navigate down the specification tree from a model node to specific model year nodes.
- Verify catalog coverage and available model years for a specific vehicle line.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/visor/specs-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "audi", "model_param": "q5"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | Yes | Make slug, such as ford. |
| `model_param` | string | Yes | Model slug, such as f_150. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "children": [
      {
        "name": "2027",
        "spec_ref": "us/audi/q5/2027"
      }
    ],
    "level": "model",
    "name": "Q5",
    "parent": {
      "name": "Audi",
      "spec_ref": "us/audi"
    },
    "spec_ref": "us/audi/q5",
    "years": [
      {
        "configuration_count": 1,
        "spec_ref": "us/audi/q5/2027",
        "trim_count": 1,
        "year": 2027,
        "year_label": "2027"
      }
    ]
  },
  "meta": {
    "attribution": "Contains information from OpenSpec (https://openspec.visor.vin), made available under the Open Database License (ODbL) v1.0. License terms: https://openspec....",
    "explorer_url": "https://openspec.visor.vin/us/audi/q5",
    "release": "04a6b5d"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.name` | Display name of the vehicle model, such as 'Q5'. |
| `data.spec_ref` | Canonical reference string identifying the model node in the specification hierarchy. |
| `data.parent.spec_ref` | Specification reference path for the parent make node. |
| `data.children[].spec_ref` | Specification reference path for a child model year node. |
| `data.years[].year` | Four-digit integer indicating the model year. |
| `data.years[].trim_count` | Total count of distinct vehicle trims cataloged for that model year. |
| `data.years[].configuration_count` | Total count of distinct vehicle configurations cataloged for that model year. |
| `meta.explorer_url` | Web URL linking to this model node in the OpenSpec browser. |

### Notes

- Valid `make` and `model_param` slugs can be retrieved using [visor/specs-resolve](specs-resolve.md) or via [visor/specs-make](specs-make.md).
- To retrieve detailed specs for a specific year, pass the year's reference string to [visor/specs-year](specs-year.md).
- Unrecognized make or model slugs result in an HTTP 404 response.
- In response properties, `null` indicates that a value is unknown, not that an attribute is zero or unequipped.
- Data comes from Visor and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/visor/specs-model.json`](../../../catalog/models/visor/specs-model.json) · Store page: https://www.sandbase.ai/model/visor/specs-model
