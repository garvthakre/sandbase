# Polymarket Sports Market Types API: pricing, parameters and code examples

`polymarket/sports-market-types` · data API · Polymarket · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/polymarket.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=polymarket%2Fsports-market-types#inspect)

**Price:** $0.00044 per call (free daily quota) · **Modes:** sync

Get valid sports market types from Polymarket. Returns the official Polymarket API response unchanged.

## Pricing

- **$0.00044 per call** (USD)
- Free quota: 100 calls/day per organization (shared across free-quota APIs).

[Check eligibility and remaining calls](https://sandbaseai.github.io/cli/api-quota/?model=polymarket%2Fsports-market-types) · [查询适用条件和剩余额度](https://sandbaseai.github.io/cli/zh/api-quota/?model=polymarket%2Fsports-market-types)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=polymarket%2Fsports-market-types#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=polymarket%2Fsports-market-types#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "polymarket/sports-market-types"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('polymarket/sports-market-types', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("polymarket/sports-market-types", {});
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
	result, err := c.Run(ctx, "polymarket/sports-market-types", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/polymarket/sports-market-types` with the body above minus `model`.

## Details

Returns the list of valid sports market type strings on Polymarket. The call needs no input.

### Use cases

- Build a filter menu of sports market types for a Polymarket sports dashboard.
- Check that a market type string is valid before you use it in another query.
- Track which sports market types Polymarket adds or removes by saving the list on a schedule.
- Keep a reference table of market type names for a sports analytics pipeline.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/polymarket/sports-market-types" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "$schema": "https://gamma-api.polymarket.com/schemas/SportsMarketTypesResponse.json",
  "marketTypes": [
    "any_player_rampage"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `marketTypes` | List of valid sports market type names. Each item is a snake_case string such as `any_player_rampage`, `any_player_ultra_kill` or `anytime_touchdowns`. |
| `marketTypes[]` | One sports market type identifier. Use the exact string when you match or compare types. |

### Notes

- The request body is an empty JSON object `{}`. There are no parameters and no pagination.
- Call [Polymarket Get sports metadata information](sports.md) for metadata about the sports themselves.
- Call [Polymarket List markets](markets.md) to list markets on Polymarket.

### Pricing

$0.00044 per successful call. Failed calls are not charged. It is included in the daily free quota of each organization.

---
Machine-readable: [`catalog/models/polymarket/sports-market-types.json`](../../../catalog/models/polymarket/sports-market-types.json) · Store page: https://www.sandbase.ai/model/polymarket/sports-market-types
