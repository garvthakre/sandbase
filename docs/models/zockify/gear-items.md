# Zockify Gear Items API: pricing, parameters and code examples

`zockify/gear-items` · data API · Zockify · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zockify.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zockify%2Fgear-items#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer which items are best for a WoW Forever character's slot at its level (for example `level 20 warrior head`), or list upgrade options.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zockify%2Fgear-items#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zockify%2Fgear-items#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zockify/gear-items", "class": "druid", "slot": "head"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zockify/gear-items', {'class': 'druid', 'slot': 'head'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zockify/gear-items", {
  "class": "druid",
  "slot": "head"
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
	result, err := c.Run(ctx, "zockify/gear-items", sandbase.Params{
		"class": "druid",
		"slot": "head",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zockify/gear-items` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slot` | string | yes | Equipment slot. `finger` and `trinket` cover both slots of that kind.  |
| `class` | string | yes | WoW Forever class.  |
| `level` | number |  | Character level, 1-60. Default 30, the beta level cap.  |
| `limit` | number |  | Items to return, best first. Default 10.  |
| `preset` | string |  | Stat weight preset id from `stat_weights` (for example `war-fury`, `war-prot`). Default: the class's first preset.  |

## Details

This API returns a ranked list of equippable items for a specified World of Warcraft Forever class, equipment slot, and character level. Items are evaluated against class armor proficiencies and level limits, then sorted by a stat weight scoring preset. Requests require a class name and equipment slot, with optional parameters for character level, item limits, and custom preset IDs.

### Use cases

- Find the best-in-slot gear options for a character at a specific level and slot.
- Compare item scores and stat distributions across viable upgrade candidates.
- Retrieve recommended gear tailored to specific class roles by applying custom stat weight presets.
- Populate gear planning and character optimization tools with accurate client data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zockify/gear-items" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"class": "druid", "slot": "head"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `class` | string | Yes | WoW Forever class. |
| `level` | number | No | Character level, 1-60. Default 30, the beta level cap. |
| `limit` | number | No | Items to return, best first. Default 10. |
| `preset` | string | No | Stat weight preset id from `stat_weights` (for example `war-fury`, `war-prot`). Default: the class's first preset. |
| `slot` | string | Yes | Equipment slot. `finger` and `trinket` cover both slots of that kind. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "candidates": 76,
  "class": "druid",
  "data_build": "1.60.1.71619",
  "data_generated": "2026-12-25T09:20:08Z",
  "items": [
    {
      "armor": 40,
      "block": null,
      "damage": null,
      "dps": null,
      "equip": "Head",
      "id": 2721,
      "item_level": 32,
      "name": "Holy Shroud",
      "quality": "Rare",
      "required_level": 27,
      "score": 36.6,
      "set_id": null,
      "speed_s": null,
      "stats": [
        {
          "stat": "Spirit",
          "value": 6
        }
      ],
      "type": "Cloth"
    }
  ],
  "level": 30,
  "observed_at_ms": 1798474544607,
  "preset": {
    "class": "druid",
    "hit": {
      "cap_pct": 17,
      "dual_wield_cap_pct": null,
      "from_talents_pct": 0,
      "note": "Healing does not require hit."
    },
    "id": "dru-resto",
    "name": "Restoration Druid",
    "weights": [
      {
        "stat": "Mana Regeneration per 5 sec",
        "weight": 2.5
      }
    ]
  },
  "slot": "head",
  "url": "https://www.zockify.com/forever/gear/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `candidates` | Total number of items matching the class, slot, and level criteria before applying the limit. |
| `items[].id` | Unique item identifier. |
| `items[].name` | Display name of the equipment item. |
| `items[].item_level` | Internal item level (iLvl) value. |
| `items[].required_level` | Minimum character level required to equip the item. |
| `items[].score` | Calculated item rating based on the applied stat weight preset. |
| `items[].stats[].stat` | Name of the attribute, resistance, or combat stat provided by the item. |
| `items[].stats[].value` | Numerical magnitude of the item stat. |
| `preset.id` | Identifier of the stat weight preset applied to score and rank the items. |
| `preset.weights[].weight` | Numerical multiplier assigned to a specific stat when calculating item scores. |

### Notes

- Valid preset identifiers can be retrieved from [zockify/stat-weights](stat-weights.md); passing an unrecognized preset identifier returns a `not_found` status.
- The `level` parameter accepts values from 1 to 60 and defaults to 30; `limit` defaults to 10.
- The `finger` and `trinket` slot parameters query all items eligible for either ring or trinket slot.
- Data comes from Zockify and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zockify/gear-items.json`](../../../catalog/models/zockify/gear-items.json) · Store page: https://www.sandbase.ai/model/zockify/gear-items
