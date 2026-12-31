# USACE National Inventory of Dams Name Suggestions API: pricing, parameters and code examples

`nid-sec-usace-army-mil/dams-suggest-dams` · data API · USACE National Inventory of Dams · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usace-national-inventory-of-dams.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nid-sec-usace-army-mil%2Fdams-suggest-dams#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up a dam's Federal ID or internal ID from its name, or discover matching geographic contexts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nid-sec-usace-army-mil%2Fdams-suggest-dams#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nid-sec-usace-army-mil%2Fdams-suggest-dams#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nid-sec-usace-army-mil/dams-suggest-dams", "query": "Hoover"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nid-sec-usace-army-mil/dams-suggest-dams', {'query': 'Hoover'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nid-sec-usace-army-mil/dams-suggest-dams", {
  "query": "Hoover"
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
	result, err := c.Run(ctx, "nid-sec-usace-army-mil/dams-suggest-dams", sandbase.Params{
		"query": "Hoover",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nid-sec-usace-army-mil/dams-suggest-dams` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Dam name or location text to search (e.g. Hoover, Oroville).  |

## Details

The USACE National Inventory of Dams Suggest Dams API provides autocomplete suggestions for dam names and geographic locations based on a text query. It returns matching dam records with their identifiers alongside geographic contexts such as cities and states. The endpoint requires a single search string representing a dam name or location.

### Use cases

- Resolving a common dam name to its unique federal or internal database ID.
- Building search-as-you-type autocomplete inputs for dam management applications.
- Identifying which county and state a specific dam is located in when multiple dams share the same name.
- Finding standardized geographic context values like cities or states to refine broader dam searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nid-sec-usace-army-mil/dams-suggest-dams" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Hoover"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Dam name or location text to search (e.g. Hoover, Oroville). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "contexts": [
    {
      "name": "CITY",
      "suggestion": "Hoover",
      "value": "Hoover"
    }
  ],
  "dams": [
    {
      "county_state": "Nodaway, Missouri",
      "federal_id": "MO10704",
      "id": "493627",
      "name": "Hoover-Frankum Watershed Dam A-23"
    }
  ],
  "query": "Hoover"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The exact search string submitted in the request. |
| `contexts[]` | List of geographic location suggestions matching the query text. |
| `contexts[].name` | The classification level of the geographic context, such as CITY or CITY STATE. |
| `contexts[].suggestion` | The display label for the geographic context, often using state abbreviations. |
| `contexts[].value` | The full standardized name of the geographic context, such as full city and state names. |
| `dams[]` | List of dam records that match the submitted query text. |
| `dams[].id` | The unique internal identifier for the dam in the National Inventory of Dams database. |
| `dams[].federal_id` | The official federal identifier assigned to the dam, such as NV10122. |
| `dams[].name` | The registered name of the dam. |
| `dams[].county_state` | The county and state where the dam is located, formatted as County, State. |

### Notes

- Accepts partial or full dam names as well as geographic place names in the query parameter.
- The returned internal `id` can be used to retrieve full structure details using [nid-sec-usace-army-mil/dams-get-dam](dams-get-dam.md).
- The response separates matches into two distinct lists: geographic areas (`contexts`) and specific structures (`dams`).
- Data comes from USACE National Inventory of Dams and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nid-sec-usace-army-mil/dams-suggest-dams.json`](../../../catalog/models/nid-sec-usace-army-mil/dams-suggest-dams.json) · Store page: https://www.sandbase.ai/model/nid-sec-usace-army-mil/dams-suggest-dams
