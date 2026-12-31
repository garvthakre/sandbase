# Data USA Dimension Members API: pricing, parameters and code examples

`datausa/list-members` · data API · Data USA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/data-usa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datausa%2Flist-members#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Looking up valid member keys to pass in include filters for query_data.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datausa%2Flist-members#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datausa%2Flist-members#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datausa/list-members", "cube": "acs_yg_total_population_5", "level": "State"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datausa/list-members', {'cube': 'acs_yg_total_population_5', 'level': 'State'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datausa/list-members", {
  "cube": "acs_yg_total_population_5",
  "level": "State"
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
	result, err := c.Run(ctx, "datausa/list-members", sandbase.Params{
		"cube": "acs_yg_total_population_5",
		"level": "State",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datausa/list-members` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cube` | string | yes | Tesseract cube name (e.g. acs_yg_total_population_5).  |
| `level` | string | yes | Dimension level name (e.g. State, Nation, Year).  |
| `limit` | number |  | Maximum members to return (default 60, max 500).  |
| `query` | string |  | Optional case-insensitive substring filter on member caption or key.  |

## Details

This API returns the dimension members, including keys and captions, for a specific Data USA Tesseract cube and hierarchy level. It requires a cube name and a level name, such as State or Year. You can also provide an optional text query to filter members or a limit parameter to restrict the number of returned records.

### Use cases

- Retrieve geographic identifiers, such as state FIPS keys, to construct query filters.
- Populate dropdown menus with readable dimension labels mapped to their underlying keys.
- Search for a specific member key using a partial name search.
- List all available years or categories supported by a specific data cube.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datausa/list-members" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cube": "acs_yg_total_population_5", "level": "State"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cube` | string | Yes | Tesseract cube name (e.g. acs_yg_total_population_5). |
| `level` | string | Yes | Dimension level name (e.g. State, Nation, Year). |
| `limit` | number | No | Maximum members to return (default 60, max 500). |
| `query` | string | No | Optional case-insensitive substring filter on member caption or key. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cube": "acs_yg_total_population_5",
  "item_count": 52,
  "items": [
    {
      "caption": "Alabama",
      "key": "04000US01"
    }
  ],
  "level": "State",
  "source_url": "https://api.datausa.io/tesseract/members?cube=acs_yg_total_population_5&level=State",
  "total": 52
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cube` | Identifier of the Tesseract cube that was queried. |
| `level` | Name of the dimension hierarchy level returned, such as State or Year. |
| `item_count` | Number of member objects included in the items array of this response. |
| `total` | Total number of members available for the specified cube and level. |
| `items[]` | Array of member records matching the request parameters. |
| `items[].caption` | Display label or common name for the dimension member, such as a state or entity name. |
| `items[].key` | Unique string code representing the dimension member to be used in query filters. |
| `source_url` | Full URL endpoint generated for this specific member query. |

### Notes

- The `limit` parameter defaults to 60 and accepts a maximum value of 500.
- Use the `query` parameter to perform case-insensitive substring searches against member keys and captions.
- Member keys obtained from this endpoint can be passed into dimension filters when querying data via [datausa/query-data](query-data.md).
- Valid cube identifiers can be retrieved from [datausa/list-cubes](list-cubes.md).
- Data comes from Data USA and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datausa/list-members.json`](../../../catalog/models/datausa/list-members.json) · Store page: https://www.sandbase.ai/model/datausa/list-members
