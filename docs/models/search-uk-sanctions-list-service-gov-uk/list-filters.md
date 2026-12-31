# UK Sanctions List Search Filter Options API: pricing, parameters and code examples

`search-uk-sanctions-list-service-gov-uk/list-filters` · data API · UK Sanctions List Search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-sanctions-list-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=search-uk-sanctions-list-service-gov-uk%2Flist-filters#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a filtered search_designations call, to pick valid regime or measure values.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=search-uk-sanctions-list-service-gov-uk%2Flist-filters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=search-uk-sanctions-list-service-gov-uk%2Flist-filters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "search-uk-sanctions-list-service-gov-uk/list-filters"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('search-uk-sanctions-list-service-gov-uk/list-filters', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("search-uk-sanctions-list-service-gov-uk/list-filters", {});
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
	result, err := c.Run(ctx, "search-uk-sanctions-list-service-gov-uk/list-filters", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/search-uk-sanctions-list-service-gov-uk/list-filters` with the body above minus `model`.

## Details

This API returns the accepted filter vocabularies for querying the UK Sanctions List, organized into designation sources, designation types, regimes, and imposed sanctions measures. Each item includes a human-readable display label and a query value. The endpoint takes an empty request body and requires no parameters.

### Use cases

- Populate dropdown menus and filter controls in a sanctions screening interface.
- Validate user-selected regimes and measures before submitting a search query.
- Identify supported target categories such as individuals, entities, and ships.
- Synchronize local configuration caches with current UK Sanctions List filter options.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/search-uk-sanctions-list-service-gov-uk/list-filters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "designation_sources": [
    {
      "display_text": "UK",
      "value": "UK"
    }
  ],
  "designation_types": [
    {
      "display_text": "Entity",
      "value": "Entity"
    }
  ],
  "observed_at_ms": 1798473574487,
  "regimes": [
    {
      "display_text": "Afghanistan",
      "value": "Afghanistan"
    }
  ],
  "sanctions_imposed": [
    {
      "alternative_sanction": false,
      "display_text": "Arms embargo",
      "value": "Arms embargo"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds when the filter list was recorded. |
| `designation_sources[].display_text` | Human-readable label for the designation source, such as "UK" or "UN". |
| `designation_sources[].value` | Filter value to submit for the designation source. |
| `designation_types[].display_text` | Human-readable label for the target classification, such as "Individual" or "Entity". |
| `designation_types[].value` | Filter value to submit for the designation type. |
| `regimes[].display_text` | Human-readable label for the sanctions regime, typically a country or crisis name. |
| `regimes[].value` | Filter value to submit for the sanctions regime. |
| `sanctions_imposed[].alternative_sanction` | Boolean indicating if the measure is an alternative sanction rather than a primary restriction. |
| `sanctions_imposed[].display_text` | Human-readable description of the imposed measure, such as "Asset freeze". |
| `sanctions_imposed[].value` | Filter value to submit for the sanctions-imposed measure. |

### Notes

- The endpoint takes no query or path parameters and expects an empty JSON body.
- Values returned across all categories map directly to the filter fields accepted by [search-designations](search-designations.md).
- The response is unpaginated and supplies the complete set of valid filter options in a single call.
- Data comes from UK Sanctions List Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/search-uk-sanctions-list-service-gov-uk/list-filters.json`](../../../catalog/models/search-uk-sanctions-list-service-gov-uk/list-filters.json) · Store page: https://www.sandbase.ai/model/search-uk-sanctions-list-service-gov-uk/list-filters
