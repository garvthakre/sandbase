# ForeverDB Dungeons API: pricing, parameters and code examples

`foreverdb/dungeons` · data API · ForeverDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/foreverdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=foreverdb%2Fdungeons#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer which dungeons or raids a WoW Forever character should run at its level, or what instances exist.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=foreverdb%2Fdungeons#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=foreverdb%2Fdungeons#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "foreverdb/dungeons"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('foreverdb/dungeons', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("foreverdb/dungeons", {});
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
	result, err := c.Run(ctx, "foreverdb/dungeons", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/foreverdb/dungeons` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | Kind.  |
| `level` | number |  | Keep only instances whose level range includes this level.  |

## Details

This API lists dungeons and raids available in World of Warcraft: Forever along with zone locations, required group sizes, boss rosters, and notable item drops. It accepts optional filters for instance type and character level to restrict the returned instances to those matching specific leveling brackets. An empty request returns all tracked dungeons and raids.

### Use cases

- Identify accessible dungeons and raids for a character at a specific level.
- Check which notable equipment upgrades drop from an instance before running it.
- Filter for newly introduced content specific to the Forever version of the game.
- Retrieve instance IDs to fetch detailed boss and quest data via [foreverdb/dungeon](dungeon.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/foreverdb/dungeons" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | Kind. |
| `level` | number | No | Keep only instances whose level range includes this level. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data_build": "1.60.1.71619",
  "data_date": "2026-12-28",
  "instances": [
    {
      "announced_for_forever": true,
      "boss_count": 4,
      "bosses": [
        "Faldrim Anvilmar"
      ],
      "category": "New in Forever",
      "id": 3065,
      "kind": "dungeon",
      "max_level": 20,
      "min_level": 13,
      "name": "The Hall of Thanes",
      "new_in_forever": true,
      "players": 5,
      "quest_count": 4,
      "url": "https://foreverdb.net/dungeon/3065-the-hall-of-thanes",
      "worth_it_for": [
        "Ephemeral Choker (top pick for Arcane Mage and 9 more specs at level 20)"
      ],
      "zone": "Ironforge"
    }
  ],
  "kind": null,
  "level": null,
  "observed_at_ms": 1798474211578,
  "title": "Dungeons & raids",
  "url": "https://foreverdb.net/dungeons"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `instances[].id` | Unique integer identifier for the instance. |
| `instances[].name` | Name of the dungeon or raid. |
| `instances[].kind` | Type classification of the instance, such as 'dungeon'. |
| `instances[].min_level` | Minimum recommended character level required to enter the instance. |
| `instances[].max_level` | Maximum recommended character level for the instance bracket. |
| `instances[].players` | Intended group player count, such as 5 for a standard dungeon. |
| `instances[].bosses[]` | Array of strings containing the names of bosses located inside the instance. |
| `instances[].worth_it_for[]` | Array of strings describing prominent gear drops and the classes or specs that target them. |
| `instances[].new_in_forever` | Boolean indicating whether the dungeon is content introduced specifically for Forever. |
| `observed_at_ms` | Unix timestamp in milliseconds when the snapshot data was generated. |

### Notes

- Both request parameters (`kind` and `level`) are optional; omitting them sets their respective keys to `null` in the response and returns all instances.
- Filtering by `level` matches instances where the number falls inclusively between `min_level` and `max_level`.
- You can pass the returned `instances[].id` values to [foreverdb/dungeon](dungeon.md) to look up full loot tables, complete boss breakdowns, and available quests.
- Data comes from ForeverDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/foreverdb/dungeons.json`](../../../catalog/models/foreverdb/dungeons.json) · Store page: https://www.sandbase.ai/model/foreverdb/dungeons
