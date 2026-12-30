# NBA.com Get Player Game Log API: pricing, parameters and code examples

`nba/get-player-game-log` · data API · NBA.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nba-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nba%2Fget-player-game-log#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For one player's season log; chain the game ids into get_game_box_score.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nba%2Fget-player-game-log#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nba%2Fget-player-game-log#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nba/get-player-game-log", "player_id": "201935"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nba/get-player-game-log', {'player_id': '201935'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nba/get-player-game-log", {
  "player_id": "201935"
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
	result, err := c.Run(ctx, "nba/get-player-game-log", sandbase.Params{
		"player_id": "201935",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nba/get-player-game-log` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `season` | string |  | NBA season as nba.com writes it, YYYY-YY (2026-27). Default: the season in progress today. Pattern: ^[0-9]{4}-[0-9]{2}$.  |
| `player_id` | string | yes | Numeric nba.com person id (201935), as returned by search_players, list_player_box_scores and get_game_box_score. Pattern: ^[0-9]{1,12}$.  |
| `season_type` | string |  | stats.nba.com SeasonType. Default Regular Season.  |

## Details

Returns game-by-game box score lines for a single NBA player across a specified season and season type. It requires a numeric player ID and accepts optional parameters for the season format and competition stage. Output fields include game dates, matchups, minutes played, shooting splits, box score statistics, and outcome indicators.

### Use cases

- Track an individual player's game-by-game statistical trends across a regular season or playoff run.
- Identify recent scoring streaks, shooting slumps, or minute fluctuations over recent matchups.
- Collect game IDs across a player's season to pull complete team box scores.
- Audit single-game performances like double-doubles, high plus-minus marks, or turnover counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nba/get-player-game-log" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player_id": "201935"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player_id` | string | Yes | Numeric nba.com person id (201935), as returned by search_players, list_player_box_scores and get_game_box_score. Pattern: ^[0-9]{1,12}$. |
| `season` | string | No | NBA season as nba.com writes it, YYYY-YY (2026-27). Default: the season in progress today. Pattern: ^[0-9]{4}-[0-9]{2}$. |
| `season_type` | string | No | stats.nba.com SeasonType. Default Regular Season. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "games": [
    {
      "assists": 7,
      "blocks": 0,
      "field_goal_pct": 0.6,
      "field_goals_attempted": 15,
      "field_goals_made": 9,
      "fouls_personal": 2,
      "free_throw_pct": 1,
      "free_throws_attempted": 9,
      "free_throws_made": 9,
      "game_date": "2026-12-27",
      "game_id": "0022600447",
      "game_url": "https://www.nba.com/game/0022600447",
      "matchup": "CLE vs. WAS",
      "minutes": 36,
      "player_id": 201935,
      "plus_minus": 24,
      "points": 29,
      "rebounds_defensive": 4,
      "rebounds_offensive": 1,
      "rebounds_total": 5,
      "season_id": "22026",
      "steals": 2,
      "three_point_pct": 0.25,
      "three_pointers_attempted": 8,
      "three_pointers_made": 2,
      "turnovers": 4,
      "win_loss": "W"
    }
  ],
  "observed_at_ms": 1798475882424,
  "player_id": 201935,
  "season": "2026-27",
  "season_type": "Regular Season",
  "source_url": "https://stats.nba.com/stats/playergamelog?PlayerID=201935&Season=2026-27&SeasonType=Regular%20Season&LeagueID=00",
  "url": "https://www.nba.com/player/201935"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of games returned in the player's log for the specified season. |
| `games[].game_id` | Ten-digit numeric string uniquely identifying the game. |
| `games[].game_date` | Date the game was played, formatted as YYYY-MM-DD. |
| `games[].matchup` | Matchup string indicating the player's team and opponent, with 'vs.' for home games and '@' for away games. |
| `games[].win_loss` | Game outcome for the player's team, represented as 'W' for a win or 'L' for a loss. |
| `games[].minutes` | Number of minutes the player played during the game. |
| `games[].field_goal_pct` | Field goal conversion rate expressed as a decimal between 0 and 1. |
| `games[].plus_minus` | Net point differential for the team while the player was on the court. |
| `games[].points` | Total points scored by the player in the game. |
| `season` | The NBA season label for the log, formatted as YYYY-YY. |

### Notes

- The `player_id` must be a numeric string up to 12 digits, such as IDs obtained from [nba/search-players](search-players.md).
- The `season` parameter defaults to the current season and requires the `YYYY-YY` format (e.g., '2026-27').
- If a valid player has no logged appearances in the requested season, `games` returns an empty array, while an unrecognized `player_id` returns a not found error.
- Individual `games[].game_id` values can be passed into [nba/get-game-box-score](get-game-box-score.md) to retrieve complete box score details for all participants.
- Data comes from NBA.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nba/get-player-game-log.json`](../../../catalog/models/nba/get-player-game-log.json) · Store page: https://www.sandbase.ai/model/nba/get-player-game-log
