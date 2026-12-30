# Cito Cod Player Stats API: pricing, parameters and code examples

`cito/cod-player-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcod-player-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one Call of Duty pro player's statistics by season, team and mode: K/D, damage and mode-specific stats.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-player-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-player-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cod-player-stats", "player": "shotzzy"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cod-player-stats', {'player': 'shotzzy'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cod-player-stats", {
  "player": "shotzzy"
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
	result, err := c.Run(ctx, "cito/cod-player-stats", sandbase.Params{
		"player": "shotzzy",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cod-player-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `player` | string | yes | Player id or handle slug, such as shotzzy.  |

## Details

The Cito Cod Player Stats API returns career and current season statistics for individual professional Call of Duty players. It requires a player's ID or handle slug as input. The response includes biographical details, current team metadata, mode-specific performance metrics, and historical season totals.

### Use cases

- Display player profile pages with real names, current team roles, and nationalities.
- Evaluate player efficiency in specific competitive modes like Hardpoint, Control, and Search and Destroy.
- Track year-over-year player progression using historical kill, death, and K/D records.
- Calculate offensive ratings using standardized metrics like damage and kills per ten minutes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cod-player-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player": "shotzzy"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player` | string | Yes | Player id or handle slug, such as shotzzy. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currentSeasonStats": {
    "aggregate": {
      "mapLosses": 18,
      "mapWinPercentage": 60.87,
      "mapWins": 28,
      "mapsPlayed": 46,
      "matchesPlayed": 12
    },
    "control": {
      "killsPerTen": 0
    },
    "hardpoint": {
      "hillTime": 1443,
      "killsPerTen": 23.77
    },
    "overall": {
      "assists": 365,
      "damagePerTen": 3048.65,
      "deaths": 851,
      "kdRatio": 0.999,
      "kills": 850,
      "killsPerTen": 24.25
    },
    "searchAndDestroy": {
      "defuses": 2,
      "firstBloods": 18,
      "kdRatio": 0.957,
      "plants": 6
    },
    "season": "2027"
  },
  "currentTeam": {
    "name": "OpTic Texas",
    "role": "SMG",
    "slug": "optic-texas"
  },
  "historicalStats": [
    {
      "deaths": 851,
      "kdRatio": 0.999,
      "kills": 850,
      "mapsPlayed": 46,
      "season": "2027"
    }
  ],
  "player": {
    "codPlayerId": "3f26b242-017e-44ec-ae50-e760fd1f7de2",
    "ign": "Shotzzy",
    "nationality": "US",
    "realName": "Anthony Cuevas-Castro"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `player.ign` | In-game name or competitive handle of the player. |
| `player.codPlayerId` | Unique UUID assigned to the player. |
| `currentTeam.name` | Display name of the team the player currently represents. |
| `currentSeasonStats.season` | Year identifier for the current competitive season as a string. |
| `currentSeasonStats.overall.kdRatio` | Overall kill-to-death ratio across all matches played in the current season. |
| `currentSeasonStats.overall.damagePerTen` | Average damage output per ten minutes across all modes in the current season. |
| `currentSeasonStats.hardpoint.hillTime` | Total time in seconds spent securing the objective in Hardpoint matches. |
| `currentSeasonStats.searchAndDestroy.firstBloods` | Total number of opening kills secured in Search and Destroy rounds. |
| `historicalStats[].season` | Competitive year string for each completed past season entry. |
| `historicalStats[].kdRatio` | Overall kill-to-death ratio recorded during that historical season. |

### Notes

- Requests require the `player` parameter populated with a valid player slug or ID (for example, "shotzzy").
- Normalized metrics like `damagePerTen` and `killsPerTen` calculate rate statistics per ten minutes of play time.
- To retrieve individual game performances rather than aggregate season figures, use [cito/cod-match-player-stats](cod-match-player-stats.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cod-player-stats.json`](../../../catalog/models/cito/cod-player-stats.json) · Store page: https://www.sandbase.ai/model/cito/cod-player-stats
