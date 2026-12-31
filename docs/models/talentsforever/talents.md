# Talents Forever Tree Details API: pricing, parameters and code examples

`talentsforever/talents` · data API · Talents Forever · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/talents-forever.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=talentsforever%2Ftalents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer what a WoW Forever talent does, what a class's trees hold, or exactly which talents a shared build link takes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=talentsforever%2Ftalents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=talentsforever%2Ftalents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "talentsforever/talents", "class": "druid"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('talentsforever/talents', {'class': 'druid'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("talentsforever/talents", {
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
	result, err := c.Run(ctx, "talentsforever/talents", sandbase.Params{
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

Same call via the path form: `POST /v1/api/talentsforever/talents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `build` | string |  | Optional Talents Forever calculator link or path (`https://talentsforever.com/warrior/60/30305213132515201-050501--10`) of the same class, in the link generation the site writes today (its last segment, `-12` on…  |
| `class` | string | yes | Class slug.  |

## Details

This API returns the complete talent trees for a given World of Warcraft: Forever class, detailing grid locations, rank descriptions, prerequisites, and differences compared to WoW Classic. It requires a class slug and optionally accepts a Talents Forever calculator URL to decode point allocations. The returned data is licensed under CC BY 4.0 and requires attribution.

### Use cases

- Display interactive talent trees with grid coordinates and rank tooltips for a specific class.
- Decode a shared calculator URL to inspect the points allocated to each talent and tree.
- Audit how talents were modified or removed compared to their original WoW Classic counterparts.
- Verify talent prerequisites and maximum ranks when validating character loadouts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/talentsforever/talents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"class": "druid"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `build` | string | No | Optional Talents Forever calculator link or path (`https://talentsforever.com/warrior/60/30305213132515201-050501--10`) of the same class, in the link generation the site writes today (its last segment, `-12` on 2026-12-16; the site bumps it with every patch that moves a talent). A link of an older generation is `invalid_input` (`older_code`): open it on talentsforever.com and copy it again. |
| `class` | string | Yes | Class slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Talent data from Talents Forever (https://talentsforever.com/), licensed CC BY 4.0. Game names and tooltip text belong to Blizzard Entertainment.",
  "build": null,
  "class": "Druid",
  "data_build": "1.60.1.70755",
  "generated": "2026-12-25",
  "license": "CC BY 4.0",
  "license_url": "https://creativecommons.org/licenses/by/4.0/",
  "observed_at_ms": 1798475703018,
  "trees": [
    {
      "name": "Balance",
      "points": null,
      "removed_from_classic": [
        {
          "max_rank": 1,
          "name": "Nature's Grasp",
          "text": "While active, any time an enemy strikes the caster they have a 35% chance to become afflicted by Entangling Roots (Rank 1). Only useable outdoors. 1 charge. ..."
        }
      ],
      "talents": [
        {
          "classic_status": "changed",
          "classic_text": "Reduces the cast time of your Wrath spell by 0.1 sec.",
          "col": 2,
          "cost": null,
          "max_rank": 5,
          "name": "Starlight Wrath",
          "passive": true,
          "points": null,
          "ranks": [
            "Reduces the cast time of your Wrath and Starfire spells by 0.1 sec and the Mana cost of your Wrath spell by 10%."
          ],
          "requires": null,
          "row": 1
        }
      ]
    }
  ],
  "url": "https://talentsforever.com/export/druid.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution` | Attribution statement required when displaying data, referencing Talents Forever under CC BY 4.0. |
| `class` | Capitalized name of the requested class. |
| `data_build` | Game client version and build number associated with the talent data snapshot. |
| `trees[].name` | Name of the talent specialization tree. |
| `trees[].points` | Total points invested in the tree when a calculator build URL is provided, or null otherwise. |
| `trees[].removed_from_classic[].name` | Name of a talent that existed in original WoW Classic but was removed in WoW: Forever. |
| `trees[].talents[].classic_status` | Modification status relative to Classic, such as 'changed' or 'new'. |
| `trees[].talents[].ranks[]` | Array of tooltip description strings corresponding to each progressive rank of the talent. |
| `trees[].talents[].row` | One-based vertical row index of the talent in the tree grid. |
| `trees[].talents[].col` | One-based horizontal column index of the talent in the tree grid. |

### Notes

- The optional `build` parameter requires a calculator URL matching the current generation suffix; outdated link generations return an `invalid_input` error with code `older_code`.
- You can obtain valid calculator URLs to pass into `build` from the [talentsforever/builds](builds.md) or [talentsforever/leveling](leveling.md) endpoints.
- When `build` is omitted or set to null, the `points` field across trees and talents will return `null`.
- Data comes from Talents Forever and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/talentsforever/talents.json`](../../../catalog/models/talentsforever/talents.json) · Store page: https://www.sandbase.ai/model/talentsforever/talents
