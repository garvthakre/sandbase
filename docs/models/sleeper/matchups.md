# Sleeper Matchups API: pricing, parameters and code examples

`sleeper/matchups` · data API · Sleeper · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sleeper.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sleeper%2Fmatchups#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Scores, opponents and start/sit checks on a week's starting lineups.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fmatchups#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fmatchups#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sleeper/matchups", "league_id": "1383225688680583168", "week": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sleeper/matchups', {'league_id': '1383225688680583168', 'week': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sleeper/matchups", {
  "league_id": "1383225688680583168",
  "week": 10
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
	result, err := c.Run(ctx, "sleeper/matchups", sandbase.Params{
		"league_id": "1383225688680583168",
		"week": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sleeper/matchups` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number | yes | League week (leg).  |
| `league_id` | string | yes | Sleeper league id (digits), from a sleeper.com/leagues/<id> URL or the Sleeper app. Pattern: ^[0-9]{6,20}$.  |

## Details

This API returns weekly head-to-head matchup data and scores for a specific Sleeper fantasy league. It requires a numeric league ID and the target week number. The response provides matchup pairings, roster point totals, scoring breakdowns for all players, and detailed metadata for every starter.

### Use cases

- Displaying live head-to-head weekly fantasy scoreboards and opponent pairings.
- Evaluating lineup legality by checking whether active starters are ruled out, on bye, or locked.
- Tracking individual scoring outputs for both active starters and bench players across all rosters.
- Powering start and sit recommendation tools that verify player game locks before proposing roster moves.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sleeper/matchups" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": "1383225688680583168", "week": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league_id` | string | Yes | Sleeper league id (digits), from a sleeper.com/leagues/<id> URL or the Sleeper app. Pattern: ^[0-9]{6,20}$. |
| `week` | number | Yes | League week (leg). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "league_id": "1383225688680583168",
  "matchups": [
    {
      "matchup_id": 4,
      "players_points": {
        "10232": 0,
        "11575": 0.8,
        "11579": 2.1,
        "11583": 0,
        "11647": 2.9,
        "11783": 27.1,
        "13272": 4.42,
        "13279": 0,
        "13330": 1.8,
        "13425": 0,
        "4217": 32.4,
        "5045": 0,
        "5850": 0,
        "6804": 14.8,
        "7594": 65.7,
        "8138": 43.7,
        "8148": 8,
        "9221": 85.2,
        "9501": 0.9,
        "9753": 11.9
      },
      "points": 291.8,
      "roster_id": 1,
      "starters": [
        {
          "bye_week": 6,
          "depth_chart_order": 1,
          "depth_chart_position": "RB",
          "fantasy_positions": [
            "RB"
          ],
          "flags": [
            "locked"
          ],
          "game": {
            "date": "2026-11-15",
            "game_id": "202611011",
            "home": true,
            "opponent": "NE",
            "status": "complete"
          },
          "injury_body_part": null,
          "injury_start_date": null,
          "injury_status": null,
          "locked": true,
          "name": "Jahmyr Gibbs",
          "on_bye": false,
          "player_id": "9221",
          "points": 85.2,
          "position": "RB",
          "practice_participation": null,
          "status": "Active",
          "team": "DET",
          "week": 10,
          "years_exp": 3
        }
      ]
    }
  ],
  "observed_at_ms": 1798475953320,
  "season": "2026",
  "week": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matchups[].matchup_id` | Identifier linking head-to-head opponents; rosters that share the same matchup ID are playing each other. |
| `matchups[].roster_id` | Numeric identifier of the fantasy roster within the league. |
| `matchups[].points` | Total fantasy points accumulated by the roster's starting lineup for the week. |
| `matchups[].players_points` | Key-value map of player IDs to their individual fantasy points scored in the given week. |
| `matchups[].starters[].player_id` | String identifier for the starting player. |
| `matchups[].starters[].points` | Fantasy points scored by this individual starter. |
| `matchups[].starters[].locked` | Boolean flag indicating if the player's NFL game has started or finished, freezing them in place. |
| `matchups[].starters[].flags[]` | Status tags applied to the starter for the week, such as 'locked', 'injured', or 'out'. |
| `matchups[].starters[].game.status` | Current progress status of the starter's NFL game, such as 'complete'. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the matchup data was recorded. |

### Notes

- The league_id parameter must be a string of 6 to 20 digits, and week must be provided as a number.
- Weeks with no scheduled games return an empty matchups list, while an unassigned or invalid league_id returns a not_found error.
- Players with the 'locked' flag can no longer be added, dropped, started, or benched because their NFL game is underway or completed.
- To map roster IDs to user profiles or review overall league standings, use [sleeper/league-rosters](league-rosters.md).
- Data comes from Sleeper and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sleeper/matchups.json`](../../../catalog/models/sleeper/matchups.json) · Store page: https://www.sandbase.ai/model/sleeper/matchups
