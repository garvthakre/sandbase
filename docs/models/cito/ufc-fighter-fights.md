# Cito Ufc Fighter Fights API: pricing, parameters and code examples

`cito/ufc-fighter-fights` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fufc-fighter-fights#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List one UFC fighter's fights, newest first, with opponent, result, method and round.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-fighter-fights#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-fighter-fights#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/ufc-fighter-fights", "fighter": "islam-makhachev"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/ufc-fighter-fights', {'fighter': 'islam-makhachev'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/ufc-fighter-fights", {
  "fighter": "islam-makhachev"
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
	result, err := c.Run(ctx, "cito/ufc-fighter-fights", sandbase.Params{
		"fighter": "islam-makhachev",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/ufc-fighter-fights` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `limit` | number |  | Rows to return, 1 to 100.  |
| `fighter` | string | yes | Fighter slug, such as jon-jones or islam-makhachev, from ufc/search.  |

## Details

One row per fight.

### When to use

List one UFC fighter's fights, newest first, with opponent, result, method and round. 2 Firecrawl credits per call.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/ufc-fighter-fights" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"fighter": "islam-makhachev"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fighter` | string | Yes | Fighter slug, such as jon-jones or islam-makhachev, from ufc/search. |
| `page` | number | No | Page number, from 1. |
| `limit` | number | No | Rows to return, 1 to 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "fights": []
}
```

### Notes

- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/ufc-fighter-fights.json`](../../../catalog/models/cito/ufc-fighter-fights.json) · Store page: https://www.sandbase.ai/model/cito/ufc-fighter-fights
