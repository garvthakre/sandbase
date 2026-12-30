# ForeverDB BIS API: pricing, parameters and code examples

`foreverdb/bis` · data API · ForeverDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/foreverdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=foreverdb%2Fbis#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer what gear a WoW Forever character should wear or aim for at its level: pass class, spec, level and mode.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=foreverdb%2Fbis#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=foreverdb%2Fbis#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "foreverdb/bis", "class": "druid", "spec": "balance"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('foreverdb/bis', {'class': 'druid', 'spec': 'balance'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("foreverdb/bis", {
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
	result, err := c.Run(ctx, "foreverdb/bis", sandbase.Params{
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

Same call via the path form: `POST /v1/api/foreverdb/bis` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `mode` | string |  | pve (default, raid stat weights), pvp, or leveling (ForeverDB's leveling weights: more Stamina and armor).  |
| `spec` | string | yes | Spec slug of that class: druid balance/feral/restoration, hunter beast-mastery/marksmanship/survival, mage arcane/fire/frost, paladin holy/protection/retribution, priest discipline/holy/shadow, rogue…  |
| `class` | string | yes | Class.  |
| `level` | number |  | Character level, 1-60. Default: the beta level cap (30). Items above the cap are labelled Speculation by the site.  |

## Details

Returns best-in-slot gear recommendations across every equipment slot for a specific World of Warcraft: Forever class, specialization, character level, and game mode. Each slot includes the top item, calculated score, stat breakdown, source, recommended enchantments, and runner-up alternatives. Requests require at least a class and specialization slug, with optional parameters for level and mode.

### Use cases

- Display optimal end-game or leveling gear sets for a selected class and spec in character planning tools.
- Recommend immediate gear upgrades by comparing a player's equipped items against top alternatives and their percentage gaps.
- Identify recommended item enhancements, such as enchants and armor kits, for each gear slot.
- Retrieve the active stat weighting values used to rank gear choices for PvE, PvP, or leveling contexts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/foreverdb/bis" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"class": "druid", "spec": "balance"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `class` | string | Yes | Class. |
| `level` | number | No | Character level, 1-60. Default: the beta level cap (30). Items above the cap are labelled Speculation by the site. |
| `mode` | string | No | pve (default, raid stat weights), pvp, or leveling (ForeverDB's leveling weights: more Stamina and armor). |
| `spec` | string | Yes | Spec slug of that class: druid balance/feral/restoration, hunter beast-mastery/marksmanship/survival, mage arcane/fire/frost, paladin holy/protection/retribution, priest discipline/holy/shadow, rogue assassination/combat/subtlety, shaman elemental/enhancement/restoration, warlock affliction/demonology/destruction, warrior arms/fury/protection. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "class": "druid",
  "data_build": "1.60.1.71619",
  "data_date": "2026-12-28",
  "level": 60,
  "mode": "PvE",
  "notes": [
    "A one-hander and an off-hand beat the best two-hander here."
  ],
  "observed_at_ms": 1798474212220,
  "slots": [
    {
      "acquisition": "Where it comes from isn't known yet: the Companion and Helper addons record it when players get one. Not known: where it comes from isn't known yet.",
      "alternatives": [
        {
          "behind_best_pct": 11,
          "item_id": 278280,
          "name": "Tempestwing Circlet",
          "url": "https://foreverdb.net/item/278280"
        }
      ],
      "effort": "Not known",
      "enhancement": "Enchant or enhancement: Arcanum of Rapidity (Haste +1%, +9), Quest reward: Quest 7483, level 60 (Seen in Forever) (Forever client).",
      "faction_alternative": null,
      "item": {
        "id": 278457,
        "name": "Starsong Circlet",
        "url": "https://foreverdb.net/item/278457"
      },
      "note": null,
      "score": 57.9,
      "slot": "Head",
      "stats": [
        "+29 spell power"
      ]
    }
  ],
  "spec": "balance",
  "stat_weights": [
    {
      "stat": "hit",
      "weight": 1.2
    }
  ],
  "title": "Best in slot gear for Balance Druid at level 60 (PvE)",
  "url": "https://foreverdb.net/bis/druid/balance"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `slots[].slot` | The equipment slot name, such as Head, Neck, or Shoulder. |
| `slots[].item.id` | The unique numerical identifier of the best-in-slot item. |
| `slots[].score` | The calculated performance score for the recommended item based on active stat weights. |
| `slots[].stats[]` | A specific stat value provided by the item that contributed to its ranking, formatted as a string. |
| `slots[].acquisition` | Text describing where the item drops or how it is obtained in-game. |
| `slots[].enhancement` | The recommended enchantment, armor kit, or arcanum for the slot, including recipe and source details. |
| `slots[].alternatives[].behind_best_pct` | The percentage gap representing how far this alternative item scores behind the top choice. |
| `stat_weights[].weight` | The numerical multiplier assigned to a specific character stat for calculating item scores. |
| `notes[]` | General commentary or equipment rules relevant to the class and spec build, such as dual-wielding versus two-handers. |

### Notes

- Valid `mode` parameter values are `pve` (default), `pvp`, and `leveling`.
- Character `level` accepts an integer between 1 and 60; if omitted, it defaults to the beta level cap of 30.
- Item IDs returned in `slots[].item.id` and `slots[].alternatives[].item_id` can be passed to [foreverdb/item](item.md) to fetch full drop tables and item statistics.
- Data comes from ForeverDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/foreverdb/bis.json`](../../../catalog/models/foreverdb/bis.json) · Store page: https://www.sandbase.ai/model/foreverdb/bis
