# Utah Business Registration List Lookup Values API: pricing, parameters and code examples

`businessregistration-utah/list-lookup-values` · data API · Utah Business Registration · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/utah-business-registration.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=businessregistration-utah%2Flist-lookup-values#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need the entity_type key for a search_entities filter or want to know which statuses and status details the registry uses.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=businessregistration-utah%2Flist-lookup-values#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=businessregistration-utah%2Flist-lookup-values#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "businessregistration-utah/list-lookup-values", "kind": "entity_types"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('businessregistration-utah/list-lookup-values', {'kind': 'entity_types'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("businessregistration-utah/list-lookup-values", {
  "kind": "entity_types"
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
	result, err := c.Run(ctx, "businessregistration-utah/list-lookup-values", sandbase.Params{
		"kind": "entity_types",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/businessregistration-utah/list-lookup-values` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string | yes | Which dropdown list to return.  |

## Details

This API returns the key-value lookup records used by the Utah business registry's search forms, such as entity types, subtypes, statuses, and status details. It requires a single request parameter, kind, indicating which lookup category to fetch.

### Use cases

- Fetching valid entity type keys to use as filter parameters in the [businessregistration-utah/search-entities](search-entities.md) API.
- Populating user-facing form dropdowns with current Utah business entity categories and subtypes.
- Translating registry status and status detail codes into human-readable labels for display.
- Auditing which business entity types and registration classifications are currently supported by the state.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/businessregistration-utah/list-lookup-values" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kind": "entity_types"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | Yes | Which dropdown list to return. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "kind": "entity_types",
  "observed_at_ms": 1798473433659,
  "source_url": "https://businessregistration.utah.gov/EntitySearch/GetOnlineBusinessSearchTypes?filterID=0&filterType=B",
  "values": [
    {
      "key": "",
      "value": "All"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of key-value entries returned in the values array. |
| `kind` | The category name of the requested lookup list, such as entity_types. |
| `observed_at_ms` | The Unix timestamp in milliseconds recording when the registry values were retrieved. |
| `source_url` | The Utah business registration URL where the dropdown data originated. |
| `values[]` | An array of lookup records containing registry keys and their corresponding display labels. |
| `values[].key` | The code or identifier used by the registry, which may be an empty string for default or catch-all selections. |
| `values[].value` | The plain-text descriptive label corresponding to the key. |

### Notes

- The request requires a JSON body containing the kind string corresponding to the desired list, such as entity_types.
- Keys retrieved from the entity_types lookup can be passed directly to the entity_type filter in [businessregistration-utah/search-entities](search-entities.md).
- Empty string or zero keys represent 'All' or unselected states in the registry's search interface.
- Data comes from Utah business registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/businessregistration-utah/list-lookup-values.json`](../../../catalog/models/businessregistration-utah/list-lookup-values.json) · Store page: https://www.sandbase.ai/model/businessregistration-utah/list-lookup-values
