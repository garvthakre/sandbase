# Cito UFC Bout Stats API: pricing, parameters and code examples

`cito/ufc-bout-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fufc-bout-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get each fighter's totals in one UFC bout, or in one round: strikes landed and attempted by target, takedowns, knockdowns, control time.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-bout-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-bout-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/ufc-bout-stats", "bout_id": "770c5302e32916ea"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/ufc-bout-stats', {'bout_id': '770c5302e32916ea'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/ufc-bout-stats", {
  "bout_id": "770c5302e32916ea"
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
	result, err := c.Run(ctx, "cito/ufc-bout-stats", sandbase.Params{
		"bout_id": "770c5302e32916ea",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/ufc-bout-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `round` | number |  | Keep one round, 1 to 5.  |
| `bout_id` | string | yes | Bout id, such as 770c5302e32916ea, from ufc/event-bouts or ufc/fighter-fights.  |

## Details

Fighter totals.

### When to use

Get each fighter's totals in one UFC bout, or in one round: strikes landed and attempted by target, takedowns, knockdowns, control time. 2 Firecrawl credits per call.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/ufc-bout-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bout_id": "770c5302e32916ea"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bout_id` | string | Yes | Bout id, such as 770c5302e32916ea, from ufc/event-bouts or ufc/fighter-fights. |
| `round` | number | No | Keep one round, 1 to 5. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "boutStats": [],
  "roundStats": []
}
```

### Notes

- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/ufc-bout-stats.json`](../../../catalog/models/cito/ufc-bout-stats.json) · Store page: https://www.sandbase.ai/model/cito/ufc-bout-stats
