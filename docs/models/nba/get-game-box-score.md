# NBA.com Get Game Box Score API: pricing, parameters and code examples

`nba/get-game-box-score` · data API · NBA.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nba-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nba%2Fget-game-box-score#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a game id (list_games, list_player_box_scores, get_player_game_log) or a pasted nba.com/game URL and need player-level box score lines.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nba%2Fget-game-box-score#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nba%2Fget-game-box-score#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nba/get-game-box-score", "game_id": "0022600144"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nba/get-game-box-score', {'game_id': '0022600144'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nba/get-game-box-score", {
  "game_id": "0022600144"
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
	result, err := c.Run(ctx, "nba/get-game-box-score", sandbase.Params{
		"game_id": "0022600144",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nba/get-game-box-score` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.nba.com/game/{away}-vs-{home}-{gameId}[/box-score] URL; alternative to game_id.  |
| `game_id` | string |  | 10-digit nba.com game id (0022600144), as returned by list_games and list_player_box_scores. Pattern: ^[0-9]{10}$.  |

## Details

Returns the complete official box score for a single NBA game, including player-level statistics, team totals, period-by-period scoring, arena details, and assigned officials. It accepts either a 10-digit NBA game identifier or a direct nba.com game URL. Data updates in real time during live games and defaults to historical statistics for past seasons.

### Use cases

- Displaying comprehensive player stat lines such as points, rebounds, assists, and shooting percentages for a post-game recap.
- Tracking real-time score changes, current period, and game clock status during live matchups.
- Comparing team-level aggregate metrics including bench scoring, points in the paint, and fast break points.
- Retrieving venue and referee assignments associated with a specific completed game.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nba/get-game-box-score" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"game_id": "0022600144"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `game_id` | string | No | 10-digit nba.com game id (0022600144), as returned by list_games and list_player_box_scores. Pattern: ^[0-9]{10}$. |
| `url` | string | No | A pasted https://www.nba.com/game/{away}-vs-{home}-{gameId}[/box-score] URL; alternative to game_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "arena": {
    "city": "Atlanta",
    "country": null,
    "name": "State Farm Arena",
    "state": "GA",
    "timezone": "America/New_York"
  },
  "attendance": 15025,
  "away_team": {
    "city": "Cleveland",
    "name": "Cavaliers",
    "period_scores": [
      {
        "period": 1,
        "period_type": "REGULAR",
        "score": 28
      }
    ],
    "players": [
      {
        "assists": 3,
        "blocks": 2,
        "family_name": "Watson",
        "field_goal_pct": 0.125,
        "field_goals_attempted": 8,
        "field_goals_made": 1,
        "first_name": "Peyton",
        "fouls_personal": 5,
        "free_throw_pct": 0.5,
        "free_throws_attempted": 4,
        "free_throws_made": 2,
        "jersey_num": "8",
        "minutes": "22:22",
        "name": "Peyton Watson",
        "not_playing_reason": null,
        "person_id": 1631212,
        "played": true,
        "plus_minus": -10,
        "points": 4,
        "position": "SF",
        "rebounds_defensive": 3,
        "rebounds_offensive": 1,
        "rebounds_total": 4,
        "seconds_played": 1342,
        "starter": true,
        "status": "ACTIVE",
        "steals": 0,
        "three_point_pct": 0,
        "three_pointers_attempted": 3,
        "three_pointers_made": 0,
        "turnovers": 2,
        "url": "https://www.nba.com/player/1631212"
      }
    ],
    "score": 111,
    "team_id": 1610612739,
    "totals": {
      "assists": 26,
      "bench_points": 36,
      "biggest_lead": 15,
      "blocks": 5,
      "field_goal_pct": 0.4367816091954023,
      "field_goals_attempted": 87,
      "field_goals_made": 38,
      "fouls_personal": 19,
      "free_throw_pct": 0.7586206896551724,
      "free_throws_attempted": 29,
      "free_throws_made": 22,
      "lead_changes": 1,
      "minutes": "240:00",
      "plus_minus": null,
      "points": 111,
      "points_fast_break": 4,
      "points_from_turnovers": 7,
      "points_in_the_paint": 46,
      "points_second_chance": 13,
      "rebounds_defensive": 36,
      "rebounds_offensive": 9,
      "rebounds_total": 54,
      "seconds_played": 14400,
      "steals": 3,
      "three_point_pct": 0.30952380952380953,
      "three_pointers_attempted": 42,
      "three_pointers_made": 13,
      "times_tied": 1,
      "turnovers": 9
    },
    "tricode": "CLE"
  },
  "duration_minutes": 138,
  "game_clock": "PT00M00.00S",
  "game_code": "20261029/CLEATL",
  "game_id": "0022600144",
  "game_time_local": "2026-10-29T20:00:00-04:00",
  "game_time_utc": "2026-10-30T00:00:00Z",
  "home_team": {
    "city": "Atlanta",
    "name": "Hawks",
    "period_scores": [
      {
        "period": 1,
        "period_type": "REGULAR",
        "score": 16
      }
    ],
    "players": [
      {
        "assists": 5,
        "blocks": 0,
        "family_name": "Daniels",
        "field_goal_pct": 0.25,
        "field_goals_attempted": 8,
        "field_goals_made": 2,
        "first_name": "Dyson",
        "fouls_personal": 2,
        "free_throw_pct": 0,
        "free_throws_attempted": 0,
        "free_throws_made": 0,
        "jersey_num": "5",
        "minutes": "32:25",
        "name": "Dyson Daniels",
        "not_playing_reason": null,
        "person_id": 1630700,
        "played": true,
        "plus_minus": -3,
        "points": 4,
        "position": "SF",
        "rebounds_defensive": 4,
        "rebounds_offensive": 2,
        "rebounds_total": 6,
        "seconds_played": 1945,
        "starter": true,
        "status": "ACTIVE",
        "steals": 1,
        "three_point_pct": 0,
        "three_pointers_attempted": 1,
        "three_pointers_made": 0,
        "turnovers": 0,
        "url": "https://www.nba.com/player/1630700"
      }
    ],
    "score": 114,
    "team_id": 1610612737,
    "totals": {
      "assists": 34,
      "bench_points": 34,
      "biggest_lead": 11,
      "blocks": 3,
      "field_goal_pct": 0.4421052631578947,
      "field_goals_attempted": 95,
      "field_goals_made": 42,
      "fouls_personal": 22,
      "free_throw_pct": 0.7222222222222223,
      "free_throws_attempted": 18,
      "free_throws_made": 13,
      "lead_changes": 1,
      "minutes": "240:00",
      "plus_minus": null,
      "points": 114,
      "points_fast_break": 15,
      "points_from_turnovers": 9,
      "points_in_the_paint": 50,
      "points_second_chance": 16,
      "rebounds_defensive": 38,
      "rebounds_offensive": 15,
      "rebounds_total": 61,
      "seconds_played": 14400,
      "steals": 4,
      "three_point_pct": 0.3953488372093023,
      "three_pointers_attempted": 43,
      "three_pointers_made": 17,
      "times_tied": 1,
      "turnovers": 11
    },
    "tricode": "ATL"
  },
  "observed_at_ms": 1798478267379,
  "officials": [
    {
      "assignment": "OFFICIAL1",
      "jersey_num": "64",
      "name": "Justin Van Duyne",
      "person_id": 203593
    }
  ],
  "period": 4,
  "regulation_periods": 4,
  "source": "cdn_livedata",
  "source_url": "https://cdn.nba.com/static/json/liveData/boxscore/boxscore_0022600144.json",
  "status": 3,
  "status_text": "Final",
  "url": "https://www.nba.com/game/cle-vs-atl-0022600144/box-score"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `game_id` | The unique 10-digit identifier for the NBA game. |
| `status_text` | The current state or stage of the game, such as 'Final' or period information. |
| `arena.name` | The name of the venue hosting the game. |
| `away_team.period_scores[].score` | Points scored by the away team in a specific period. |
| `away_team.players[].minutes` | Playing time logged by the player, formatted as MM:SS. |
| `away_team.players[].plus_minus` | Point differential for the team while the player was active on the court. |
| `home_team.totals.points_in_the_paint` | Total points scored by the home team inside the key area. |
| `officials[].name` | Full name of the assigned game official. |
| `source` | Identifies the underlying data feed used, such as 'cdn_livedata' or fallback statistical feeds. |

### Notes

- Identify games using either a 10-digit numeric `game_id` or by providing a full nba.com game `url`.
- Valid game identifiers can be retrieved from endpoints like [list-games](list-games.md) or [list-player-box-scores](list-player-box-scores.md).
- For older games missing a live feed, the response falls back to historical records where game-header fields like arena details may be null.
- Data comes from NBA.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nba/get-game-box-score.json`](../../../catalog/models/nba/get-game-box-score.json) · Store page: https://www.sandbase.ai/model/nba/get-game-box-score
