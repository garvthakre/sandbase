# Taobao Product Monthly Sales API: pricing, parameters and code examples

`taobao/item-sales` · data API · Taobao · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taobao.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=taobao%2Fitem-sales#inspect)

**Price:** $0.028571 per call · **Modes:** sync

Get the 30-day sales count for a specific Taobao item using its product ID.

## Pricing

- **$0.028571 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=taobao%2Fitem-sales#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=taobao%2Fitem-sales#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "taobao/item-sales", "itemId": "1101318082293"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('taobao/item-sales', {'itemId': '1101318082293'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("taobao/item-sales", {
  "itemId": "1101318082293"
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
	result, err := c.Run(ctx, "taobao/item-sales", sandbase.Params{
		"itemId": "1101318082293",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/taobao/item-sales` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `itemId` | string | yes | Taobao product ID.  |

## Details

This API returns the rolling 30-day transaction volume for an individual Taobao listing. It requires a Taobao item ID as input. Use the returned metric to evaluate listing activity and compare product momentum.

### Use cases

- Track 30-day demand trends for competitor listings.
- Forecast inventory restocking needs based on recent order velocity.
- Identify high-performing products across target categories.
- Benchmark listing performance against market averages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/taobao/item-sales" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"itemId": "1101318082293"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `itemId` | string | Yes | Taobao product ID. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "biz30day": 6493
}
```

### Response fields

| Field | Meaning |
|---|---|
| `biz30day` | The total number of units or transactions completed for the item over the preceding 30 days. |

### Notes

- Input requires a valid numeric Taobao item ID string.
- Returns a rolling 30-day sales count rather than total historical volume.
- Products without recent transactions may report zero.

### Pricing

$0.028571 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/taobao/item-sales.json`](../../../catalog/models/taobao/item-sales.json) · Store page: https://www.sandbase.ai/model/taobao/item-sales
