# OP.GG List Champion Tiers API: pricing, parameters and code examples

`op-gg/list-champion-tiers` · data API · OP.GG · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/op-gg.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=op-gg%2Flist-champion-tiers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Meta questions: what is strong in a lane right now.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Flist-champion-tiers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Flist-champion-tiers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "op-gg/list-champion-tiers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('op-gg/list-champion-tiers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("op-gg/list-champion-tiers", {});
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
	result, err := c.Run(ctx, "op-gg/list-champion-tiers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/op-gg/list-champion-tiers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `position` | string |  | Position.  |

## Details

This endpoint returns current patch tier lists and performance statistics for League of Legends champions segmented by role. It accepts an optional position parameter to return rankings for a specific lane or across all lanes simultaneously. Results include overall rank, tier ratings, pick, ban, and win rates, and recent ranking trajectory.

### Use cases

- Identify the strongest champions currently dominating a specific lane meta.
- Track rank movements and meta shifts between the current and previous game patches.
- Filter high-priority ban and pick targets based on aggregated community win and ban percentages.
- Power dynamic tier list displays and drafting recommendation tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/op-gg/list-champion-tiers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `position` | string | No | Position. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798476011132,
  "position": "all",
  "positions": [
    {
      "champions": [
        {
          "ban_rate": 0.18,
          "is_rip": false,
          "kda": 2.44,
          "name": "Malphite",
          "pick_rate": 0.07,
          "play": 227580,
          "rank": 1,
          "rank_prev": 1,
          "rank_prev_patch": 1,
          "role_rate": 0.8,
          "tier": 1,
          "win": 116820,
          "win_rate": 0.51
        }
      ],
      "count": 63,
      "position": "top"
    }
  ],
  "source": {
    "server": "https://mcp-api.op.gg/mcp",
    "tool": "lol_list_lane_meta_champions"
  },
  "url": "https://op.gg/lol/champions"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the ranking data was recorded. |
| `position` | The position filter requested in the query, such as 'all' or a specific lane. |
| `positions[].position` | The lane or role name corresponding to the nested champion list, such as 'top', 'jungle', or 'mid'. |
| `positions[].count` | The total number of ranked champions evaluated for that specific position. |
| `positions[].champions[].name` | The display name of the champion. |
| `positions[].champions[].tier` | The meta tier rating assigned to the champion, where lower values represent stronger meta standing. |
| `positions[].champions[].rank` | The champion's current numerical rank within the specified position. |
| `positions[].champions[].rank_prev_patch` | The champion's rank in this position during the preceding patch. |
| `positions[].champions[].win_rate` | The proportion of matches won with this champion in the position, expressed as a decimal between 0 and 1. |
| `positions[].champions[].role_rate` | The proportion of games this champion is picked into this specific role relative to all their games, expressed as a decimal. |

### Notes

- Supply `all` or specific role identifiers (such as `top`, `jungle`, or `mid`) to the `position` parameter.
- Rate values including `win_rate`, `pick_rate`, `ban_rate`, and `role_rate` are reported as decimal fractions rather than percentages.
- For deep-dive item builds, runes, and matchups for a single champion, use [op-gg/get-champion-analysis](get-champion-analysis.md).
- Data comes from OP.GG and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/op-gg/list-champion-tiers.json`](../../../catalog/models/op-gg/list-champion-tiers.json) · Store page: https://www.sandbase.ai/model/op-gg/list-champion-tiers
