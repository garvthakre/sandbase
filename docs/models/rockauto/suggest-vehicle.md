# RockAuto parts catalog Suggest Vehicle API: pricing, parameters and code examples

`rockauto/suggest-vehicle` · data API · RockAuto parts catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rockauto-parts-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rockauto%2Fsuggest-vehicle#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to turn a vehicle description into a carcode for list_catalog_children or list_parts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rockauto%2Fsuggest-vehicle#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rockauto%2Fsuggest-vehicle#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rockauto/suggest-vehicle", "text": "2015 toyota camry"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rockauto/suggest-vehicle', {'text': '2015 toyota camry'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rockauto/suggest-vehicle", {
  "text": "2015 toyota camry"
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
	result, err := c.Run(ctx, "rockauto/suggest-vehicle", sandbase.Params{
		"text": "2015 toyota camry",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rockauto/suggest-vehicle` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `text` | string | yes | Free text, e.g. `2015 toyota camry`.  |

## Details

This API resolves freeform vehicle text descriptions into matching catalog vehicle records. It accepts a single query string containing details such as year, make, model, and engine descriptors. The response returns an array of vehicle matches with their corresponding `carcode` identifiers and parsed attributes.

### Use cases

- Powering an autocomplete search bar for automotive make and model selection.
- Resolving user-submitted vehicle text strings into a RockAuto vehicle `carcode`.
- Identifying specific engine variants, such as hybrid versus standard gas engines, for a given model year.
- Detecting unparsed query terms through the `uninterpreted` field to handle unrecognized user input.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rockauto/suggest-vehicle" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "2015 toyota camry"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `text` | string | Yes | Free text, e.g. `2015 toyota camry`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "observed_at_ms": 1798474286387,
  "query": "2015 toyota camry",
  "suggestions": [
    {
      "carcode": "3308939",
      "engine": "2.5l l4",
      "label": "2015 toyota camry 2.5l l4",
      "make": "toyota",
      "markets": [
        "us"
      ],
      "model": "camry",
      "type": "Car",
      "uninterpreted": null,
      "year": "2015"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of vehicle suggestions returned for the query. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the query was processed. |
| `query` | The exact input string submitted for vehicle matching. |
| `suggestions[].carcode` | Unique string identifier representing the exact vehicle configuration. |
| `suggestions[].engine` | Displacement, cylinder configuration, and fuel type for the vehicle engine. |
| `suggestions[].label` | Full display label containing the vehicle year, make, model, and engine details. |
| `suggestions[].markets[]` | Two-letter country code for a geographic market where the vehicle model was sold. |
| `suggestions[].uninterpreted` | Trailing tokens from the input query that could not be mapped to catalog fields, or null if all terms matched. |
| `suggestions[].year` | The four-digit model year of the vehicle as a string. |

### Notes

- Pass the returned `suggestions[].carcode` directly into [rockauto/list-catalog-children](list-catalog-children.md) or [rockauto/list-parts](list-parts.md) to fetch compatible parts.
- Queries work best with standard formats like `year make model` or `year make model engine` (for example, `2015 toyota camry`).
- When a query cannot be completely matched, unparsed keywords remain in `suggestions[].uninterpreted` while partial matches are still returned.
- Data comes from RockAuto parts catalog and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rockauto/suggest-vehicle.json`](../../../catalog/models/rockauto/suggest-vehicle.json) · Store page: https://www.sandbase.ai/model/rockauto/suggest-vehicle
