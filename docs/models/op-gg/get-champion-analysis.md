# OP.GG Get Champion Analysis API: pricing, parameters and code examples

`op-gg/get-champion-analysis` · data API · OP.GG · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/op-gg.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=op-gg%2Fget-champion-analysis#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Build, matchup or 'how strong is X in lane Y' questions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Fget-champion-analysis#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Fget-champion-analysis#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "op-gg/get-champion-analysis", "champion": "Ahri"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('op-gg/get-champion-analysis', {'champion': 'Ahri'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("op-gg/get-champion-analysis", {
  "champion": "Ahri"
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
	result, err := c.Run(ctx, "op-gg/get-champion-analysis", sandbase.Params{
		"champion": "Ahri",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/op-gg/get-champion-analysis` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tier` | string |  | Rank filter as op.gg names it: `all`, `emerald_plus`, `diamond_plus`, `master_plus`, `challenger`, ... Omit for the site default.  |
| `champion` | string | yes | Champion name as displayed (`Twisted Fate`, `Kai'Sa`) or in the MCP server's UPPER_SNAKE_CASE (`TWISTED_FATE`, `KAISA`). Spaces become `_`, apostrophes are dropped, case is ignored.  |
| `position` | string |  | Lane; `all` aggregates every lane.  |
| `game_mode` | string |  | Game mode.  |

## Details

Returns aggregated gameplay statistics, matchup data, and the most common builds for a single champion in a specific lane and game mode. Requests require the champion name, lane position, and game mode, with an optional filter for rank tier.

### Use cases

- Displaying recommended item builds, runes, and skill max order in a pre-game drafting tool.
- Analyzing favorable and unfavorable lane matchups for a selected champion.
- Checking champion performance metrics such as win rate, pick rate, and ban rate in a specific rank tier.
- Tracking popular summoner spell combinations and starting items for specific champion roles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/op-gg/get-champion-analysis" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"champion": "Ahri", "game_mode": "ranked", "position": "mid", "tier": "emerald_plus"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `champion` | string | Yes | Champion name as displayed (`Twisted Fate`, `Kai'Sa`) or in the MCP server's UPPER_SNAKE_CASE (`TWISTED_FATE`, `KAISA`). Spaces become `_`, apostrophes are dropped, case is ignored. |
| `game_mode` | string | No | Game mode. |
| `position` | string | No | Lane; `all` aggregates every lane. |
| `tier` | string | No | Rank filter as op.gg names it: `all`, `emerald_plus`, `diamond_plus`, `master_plus`, `challenger`, ... Omit for the site default. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "boots": {
    "ids": [
      3020
    ],
    "names": [
      "Sorcerer's Shoes"
    ],
    "pick_rate": 0.58,
    "play": 65114,
    "win": 33738
  },
  "champion": "AHRI",
  "core_items": {
    "ids": [
      3118
    ],
    "names": [
      "Malignance"
    ],
    "pick_rate": 0.12,
    "play": 7378,
    "win": 3851
  },
  "counters_meta": null,
  "damage_type": "AP",
  "game_mode": "ranked",
  "observed_at_ms": 1798478516640,
  "position": "mid",
  "runes": {
    "pick_rate": 0.49,
    "play": 64371,
    "primary_page_name": "Domination",
    "primary_rune_names": [
      "Electrocute"
    ],
    "secondary_page_name": "Sorcery",
    "secondary_rune_names": [
      "Transcendence"
    ],
    "stat_mods": [
      5005
    ],
    "win": 32652
  },
  "skill_masteries": {
    "ids": [
      "Q"
    ],
    "pick_rate": 0.93,
    "play": 2396,
    "win": 1408
  },
  "skills": {
    "order": [
      "W"
    ],
    "pick_rate": 0.59,
    "play": 1516,
    "win": 877
  },
  "source": {
    "server": "https://mcp-api.op.gg/mcp",
    "tool": "lol_get_champion_analysis"
  },
  "starter_items": {
    "ids": [
      1056
    ],
    "names": [
      "Doran's Ring"
    ],
    "pick_rate": 0.98,
    "play": 2051,
    "win": 1012
  },
  "strong_counters": [
    {
      "champion_id": 14,
      "champion_name": "Sion",
      "counter_win_rate": 0.43,
      "my_win_rate": 0.57,
      "play": 960,
      "win": 544,
      "win_rate": 0.57
    }
  ],
  "summary": {
    "ban_rate": 0.04,
    "id": 103,
    "is_rip": false,
    "is_rotation": false,
    "kda": 2.55,
    "pick_rate": 0.11,
    "play": 377745,
    "rank": 4,
    "tier": 1,
    "win_rate": 0.51
  },
  "summoner_spells": {
    "ids": [
      4
    ],
    "names": [
      4
    ],
    "pick_rate": 0.67,
    "play": 2038,
    "win": 1057
  },
  "tier": "emerald_plus",
  "weak_counters": [
    {
      "champion_id": 800,
      "champion_name": "Mel",
      "counter_win_rate": 0.52,
      "my_win_rate": 0.48,
      "play": 4864,
      "win": 2347,
      "win_rate": 0.52
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `summary.win_rate` | Overall win rate of the champion in the requested lane and tier, expressed as a decimal ratio between 0.0 and 1.0. |
| `summary.tier` | Performance ranking tier assigned to the champion for the selected position, represented as an integer. |
| `core_items.names[]` | Array of item names that make up the most common 3-item core build. |
| `runes.primary_page_name` | Name of the primary rune tree for the most popular rune setup. |
| `skill_masteries.ids[]` | Order in which abilities are fully leveled to maximum rank, represented by skill letters. |
| `skills.order[]` | Sequence of abilities taken across the first three champion levels. |
| `strong_counters[].champion_name` | Name of an opposing champion against whom this champion holds a favorable matchup win rate. |
| `weak_counters[].counter_win_rate` | Win rate of the opposing champion in head-to-head lane encounters, expressed as a decimal. |

### Notes

- Champion names accept regular display formats or UPPER_SNAKE_CASE (for example, `Twisted Fate` or `TWISTED_FATE`); invalid or unrecognized names return a `not_found` status.
- Lane positions can be set to a specific role like `mid` or `all` to aggregate data across all lanes.
- To compare relative strength across multiple champions in the same lane rather than analyzing an individual pick, use [op-gg/list-champion-tiers](list-champion-tiers.md).
- Data comes from OP.GG and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/op-gg/get-champion-analysis.json`](../../../catalog/models/op-gg/get-champion-analysis.json) · Store page: https://www.sandbase.ai/model/op-gg/get-champion-analysis
