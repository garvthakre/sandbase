# Cito MMA Fighter Fights API: pricing, parameters and code examples

`cito/mma-fighter-fights` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fmma-fighter-fights#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List every non-UFC bout one fighter fought, newest first, with opponent, promotion, result and method.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fmma-fighter-fights#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fmma-fighter-fights#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/mma-fighter-fights", "fighter": "fedor-emelianenko"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/mma-fighter-fights', {'fighter': 'fedor-emelianenko'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/mma-fighter-fights", {
  "fighter": "fedor-emelianenko"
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
	result, err := c.Run(ctx, "cito/mma-fighter-fights", sandbase.Params{
		"fighter": "fedor-emelianenko",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/mma-fighter-fights` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `limit` | number |  | Rows to return, 1 to 100.  |
| `fighter` | string | yes | Fighter slug, such as fedor-emelianenko, from mma/search.  |

## Details

One row per fight.

### When to use

List every non-UFC bout one fighter fought, newest first, with opponent, promotion, result and method. 2 Firecrawl credits per call.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/mma-fighter-fights" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"fighter": "fedor-emelianenko"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fighter` | string | Yes | Fighter slug, such as fedor-emelianenko, from mma/search. |
| `page` | number | No | Page number, from 1. |
| `limit` | number | No | Rows to return, 1 to 100. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "fights": [
    {
      "eventName": "<eventName>",
      "result": "<result>",
      "method": "<method>"
    }
  ]
}
```

### Notes

- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/mma-fighter-fights.json`](../../../catalog/models/cito/mma-fighter-fights.json) · Store page: https://www.sandbase.ai/model/cito/mma-fighter-fights
