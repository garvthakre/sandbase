# Forever Codex Dungeons API: pricing, parameters and code examples

`forever-codex/dungeons` · data API · Forever Codex · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/forever-codex.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=forever-codex%2Fdungeons#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer which dungeons a WoW Forever character should run at its level and what they drop for its class.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=forever-codex%2Fdungeons#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=forever-codex%2Fdungeons#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "forever-codex/dungeons"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('forever-codex/dungeons', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("forever-codex/dungeons", {});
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
	result, err := c.Run(ctx, "forever-codex/dungeons", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/forever-codex/dungeons` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `class` | string |  | Keep only the drops the site's loot filter shows for this class.  |
| `level` | number |  | Keep only instances whose level range includes this level.  |

## Details

The World of Warcraft: Forever dungeon finder: every dungeon and raid on the road to 60 with level range, required level, group size (and the Classic Era size when Forever changed it), entrance zone, faction restriction, final boss, whether it is new in Forever or opens at launch, and its best blue and purple boss drops with the classes they suit. Filter by character level and class.

### When to use

Answer which dungeons a WoW Forever character should run at its level and what they drop for its class. Chain `slug` into `dungeon` for bosses, full loot and quests.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/forever-codex/dungeons" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `class` | string | No | Keep only the drops the site's loot filter shows for this class. |
| `level` | number | No | Keep only instances whose level range includes this level. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "class": "warrior",
  "count": 4,
  "data_build": "1.60.1.70245",
  "instances": [
    {
      "continent": "eastern-kingdoms",
      "drops": [],
      "faction_only": null,
      "final_boss": "Rath'mael",
      "loot_known": false,
      "max_level": 20,
      "min_level": 15,
      "name": "Ruins of Lordaeron",
      "name_es": "Ruinas de Lordaeron",
      "new_in_forever": true,
      "notes": [
        "New in Forever"
      ],
      "players": 5,
      "players_classic_era": null,
      "required_level": null,
      "revealed_at_launch": false,
      "slug": "ruins-of-lordaeron",
      "type": "dungeon",
      "url": "https://forever-codex.com/dungeons/ruins-of-lordaeron/",
      "zone": "Tirisfal Glades"
    }
  ],
  "level": 20,
  "observed_at_ms": 1791590000000,
  "url": "https://forever-codex.com/dungeons/"
}
```

### Notes

- Data comes from Forever Codex and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/forever-codex/dungeons.json`](../../../catalog/models/forever-codex/dungeons.json) · Store page: https://www.sandbase.ai/model/forever-codex/dungeons
