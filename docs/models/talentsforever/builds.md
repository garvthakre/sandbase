# Talents Forever Builds API: pricing, parameters and code examples

`talentsforever/builds` · data API · Talents Forever · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/talents-forever.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=talentsforever%2Fbuilds#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer which talent build a WoW Forever class or spec should take at 60 or at the level 30 cap.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=talentsforever%2Fbuilds#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=talentsforever%2Fbuilds#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "talentsforever/builds", "class": "druid"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('talentsforever/builds', {'class': 'druid'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("talentsforever/builds", {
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
	result, err := c.Run(ctx, "talentsforever/builds", sandbase.Params{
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

Same call via the path form: `POST /v1/api/talentsforever/builds` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `spec` | string |  | Spec slug of that class, to keep only builds or orders that lead in that tree: druid balance/feral/restoration, hunter beast-mastery/marksmanship/survival, mage arcane/fire/frost, paladin holy/protection/retribution,…  |
| `class` | string | yes | Class slug.  |

## Details

This API returns the most planned World of Warcraft: Forever talent builds for a class and optional specialization. It provides top level 60 build configurations, level 30 beta-cap builds, leveling build baselines, and class specialization share metrics. Queries require a class slug and accept an optional spec slug.

### Use cases

- Find the most common level 60 talent point distributions and key talents for a class.
- Look up recommended 21-point builds for characters locked at the level 30 cap.
- Evaluate player popularity across class talent trees via spec share percentages.
- Obtain calculator URLs to query specific talent rank allocations in companion endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/talentsforever/builds" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"class": "druid"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `class` | string | Yes | Class slug. |
| `spec` | string | No | Spec slug of that class, to keep only builds or orders that lead in that tree: druid balance/feral/restoration, hunter beast-mastery/marksmanship/survival, mage arcane/fire/frost, paladin holy/protection/retribution, priest discipline/holy/shadow, rogue assassination/combat/subtlety, shaman elemental/enhancement/restoration, warlock affliction/demonology/destruction, warrior arms/fury/protection. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Counts from Talents Forever (https://talentsforever.com/), the site's own tally of builds planned on it. A count of what people plan, not a tier list.",
  "class": "Druid",
  "counted_on": "28 Dec 2026",
  "level_30": [
    {
      "calculator_url": "https://talentsforever.com/druid/30/5032220115---12",
      "close_builds": 4,
      "key_talents": [
        "Starlight Wrath"
      ],
      "key_text": "Maxes Starlight Wrath, Moonglow, Moon and Stars, Nature's Majesty, Nature's Reach, Nature's Splendor and 2 more.",
      "lead_tree": "Balance",
      "level": 30,
      "name": "Level 30 Balance Druid build, 21 points, Moonkin, Nature's Majesty build",
      "opened": null,
      "people_days": 20,
      "points": [
        {
          "points": 21,
          "tree": "Balance"
        }
      ],
      "rank": 1,
      "saved": null,
      "share_pct": 11.3,
      "shared": null,
      "total_points": 21
    }
  ],
  "level_30_from_leveling": [
    {
      "calculator_url": "https://talentsforever.com/druid/30/-50230002123102--QTSXYZbda-12",
      "points": "0/21/0",
      "tree": "Feral Combat"
    }
  ],
  "level_60": [
    {
      "calculator_url": "https://talentsforever.com/druid/60/05102201-0520210212301212-05531001001-12",
      "close_builds": 74,
      "key_talents": [
        "Leader of the Pack"
      ],
      "key_text": "Takes Leader of the Pack and Natural Instinct 2/2. Maxes Genesis, Nature's Majesty, Nature's Reach, Nature's Splendor, Furor, Feral Swiftness and 14 more.",
      "lead_tree": "Feral Combat",
      "level": 60,
      "name": "Feral Combat / Restoration Druid 11/24/16",
      "opened": 52616,
      "people_days": null,
      "points": [
        {
          "points": 11,
          "tree": "Balance"
        }
      ],
      "rank": 1,
      "saved": 201,
      "share_pct": 15.6,
      "shared": 576,
      "total_points": 51
    }
  ],
  "observed_at_ms": 1798475702041,
  "spec": null,
  "spec_shares": [
    {
      "share_pct": 48,
      "tree": "Feral Combat"
    }
  ],
  "url": "https://talentsforever.com/druid/builds"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `class` | The queried character class name. |
| `spec_shares[].tree` | Name of the class talent tree. |
| `spec_shares[].share_pct` | Percentage of planned builds focused primarily on this tree. |
| `level_60[].rank` | Popularity rank for the level 60 build family, starting at 1. |
| `level_60[].share_pct` | Percentage share of total level 60 builds represented by this build family. |
| `level_60[].key_talents` | Array of prominent talent names selected in this build. |
| `level_60[].calculator_url` | Web URL to view the talent tree allocation in the Talents Forever calculator. |
| `level_60[].points[].points` | Total talent points allocated into the specified tree for this build. |
| `level_30[].close_builds` | Count of minor talent variations grouped under this level 30 build template. |
| `level_30_from_leveling[].points` | Point allocation across trees written as a slash-delimited string, such as 0/21/0. |

### Notes

- The `class` parameter is required; the `spec` parameter is optional and filters results to builds leading with that talent tree.
- Data reflects user planning counts from Talents Forever rather than performance-based tier lists.
- Pass any `calculator_url` to [talentsforever/talents](talents.md) as the `build` parameter to view individual talent rank selections.
- Data comes from Talents Forever and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/talentsforever/builds.json`](../../../catalog/models/talentsforever/builds.json) · Store page: https://www.sandbase.ai/model/talentsforever/builds
