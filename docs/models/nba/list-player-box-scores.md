# NBA.com List Player Box Scores API: pricing, parameters and code examples

`nba/list-player-box-scores` · data API · NBA.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nba-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nba%2Flist-player-box-scores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To scan every player's line across games on a date or range, or a team's players; use get_game_box_score for one game and get_player_game_log for one player.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nba%2Flist-player-box-scores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nba%2Flist-player-box-scores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nba/list-player-box-scores"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nba/list-player-box-scores', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nba/list-player-box-scores", {});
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
	result, err := c.Run(ctx, "nba/list-player-box-scores", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nba/list-player-box-scores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string |  | Three-letter team tricode (ATL, CLE); case-insensitive. Pattern: ^[A-Za-z]{3}$.  |
| `limit` | number |  | Rows per page, 1-500. Default 100.  |
| `offset` | number |  | Rows to skip; use next_offset from the previous page.  |
| `season` | string |  | NBA season as nba.com writes it, YYYY-YY (2026-27). Default: the season in progress today. Pattern: ^[0-9]{4}-[0-9]{2}$.  |
| `date_to` | string |  | Last game date YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `date_from` | string |  | First game date YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `season_type` | string |  | stats.nba.com SeasonType. Default Regular Season.  |

## Details

Returns individual player box-score lines across NBA games, detailing statistics such as minutes, points, rebounds, assists, shooting percentages, and fantasy points. Requests accept optional filters for season, season type, date ranges, and three-letter team codes. When no parameters are provided, it defaults to the current regular season.

### Use cases

- Retrieve all player stat lines recorded across the league on a specific calendar date.
- Track game-by-game individual box scores for all active players on a specific team.
- Calculate season-wide per-game fantasy basketball scoring across multiple rosters.
- Identify top statistical performances in points, assists, or plus-minus over a given date window.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nba/list-player-box-scores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | No | First game date YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Last game date YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page, 1-500. Default 100. |
| `offset` | number | No | Rows to skip; use next_offset from the previous page. |
| `season` | string | No | NBA season as nba.com writes it, YYYY-YY (2026-27). Default: the season in progress today. Pattern: ^[0-9]{4}-[0-9]{2}$. |
| `season_type` | string | No | stats.nba.com SeasonType. Default Regular Season. |
| `team` | string | No | Three-letter team tricode (ATL, CLE); case-insensitive. Pattern: ^[A-Za-z]{3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "date_from": null,
  "date_to": null,
  "next_offset": 100,
  "observed_at_ms": 1798475884993,
  "offset": 0,
  "rows": [
    {
      "assists": 0,
      "blocks": 1,
      "fantasy_points": 18,
      "field_goal_pct": 0.429,
      "field_goals_attempted": 7,
      "field_goals_made": 3,
      "fouls_personal": 0,
      "free_throw_pct": null,
      "free_throws_attempted": 0,
      "free_throws_made": 0,
      "game_date": "2026-12-27",
      "game_id": "0022600454",
      "game_url": "https://www.nba.com/game/0022600454",
      "matchup": "DEN vs. IND",
      "minutes": 15,
      "player_id": 1628963,
      "player_name": "Marvin Bagley III",
      "player_url": "https://www.nba.com/player/1628963",
      "plus_minus": 4,
      "points": 6,
      "rebounds_defensive": 3,
      "rebounds_offensive": 2,
      "rebounds_total": 5,
      "season_id": "22026",
      "steals": 1,
      "team_id": 1610612743,
      "team_name": "Denver Nuggets",
      "team_tricode": "DEN",
      "three_point_pct": 0,
      "three_pointers_attempted": 1,
      "three_pointers_made": 0,
      "turnovers": 0,
      "win_loss": "W"
    }
  ],
  "season": "2026-27",
  "season_type": "Regular Season",
  "source_url": "https://stats.nba.com/stats/leaguegamelog?Counter=1000&DateFrom=&DateTo=&Direction=DESC&ISTRound=&LeagueID=00&PlayerOrTeam=P&Season=2026-27&SeasonType=Regula...",
  "team": null,
  "total_count": 10505
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of player box-score records returned in the current page. |
| `next_offset` | The offset value to pass into the next request to fetch the subsequent page of records. |
| `total_count` | The total number of player box-score records available matching the requested filters across the full season. |
| `rows[].player_id` | The unique numerical identifier assigned to the player by NBA.com. |
| `rows[].game_id` | The 10-digit numerical string identifying the specific game. |
| `rows[].game_date` | The date the game was played, formatted as YYYY-MM-DD. |
| `rows[].matchup` | The game matchup text displaying team tricodes and whether the game was home (vs.) or away (@). |
| `rows[].field_goal_pct` | The player's overall field goal percentage in the game as a decimal between 0 and 1, or null if no shots were attempted. |
| `rows[].fantasy_points` | The total fantasy points accumulated by the player during the game according to standard NBA scoring rules. |
| `rows[].plus_minus` | The team's net point differential while the player was on the court. |

### Notes

- Results are paginated using `limit` (between 1 and 500, default 100) and `offset`, incremented via `next_offset`.
- Dates must be provided in YYYY-MM-DD format using `date_from` and `date_to`, while seasons require the YYYY-YY format (such as '2026-27').
- To retrieve the complete box score for a single game rather than multi-game player logs, use [nba/get-game-box-score](get-game-box-score.md).
- To retrieve the full game history dedicated to a single player, use [nba/get-player-game-log](get-player-game-log.md).
- Data comes from NBA.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nba/list-player-box-scores.json`](../../../catalog/models/nba/list-player-box-scores.json) · Store page: https://www.sandbase.ai/model/nba/list-player-box-scores
