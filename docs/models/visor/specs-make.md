# Visor Specs Make API: pricing, parameters and code examples

`visor/specs-make` · data API · Visor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/visor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=visor%2Fspecs-make#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Read one make's models and the years each model spans.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fspecs-make#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fspecs-make#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "visor/specs-make", "make": "audi"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('visor/specs-make', {'make': 'audi'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("visor/specs-make", {
  "make": "audi"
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
	result, err := c.Run(ctx, "visor/specs-make", sandbase.Params{
		"make": "audi",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/visor/specs-make` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string | yes | Make slug, such as ford.  |

## Details

The Visor Specs Make API returns specification metadata for an automotive manufacturer, including its models and their production year spans. It requires a single make slug parameter, such as 'audi' or 'ford'. The response provides child node references that allow navigation deeper into the vehicle specification hierarchy.

### Use cases

- Populate make and model selector dropdowns with accurate production year boundaries.
- Retrieve the spec reference paths required to query individual model details.
- Determine the first and last recorded production years for all models under a brand.
- Validate manufacturer catalog entries against standardized vehicle specification trees.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/visor/specs-make" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "audi"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | Yes | Make slug, such as ford. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "children": [
      {
        "name": "A3",
        "spec_ref": "us/audi/a3"
      }
    ],
    "level": "make",
    "models": [
      {
        "first_year": 2006,
        "last_year": 2027,
        "name": "A3",
        "spec_ref": "us/audi/a3"
      }
    ],
    "name": "Audi",
    "parent": null,
    "spec_ref": "us/audi"
  },
  "meta": {
    "attribution": "Contains information from OpenSpec (https://openspec.visor.vin), made available under the Open Database License (ODbL) v1.0. License terms: https://openspec....",
    "explorer_url": "https://openspec.visor.vin/us/audi",
    "release": "04a6b5d"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.name` | Display name of the automotive manufacturer. |
| `data.level` | Hierarchy level of the node, which is 'make'. |
| `data.spec_ref` | Unique OpenSpec path identifier for the make. |
| `data.parent` | Parent node reference in the specification tree, which is null at the make level. |
| `data.models[].name` | Name of a vehicle model produced under this make. |
| `data.models[].first_year` | Earliest recorded model year as a four-digit integer. |
| `data.models[].last_year` | Latest or current recorded model year as a four-digit integer. |
| `data.models[].spec_ref` | OpenSpec reference string used to query this model's node. |
| `data.children[].spec_ref` | OpenSpec reference string for an immediate child node in the tree hierarchy. |
| `meta.explorer_url` | URL to inspect this make's specification node in a web browser. |

### Notes

- The 'make' parameter must be a valid slug, which can be retrieved using [visor/specs-resolve](specs-resolve.md).
- Passing an unknown or invalid make slug returns a 404 response.
- A null value in any field signifies unknown or missing data rather than zero or unequipped status.
- Use the returned 'data.models[].spec_ref' values with [visor/specs-model](specs-model.md) to view detailed model data.
- Data comes from Visor and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/visor/specs-make.json`](../../../catalog/models/visor/specs-make.json) · Store page: https://www.sandbase.ai/model/visor/specs-make
