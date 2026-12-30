# Visor Specs Resolve API: pricing, parameters and code examples

`visor/specs-resolve` · data API · Visor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/visor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=visor%2Fspecs-resolve#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Turn text such as 2026 F-150 Lariat into ranked OpenSpec spec_refs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fspecs-resolve#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fspecs-resolve#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

Replace `<q>` with your own values before running any example. Keep the surrounding JSON structure.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "visor/specs-resolve", "q": "<q>"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('visor/specs-resolve', {'q': '<q>'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("visor/specs-resolve", {
  "q": "<q>"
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
	result, err := c.Run(ctx, "visor/specs-resolve", sandbase.Params{
		"q": "<q>",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/visor/specs-resolve` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Text to resolve, such as 2026 F-150 Lariat, Mazda3, or TRD Off Road. At most 200 characters.  |

## Details

The Visor Specs Resolve API accepts freeform vehicle search text and returns a ranked list of canonical specification identifiers. It requires a single query parameter containing vehicle terms such as make, model, year, trim, or package. Each match returns the display name, canonical reference path, and hierarchy depth level.

### Use cases

- Resolving user-entered vehicle search strings into structured OpenSpec specification references.
- Mapping raw listing titles from external marketplaces to standardized vehicle trims.
- Powering autocomplete suggestions for vehicle makes, models, and trims in search bars.
- Determining the exact specification depth of a vehicle string to route requests to downstream detail endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/visor/specs-resolve" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "<q>"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Text to resolve, such as 2026 F-150 Lariat, Mazda3, or TRD Off Road. At most 200 characters. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "level": "model",
      "name": "Audi Q3",
      "spec_ref": "us/audi/q3"
    }
  ],
  "meta": {
    "attribution": "Contains information from OpenSpec (https://openspec.visor.vin), made available under the Open Database License (ODbL) v1.0. License terms: https://openspec...."
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data` | List of ranked vehicle specification matches ordered by relevance. |
| `data[].level` | Specification hierarchy depth of the matched entity, such as make, model, model year, trim, or configuration. |
| `data[].name` | Human-readable display name of the matched vehicle entity. |
| `data[].spec_ref` | Canonical slash-delimited reference identifier used to look up detailed specifications. |
| `meta` | Metadata object containing licensing and attribution information. |
| `meta.attribution` | License notice and data source attribution string for OpenSpec. |

### Notes

- The search query parameter `q` accepts strings up to 200 characters in length.
- When no records match the provided query string, the API returns an empty `data` array.
- Do not construct reference paths from `name`; pass the raw `spec_ref` string directly into depth-specific APIs such as [visor/specs-model](specs-model.md) or [visor/specs-trim](specs-trim.md).
- Data comes from Visor and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/visor/specs-resolve.json`](../../../catalog/models/visor/specs-resolve.json) · Store page: https://www.sandbase.ai/model/visor/specs-resolve
