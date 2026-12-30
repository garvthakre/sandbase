# ForeverDB Dungeon API: pricing, parameters and code examples

`foreverdb/dungeon` · data API · ForeverDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/foreverdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=foreverdb%2Fdungeon#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer what drops in a WoW Forever dungeon or raid, how its bosses work, or where it is.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=foreverdb%2Fdungeon#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=foreverdb%2Fdungeon#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "foreverdb/dungeon", "id": 3065}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('foreverdb/dungeon', {'id': 3065})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("foreverdb/dungeon", {
  "id": 3065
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
	result, err := c.Run(ctx, "foreverdb/dungeon", sandbase.Params{
		"id": 3065,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/foreverdb/dungeon` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | ForeverDB instance id (the number in /dungeon/{id}-{slug}), from `dungeons`.  |

## Details

Returns comprehensive reference details for a single World of Warcraft: Forever dungeon or raid, including player limits, entrance coordinates, boss strategies, drop rates, trash loot, and associated quests. It requires a numerical instance identifier (`id`). Specific item details from loot tables can be retrieved by chaining into related item endpoints.

### Use cases

- Displaying encounter guides and boss abilities for a specific dungeon.
- Checking item drop rates and loot tables for instance bosses and trash mobs.
- Providing navigational instructions and entrance coordinates to players heading to an instance.
- Listing all quests that can be completed within a selected raid or dungeon.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/foreverdb/dungeon" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 3065}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | Yes | ForeverDB instance id (the number in /dungeon/{id}-{slug}), from `dungeons`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announced_for_forever": true,
  "bosses": [
    {
      "abilities": [
        {
          "description": "Anvilmar causes the target's skin to become like stone, reducing attack speed and casting speed by 20% but also making them immune to Poison and Bleed effect...",
          "name": "Anvilmar's Curse",
          "source": "likely, by name only"
        }
      ],
      "loot": [
        {
          "drop_chance_pct": 37,
          "item_id": 271097,
          "name": "Spiritwraith Drape",
          "source": "seen in WoW Forever: dropped in 11 of 30 kills",
          "url": "https://foreverdb.net/item/271097"
        }
      ],
      "name": "Faldrim Anvilmar",
      "order": 1,
      "tips": []
    }
  ],
  "data_build": "1.60.1.71619",
  "data_date": "2026-12-28",
  "dungeon_loot": [
    {
      "drop_chance_pct": null,
      "item_id": 6336,
      "name": "Infantry Tunic",
      "source": "seen in WoW Forever",
      "url": "https://foreverdb.net/item/6336"
    }
  ],
  "facts": "Dungeon, new in WoW Forever. Levels 13–20 (Forever client: group finder). Levels 13–18 (Blizzard, Kaivax). 5 players (Forever client).",
  "getting_there": [
    "Entrance: Ironforge (77.1, 51.3) (Forever client, our match: the only instance-portal model on the route)"
  ],
  "id": 3065,
  "kind": "Dungeon",
  "max_level": 20,
  "min_level": 13,
  "name": "The Hall of Thanes",
  "new_in_forever": true,
  "not_known_yet": [
    "No boss models yet: the client doesn't say which creature each boss is."
  ],
  "observed_at_ms": 1798477299691,
  "players": 5,
  "quests": [
    {
      "level": 15,
      "name": "An Ancient Grudge",
      "notes": [],
      "objective": "Put the spirit of Faldrim Anvilmar to rest and then return to the Ghostly Attendant in the Hall of Thanes.",
      "quest_id": 96395,
      "side": null,
      "start": "NPC 265002. (seen in WoW Forever)",
      "url": "https://foreverdb.net/quest/96395-an-ancient-grudge"
    }
  ],
  "route": "Go into Ironforge and head for the throne room. Just before you reach it, a passage on the left leads down into the old halls under the city. Take the stairs...",
  "summary": "The Hall of Thanes is a new level 13–20 dungeon in Ironforge in World of Warcraft: Forever, with 4 bosses.",
  "url": "https://foreverdb.net/dungeon/3065-the-hall-of-thanes",
  "worth_it_for": [
    {
      "item_id": 270227,
      "name": "Ephemeral Choker",
      "note": "top pick for Arcane Mage and 9 more specs at level 20",
      "url": "https://foreverdb.net/item/270227"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the dungeon or raid. |
| `name` | Name of the dungeon or raid instance. |
| `min_level` | Minimum recommended character level required to enter or queue for the instance. |
| `players` | Maximum group size or player count intended for the instance. |
| `bosses[].name` | Name of the specific boss encounter within the instance. |
| `bosses[].loot[].drop_chance_pct` | Calculated drop rate percentage for the boss item, or null if unrecorded. |
| `bosses[].loot[].item_id` | Unique numeric identifier for the dropped item. |
| `getting_there[]` | Step-by-step navigation instructions and map coordinates for reaching the instance portal. |
| `quests[].quest_id` | Unique numeric identifier for a quest associated with the instance. |
| `worth_it_for[].item_id` | Numeric item identifier for notable or high-priority equipment found in the instance. |

### Notes

- Retrieve valid instance identifiers from [foreverdb/dungeons](dungeons.md); submitting an unrecognized ID returns a `not_found` error.
- Item identifiers found in `bosses[].loot` and `worth_it_for` can be chained into [foreverdb/item](item.md) for detailed equipment statistics.
- Some boss abilities, loot percentages, or field values may be empty or set to `null` if encounter data has not yet been observed in the client build.
- Data comes from ForeverDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/foreverdb/dungeon.json`](../../../catalog/models/foreverdb/dungeon.json) · Store page: https://www.sandbase.ai/model/foreverdb/dungeon
