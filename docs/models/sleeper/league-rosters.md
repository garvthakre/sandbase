# Sleeper League Rosters API: pricing, parameters and code examples

`sleeper/league-rosters` · data API · Sleeper · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sleeper.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sleeper%2Fleague-rosters#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Lineup advice, start/sit, waiver and drop decisions for a team in a Sleeper league.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fleague-rosters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fleague-rosters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sleeper/league-rosters", "league_id": "1383225688680583168"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sleeper/league-rosters', {'league_id': '1383225688680583168'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sleeper/league-rosters", {
  "league_id": "1383225688680583168"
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
	result, err := c.Run(ctx, "sleeper/league-rosters", sandbase.Params{
		"league_id": "1383225688680583168",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sleeper/league-rosters` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | Regular-season NFL week 1-18 to check. Defaults to Sleeper's current NFL week.  |
| `league_id` | string | yes | Sleeper league id (digits), from a sleeper.com/leagues/<id> URL or the Sleeper app. Pattern: ^[0-9]{6,20}$.  |
| `roster_id` | number |  | Only this roster (1 to total_rosters). One roster is faster than the whole league.  |

## Details

Returns fantasy rosters for an entire Sleeper league or a single roster ID, including win-loss records, points, and current lineup assignments. Each player includes positional depth, injury details, game kickoff status, and actionable operational flags. Requests require a numeric Sleeper league ID and accept optional filters for week number and roster ID.

### Use cases

- Evaluate weekly start and sit recommendations based on player injury status, bye weeks, and kickoff locks.
- Audit fantasy lineups to detect empty starter spots or bench players started in error.
- Verify whether specific players can be added or dropped before their NFL games kick off.
- Track league standings by comparing team records, points for, and points against.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sleeper/league-rosters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": "1383225688680583168"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league_id` | string | Yes | Sleeper league id (digits), from a sleeper.com/leagues/<id> URL or the Sleeper app. Pattern: ^[0-9]{6,20}$. |
| `roster_id` | number | No | Only this roster (1 to total_rosters). One roster is faster than the whole league. |
| `week` | number | No | Regular-season NFL week 1-18 to check. Defaults to Sleeper's current NFL week. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "league_id": "1383225688680583168",
  "observed_at_ms": 1798475953438,
  "rosters": [
    {
      "co_owner_ids": [],
      "empty_starter_slots": 0,
      "losses": 6,
      "owner_display_name": "PiBK",
      "owner_id": "994769240152461312",
      "players": [
        {
          "bye_week": 6,
          "depth_chart_order": 1,
          "depth_chart_position": "RB",
          "fantasy_positions": [
            "RB"
          ],
          "flags": [],
          "game": {
            "date": "2026-12-28",
            "game_id": "202611611",
            "home": true,
            "opponent": "NYG",
            "status": "pre_game"
          },
          "injury_body_part": null,
          "injury_start_date": null,
          "injury_status": null,
          "locked": false,
          "name": "Jahmyr Gibbs",
          "on_bye": false,
          "player_id": "9221",
          "position": "RB",
          "practice_participation": null,
          "slot": "starter",
          "starter_slot": 0,
          "status": "Active",
          "team": "DET",
          "week": 16,
          "years_exp": 3
        }
      ],
      "points_against": 3181.24,
      "points_for": 4155.12,
      "roster_id": 1,
      "team_name": null,
      "ties": 0,
      "wins": 24
    }
  ],
  "season": "2026",
  "season_type": "regular",
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `league_id` | The unique numeric identifier of the Sleeper league as a string. |
| `week` | The regular-season NFL week number (1 to 18) evaluated for the rosters. |
| `rosters[].roster_id` | The sequential integer identifier for the roster within the league. |
| `rosters[].owner_display_name` | The username of the primary fantasy manager who owns the roster. |
| `rosters[].wins` | The total number of regular-season matchups won by this roster. |
| `rosters[].players[].slot` | The fantasy lineup designation for the player, such as starter, bench, reserve, or taxi. |
| `rosters[].players[].starter_slot` | Zero-indexed integer order of the player's starter position in the active lineup, or null if benched. |
| `rosters[].players[].locked` | Boolean indicating whether the player's NFL game has already kicked off or concluded. |
| `rosters[].players[].flags` | List of string status tags summarizing player availability, such as locked, injured, out, or bye. |
| `rosters[].players[].game.status` | Current progress state of the player's weekly NFL game, such as pre_game or complete. |

### Notes

- Providing a specific roster_id executes faster than requesting all rosters in the league.
- Requests for invalid or nonexistent league_id or roster_id values return a not_found error.
- Lineup assignments reflect the latest configuration set by the manager in Sleeper.
- To retrieve individual fantasy matchup scores for these rosters, use [sleeper/matchups](matchups.md).
- Data comes from Sleeper and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sleeper/league-rosters.json`](../../../catalog/models/sleeper/league-rosters.json) · Store page: https://www.sandbase.ai/model/sleeper/league-rosters
