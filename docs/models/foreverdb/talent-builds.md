# ForeverDB Talent Builds API: pricing, parameters and code examples

`foreverdb/talent-builds` · data API · ForeverDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/foreverdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=foreverdb%2Ftalent-builds#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer what talents a WoW Forever character should take: pass class, and spec and level when known.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=foreverdb%2Ftalent-builds#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=foreverdb%2Ftalent-builds#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "foreverdb/talent-builds", "class": "druid"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('foreverdb/talent-builds', {'class': 'druid'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("foreverdb/talent-builds", {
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
	result, err := c.Run(ctx, "foreverdb/talent-builds", sandbase.Params{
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

Same call via the path form: `POST /v1/api/foreverdb/talent-builds` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `spec` | string |  | Optional spec slug of that class; druid balance/feral/restoration, hunter beast-mastery/marksmanship/survival, mage arcane/fire/frost, paladin holy/protection/retribution, priest discipline/holy/shadow, rogue…  |
| `class` | string | yes | Class.  |
| `level` | number |  | Character level, 1-60: keeps the builds for the highest build level at or below it.  |

## Details

The ForeverDB Talent Builds API returns recommended World of Warcraft: Forever talent configurations for a specified class, including gameplay guides, leveling milestones, and talent point allocations with rationales. Requests require a class name and accept optional filters for character level and specialization. Results include build summaries, rotation tips, and links to relevant spell definitions.

### Use cases

- Displaying recommended leveling talent paths and point distribution orders for a specific class and level bracket.
- Fetching spec-specific dungeon or PvP talent builds along with tactical gameplay instructions.
- Looking up individual talent selections and associated spell IDs for in-game addon tooltips.
- Checking optimal skill trees prior to running simulation queries with [foreverdb/sim](sim.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/foreverdb/talent-builds" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"class": "druid"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `class` | string | Yes | Class. |
| `level` | number | No | Character level, 1-60: keeps the builds for the highest build level at or below it. |
| `spec` | string | No | Optional spec slug of that class; druid balance/feral/restoration, hunter beast-mastery/marksmanship/survival, mage arcane/fire/frost, paladin holy/protection/retribution, priest discipline/holy/shadow, rogue assassination/combat/subtlety, shaman elemental/enhancement/restoration, warlock affliction/demonology/destruction, warrior arms/fury/protection. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "builds": [
    {
      "checked_against_build": null,
      "how_to_play": "Take Improved Wrath at 10 to 14, Moonglow at 15 to 17, Nature's Majesty at 18 and 19 and Nature's Splendor at 20. Wrath is your main spell: from rank 3 at 14...",
      "level": 20,
      "name": "Fast Wrath caster",
      "spec": "balance",
      "spec_name": "Balance",
      "summary": "A mana-light caster for questing up to 20. Improved Wrath makes Wrath fast and cheap, Moonglow trims the cost of every damage spell, and Nature's Majesty and...",
      "talents": [
        {
          "max_points": 5,
          "name": "Starlight Wrath",
          "points": 5,
          "reason": "At 5/5 Wrath casts 0.5 sec faster and costs 50% less Mana (0.1 sec and 10% per rank). Wrath is the spell you cast most, so take it first, from 10 to 14.",
          "spell_id": 16814,
          "url": "https://foreverdb.net/spell/16814"
        }
      ]
    }
  ],
  "class": "druid",
  "data_build": "1.60.1.71619",
  "data_date": "2026-12-28",
  "level": null,
  "observed_at_ms": 1798474214413,
  "spec": null,
  "title": "Druid talent calculator and leveling order",
  "url": "https://foreverdb.net/class/Druid/builds"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `builds[]` | List of recommended talent configurations matching the query filters. |
| `builds[].name` | Descriptive title of the talent build indicating its playstyle or focus. |
| `builds[].level` | Character level milestone required to allocate the specified talent build. |
| `builds[].how_to_play` | Text guide explaining skill prioritization, leveling talent order, and spell usage. |
| `builds[].summary` | Brief overview outlining the build's primary strengths and target content type. |
| `builds[].talents[].name` | Name of the individual talent node in the class talent tree. |
| `builds[].talents[].points` | Number of points allocated into this talent for the given build. |
| `builds[].talents[].spell_id` | Numeric identifier corresponding to the spell or talent entry in the database. |
| `builds[].talents[].reason` | Explanation of why the talent is selected and how it benefits the build. |
| `data_build` | Game client version string representing the data patch. |

### Notes

- When filtering by `level`, the API returns builds for the highest available tier at or below that value; values under 20 return an empty `builds` array.
- The `spec` parameter requires lowercase slug values specific to the requested class (such as `balance`, `feral`, or `restoration` for druids).
- Combine recommended builds with gear lists from [foreverdb/bis](bis.md) to optimize character setups for end-game content.
- Data comes from ForeverDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/foreverdb/talent-builds.json`](../../../catalog/models/foreverdb/talent-builds.json) · Store page: https://www.sandbase.ai/model/foreverdb/talent-builds
