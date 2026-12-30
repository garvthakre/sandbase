# Zockify Talents API: pricing, parameters and code examples

`zockify/talents` · data API · Zockify · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zockify.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zockify%2Ftalents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer what talents a WoW Forever class has, what a talent does at each rank, or plan a build (one point per level from 10, every 5 points in a tree open the next row).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zockify%2Ftalents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zockify%2Ftalents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zockify/talents", "class": "druid"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zockify/talents', {'class': 'druid'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zockify/talents", {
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
	result, err := c.Run(ctx, "zockify/talents", sandbase.Params{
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

Same call via the path form: `POST /v1/api/zockify/talents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `class` | string | yes | WoW Forever class.  |

## Details

The Zockify Talents API returns the full talent tree structure for a specified World of Warcraft: Forever class. It requires a single class identifier in the request body and provides talent positions, prerequisites, maximum ranks, and description text for each rank.

### Use cases

- Build an interactive talent calculator for WoW Forever character planning.
- Display tooltip descriptions for individual talent ranks and spell modifiers.
- Validate custom player talent builds against row-based unlock requirements and talent prerequisites.
- Compare reworked WoW Forever talent mechanics against standard Classic talent trees.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zockify/talents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"class": "druid"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `class` | string | Yes | WoW Forever class. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "class": "druid",
  "data_build": "1.60.1.71619",
  "data_generated": "2026-12-23T03:59:33Z",
  "observed_at_ms": 1798474544599,
  "trees": [
    {
      "id": 1,
      "name": "Balance",
      "talents": [
        {
          "column": 2,
          "id": 419,
          "max_rank": 5,
          "name": "Starlight Wrath",
          "ranks": [
            "Reduces the cast time of your Wrath and Starfire spells by 0.1 sec and the Mana cost of your Wrath spell by 10%."
          ],
          "requires": null,
          "row": 1
        }
      ]
    }
  ],
  "url": "https://www.zockify.com/forever/druid/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `class` | The lowercase name of the requested World of Warcraft class. |
| `data_build` | The client build version string of the game data. |
| `trees[].name` | The name of the class talent tree specialization, such as Balance or Feral Combat. |
| `trees[].talents[].id` | The unique integer identifier for the talent. |
| `trees[].talents[].name` | The display name of the talent. |
| `trees[].talents[].row` | The 1-indexed row position of the talent in the tree grid, where each new row requires 5 points spent in that tree. |
| `trees[].talents[].column` | The 1-indexed column position of the talent across the tree grid. |
| `trees[].talents[].max_rank` | The maximum number of talent points that can be allocated into this talent. |
| `trees[].talents[].ranks[]` | An array of text strings detailing the gameplay effect of the talent at each successive rank. |
| `trees[].talents[].requires` | The ID of the prerequisite talent that must be learned first, or null if there is no prerequisite. |

### Notes

- The class input parameter expects standard lowercase class strings, such as druid.
- Talent data is extracted directly from the game client build indicated by the data_build field.
- To pair talent specs with gear recommendations and stat values, refer to [zockify/class-guide](class-guide.md) and [zockify/stat-weights](stat-weights.md).
- Data comes from Zockify and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zockify/talents.json`](../../../catalog/models/zockify/talents.json) · Store page: https://www.sandbase.ai/model/zockify/talents
