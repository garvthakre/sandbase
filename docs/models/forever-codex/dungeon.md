# Forever Codex Dungeon API: pricing, parameters and code examples

`forever-codex/dungeon` · data API · Forever Codex · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/forever-codex.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=forever-codex%2Fdungeon#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read one instance found through `dungeons` (pass its `slug`, like `deadmines` or `the-hall-of-thanes`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=forever-codex%2Fdungeon#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=forever-codex%2Fdungeon#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "forever-codex/dungeon", "slug": "deadmines"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('forever-codex/dungeon', {'slug': 'deadmines'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("forever-codex/dungeon", {
  "slug": "deadmines"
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
	result, err := c.Run(ctx, "forever-codex/dungeon", sandbase.Params{
		"slug": "deadmines",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/forever-codex/dungeon` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Instance slug from `dungeons`. Pattern: ^[a-z0-9-]+$.  |

## Details

One World of Warcraft: Forever dungeon or raid by slug: name (English and Spanish), type, level range, group size, bosses in order, required level, entrance, what changed in Forever, loot per boss with drop chances and the classes each item suits (Classic data, labelled as such), and the instance's quests with givers and item rewards.

### When to use

Read one instance found through `dungeons` (pass its `slug`, like `deadmines` or `the-hall-of-thanes`). An unknown slug is `not_found`.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/forever-codex/dungeon" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "deadmines"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Instance slug from `dungeons`. Pattern: ^[a-z0-9-]+$. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "boss_count": 8,
  "bosses": [
    {
      "final": false,
      "name": "Rhahk'Zor",
      "note": null,
      "order": 1
    }
  ],
  "changes": [
    "Forever caps this dungeon at 5 players; Classic Era lets groups of up to 10 in (beta files)."
  ],
  "data_build": "1.60.1.70245",
  "entrance": "Westfall",
  "facts": [
    {
      "label": "Group size",
      "value": "5 was 10"
    }
  ],
  "level_note": "Range from the Group Finder in the game client.",
  "loot": [
    {
      "boss": true,
      "items": [
        {
          "chance_pct": 95,
          "classes": [
            "paladin"
          ],
          "dropped_by": null,
          "item_id": 5187,
          "name": "Rhahk'Zor's Hammer",
          "quality": "Rare",
          "tags": [
            "Changed in Forever"
          ],
          "type": "Mace · Two-Hand"
        }
      ],
      "note": null,
      "source": "Rhahk'Zor"
    }
  ],
  "loot_notes": [
    "Forever’s game files have no loot tables yet, so this is what each boss drops in Classic, with the chance per kill. Forever may differ."
  ],
  "max_level": 26,
  "min_level": 17,
  "name": "Deadmines",
  "name_es": "Minas de la Muerte",
  "new_in_forever": false,
  "observed_at_ms": 1791590000000,
  "players": 5,
  "players_classic_era": 10,
  "quests": [
    {
      "classic_data": true,
      "faction_only": "Alliance only",
      "giver": "Scout Riell",
      "giver_zone": "Westfall",
      "level": 17,
      "name": "Red Silk Bandanas",
      "new_in_forever": false,
      "quest_id": 214,
      "reward_choice": "Choose one:",
      "rewards": [
        {
          "item_id": 2074,
          "name": "Solid Shortblade"
        }
      ],
      "url": "https://forever-codex.com/quests/view/?id=214"
    }
  ],
  "required_level": 10,
  "slug": "deadmines",
  "status": "Classic, new rules",
  "type": "Dungeon",
  "url": "https://forever-codex.com/dungeons/deadmines/"
}
```

### Notes

- Data comes from Forever Codex and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/forever-codex/dungeon.json`](../../../catalog/models/forever-codex/dungeon.json) · Store page: https://www.sandbase.ai/model/forever-codex/dungeon
