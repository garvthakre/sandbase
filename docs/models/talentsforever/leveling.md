# Talents Forever Leveling API: pricing, parameters and code examples

`talentsforever/leveling` · data API · Talents Forever · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/talents-forever.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=talentsforever%2Fleveling#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer which talents a leveling WoW Forever character should have at its level ("level 20 Arms warrior"): pass class, spec and level and read `points_at_level`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=talentsforever%2Fleveling#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=talentsforever%2Fleveling#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "talentsforever/leveling", "class": "druid"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('talentsforever/leveling', {'class': 'druid'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("talentsforever/leveling", {
  "class": "druid"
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
	result, err := c.Run(ctx, "talentsforever/leveling", sandbase.Params{
		"class": "druid",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/talentsforever/leveling` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `spec` | string |  | Spec slug of that class, to keep only builds or orders that lead in that tree: druid balance/feral/restoration, hunter beast-mastery/marksmanship/survival, mage arcane/fire/frost, paladin holy/protection/retribution,…  |
| `class` | string | yes | Class slug.  |
| `level` | number |  | Character level for `points_at_level`.  |

## Details

The order World of Warcraft: Forever players place talent points in while leveling one class, from the builds planned on Talents Forever: per tree, the leading order level by level from 10 (talent, rank and level range of each step) in ten-level brackets with how many builds agree, and with `level`, the talents that order holds at that level.

### When to use

Answer which talents a leveling WoW Forever character should have at its level ("level 20 Arms warrior"): pass class, spec and level and read `points_at_level`.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/talentsforever/leveling" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"class": "druid"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `class` | string | Yes | Class slug. |
| `level` | number | No | Character level for `points_at_level`. |
| `spec` | string | No | Spec slug of that class, to keep only builds or orders that lead in that tree: druid balance/feral/restoration, hunter beast-mastery/marksmanship/survival, mage arcane/fire/frost, paladin holy/protection/retribution, priest discipline/holy/shadow, rogue assassination/combat/subtlety, shaman elemental/enhancement/restoration, warlock affliction/demonology/destruction, warrior arms/fury/protection. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Counts from Talents Forever (https://talentsforever.com/), the site's own tally of builds planned on it. A count of what people plan, not a tier list.",
  "class": "Warrior",
  "counted_on": "7 Oct 2026",
  "observed_at_ms": 1760057000000,
  "orders": [
    {
      "brackets": [
        {
          "agreed": true,
          "from_level": 10,
          "holders": "1,722 of the 16,848 Arms builds that reach level 19 hold these points, 10.2%.",
          "note": "Across all 16,848 of those builds the talents taken most in these levels are Improved Rend (83%), Improved Tactical Mastery (65%), Deflection (49%) and Impro...",
          "steps": [
            {
              "from_level": 10,
              "max_rank": 3,
              "rank": 3,
              "talent": "Improved Rend",
              "talent_url": "https://talentsforever.com/warrior/talents/improved-rend",
              "to_level": 12,
              "tree": "Arms"
            }
          ],
          "to_level": 19
        }
      ],
      "calculator_url": "https://talentsforever.com/warrior/29/02305213022---CBEFHGKJ-6",
      "level_30_url": null,
      "orders_counted": 16848,
      "points_at_level": {
        "covered": true,
        "level": 20,
        "points_spent": 11,
        "talents": [
          {
            "max_rank": 3,
            "rank": 3,
            "talent": "Improved Rend",
            "tree": "Arms"
          }
        ]
      },
      "role": null,
      "runs_to_level": 29,
      "share_pct": 28.4,
      "summary": "The order runs to level 29: Improved Rend ×3, Deflection ×2, Improved Tactical Mastery ×5, Improved Overpower ×2, Deep Wounds ×3, Anger Management, Impale ×2...",
      "tree": "Arms"
    }
  ],
  "spec": "Arms",
  "spec_shares": [
    {
      "share_pct": 52.6,
      "tree": "Protection"
    }
  ],
  "url": "https://talentsforever.com/warrior/leveling"
}
```

### Notes

- Data comes from Talents Forever and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/talentsforever/leveling.json`](../../../catalog/models/talentsforever/leveling.json) · Store page: https://www.sandbase.ai/model/talentsforever/leveling
