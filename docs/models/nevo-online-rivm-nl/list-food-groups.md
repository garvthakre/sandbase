# RIVM NEVO-online List Food Groups API: pricing, parameters and code examples

`nevo-online-rivm-nl/list-food-groups` · data API · RIVM NEVO-online · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rivm-nevo-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nevo-online-rivm-nl%2Flist-food-groups#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find the exact food_group value for search_foods.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nevo-online-rivm-nl%2Flist-food-groups#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nevo-online-rivm-nl%2Flist-food-groups#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nevo-online-rivm-nl/list-food-groups"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nevo-online-rivm-nl/list-food-groups', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nevo-online-rivm-nl/list-food-groups", {});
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
	result, err := c.Run(ctx, "nevo-online-rivm-nl/list-food-groups", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nevo-online-rivm-nl/list-food-groups` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Lang.  |

## Details

This API returns the standard 27 food groups defined in the RIVM NEVO-online food composition database. It accepts an optional language parameter to fetch food group names localized in Dutch or another supported language.

### Use cases

- Populate category dropdown menus or filter buttons in a nutrition tracking interface.
- Look up exact food group names to use as filter parameters in the [nevo-online-rivm-nl/search-foods](search-foods.md) endpoint.
- Aggregate nutritional intake logs by recognized Dutch national food classification groups.
- Verify and synchronize local dietary category lists against the official NEVO online database schema.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nevo-online-rivm-nl/list-food-groups" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Lang. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 27,
  "groups": [
    {
      "name": "Aardappelen en knolgewassen"
    }
  ],
  "lang": "nl",
  "observed_at_ms": 1798475741517,
  "source_url": "https://nevo-online.rivm.nl/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of food groups returned in the response array. |
| `groups` | The list of standard NEVO food classification groups. |
| `groups[].name` | The localized display name of the food group category. |
| `lang` | The language code applied to the food group names, such as 'nl'. |
| `observed_at_ms` | The timestamp when the data was retrieved, expressed in milliseconds since the Unix epoch. |
| `source_url` | The origin URL of the RIVM NEVO-online database platform. |

### Notes

- The language can be specified using the 'lang' parameter (defaults to 'nl').
- Use the exact string from 'groups[].name' when filtering queries in [nevo-online-rivm-nl/search-foods](search-foods.md).
- The response consistently contains 27 standard food categories without pagination.
- Data comes from RIVM NEVO-online and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nevo-online-rivm-nl/list-food-groups.json`](../../../catalog/models/nevo-online-rivm-nl/list-food-groups.json) · Store page: https://www.sandbase.ai/model/nevo-online-rivm-nl/list-food-groups
