# ForeverDB Sim API: pricing, parameters and code examples

`foreverdb/sim` · data API · ForeverDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/foreverdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=foreverdb%2Fsim#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer how much damage a WoW Forever DPS spec does, which stats are worth most for it, or what rotation and gear the sim assumes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=foreverdb%2Fsim#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=foreverdb%2Fsim#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "foreverdb/sim", "class": "druid", "spec": "balance"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('foreverdb/sim', {'class': 'druid', 'spec': 'balance'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("foreverdb/sim", {
  "class": "druid",
  "spec": "balance"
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
	result, err := c.Run(ctx, "foreverdb/sim", sandbase.Params{
		"class": "druid",
		"spec": "balance",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/foreverdb/sim` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `spec` | string | yes | Spec slug of that class: druid balance/feral/restoration, hunter beast-mastery/marksmanship/survival, mage arcane/fire/frost, paladin holy/protection/retribution, priest discipline/holy/shadow, rogue…  |
| `class` | string | yes | Class.  |

## Details

The ForeverDB Sim API provides DPS simulation results for World of Warcraft: Forever damage specializations across simulated boss fights. It takes a class and specialization slug as input parameters to deliver mean DPS metrics, ability breakdown shares, stat weights, and simulated gear lists. Healer and tank specializations are excluded from the simulator.

### Use cases

- Identify which secondary stats yield the highest DPS return relative to spell or attack power for a spec.
- Inspect the exact gear loadout and talent build assumed by the simulator during boss encounters.
- Analyze the percentage contribution of individual spells or abilities to overall damage output.
- Evaluate damage consistency by examining the statistical spread between the 50% and 90% confidence intervals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/foreverdb/sim" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"class": "druid", "spec": "balance"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `class` | string | Yes | Class. |
| `spec` | string | Yes | Spec slug of that class: druid balance/feral/restoration, hunter beast-mastery/marksmanship/survival, mage arcane/fire/frost, paladin holy/protection/retribution, priest discipline/holy/shadow, rogue assassination/combat/subtlety, shaman elemental/enhancement/restoration, warlock affliction/demonology/destruction, warrior arms/fury/protection. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "class": "druid",
  "data_build": "1.60.1.71619",
  "data_date": "2026-12-28",
  "levels": [
    {
      "damage_by_ability": [
        {
          "ability": "Wrath",
          "dps": 292.4,
          "share_pct": 42
        }
      ],
      "dps": 697,
      "dps_50pct_high": 714.7,
      "dps_50pct_low": 679.9,
      "dps_90pct_high": 734.8,
      "dps_90pct_low": 656.1,
      "dps_error": 1.57,
      "dps_max": 773.9,
      "dps_min": 613.1,
      "fight_seconds": 250,
      "fights": 1000,
      "gear": [
        {
          "item_id": 22267,
          "name": "Spellweaver's Turban",
          "slot": "Head",
          "url": "https://foreverdb.net/item/22267"
        }
      ],
      "left_out": "Omen of Clarity (the client has no proc rate for it); Faerie Fire (no damage); Moon and Stars' Starfire pushback protection (nobody hits you); Dreamstate (In...",
      "level": 60,
      "rotation": [
        "Moonfire kept up"
      ],
      "speculation": false,
      "stat_weights": [
        {
          "dps_per_point": 0.67,
          "error": 0.002,
          "stat": "spell power",
          "weight": 1
        }
      ],
      "stat_weights_basis": "spell power",
      "summary": "A level 60 Balance Druid with the recommended build, pre-raid gear and raid buffs does 697.0 DPS on a level 63 boss over a 250-second fight; 90% of fights la...",
      "talents": "the recommended build, Moonkin with Naturalist",
      "target_level": 63
    }
  ],
  "observed_at_ms": 1798474214592,
  "spec": "balance",
  "spec_name": "Balance Druid",
  "title": "Balance Druid DPS simulator",
  "url": "https://foreverdb.net/sim/druid/balance"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `spec_name` | The full display name of the character class and specialization. |
| `levels[].level` | The simulated character level for this dataset entry. |
| `levels[].dps` | The average damage per second achieved across the simulated boss fights. |
| `levels[].dps_90pct_high` | The 90th percentile upper threshold of simulated DPS. |
| `levels[].damage_by_ability[].ability` | The name of the simulated ability or spell. |
| `levels[].damage_by_ability[].share_pct` | The percentage of total damage produced by this ability. |
| `levels[].stat_weights[].stat` | The character attribute evaluated, such as hit rating or spell power. |
| `levels[].stat_weights[].weight` | The relative value of one point of the stat compared against the baseline stat. |
| `levels[].gear[].item_id` | The numeric unique identifier for an equipped item. |
| `levels[].rotation[]` | An ordered rule or behavior executed by the simulation script during combat. |

### Notes

- Requests require both valid `class` and `spec` strings; queries for healing or tanking specializations will return a `not_found` result.
- The `speculation` boolean flag indicates whether the simulation data reflects speculative level-cap settings rather than active beta caps.
- Simulated item IDs in `levels[].gear[].item_id` can be looked up individually via [foreverdb/item](item.md) for detailed equipment statistics.
- Data comes from ForeverDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/foreverdb/sim.json`](../../../catalog/models/foreverdb/sim.json) · Store page: https://www.sandbase.ai/model/foreverdb/sim
