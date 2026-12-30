# Yahoo Fantasy Football Public Team Roster API: pricing, parameters and code examples

`football-fantasysports-yahoo/public-team-roster` · data API · Yahoo Fantasy Football · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yahoo-fantasy-football.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=football-fantasysports-yahoo%2Fpublic-team-roster#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull weekly team rosters, player lineup positions, and fantasy points from public Yahoo leagues using a team URL or league ID, team ID, and week.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=football-fantasysports-yahoo%2Fpublic-team-roster#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=football-fantasysports-yahoo%2Fpublic-team-roster#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "football-fantasysports-yahoo/public-team-roster", "league_id": "2820", "team_id": "1", "week": 1}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('football-fantasysports-yahoo/public-team-roster', {'league_id': '2820', 'team_id': '1', 'week': 1})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("football-fantasysports-yahoo/public-team-roster", {
  "league_id": "2820",
  "team_id": "1",
  "week": 1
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
	result, err := c.Run(ctx, "football-fantasysports-yahoo/public-team-roster", sandbase.Params{
		"league_id": "2820",
		"team_id": "1",
		"week": 1,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/football-fantasysports-yahoo/public-team-roster` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | NFL week; omitted: the league's current week.  |
| `team_id` | string |  | Team id inside the league (1..num_teams). Pattern: ^[0-9]{1,3}$.  |
| `team_url` | string |  | A team page URL /f1/{league_id}/{team_id}; alternative to league_id + team_id. Pattern: ^https?://(www\.)?football\.fantasysports\.yahoo\.com/f1/[0-9]{1,9}/[0-9]{1,3}(/.*)?$.  |
| `league_id` | string |  | Public league id, the number after /f1/ in a league URL (e.g. 2820). Pattern: ^[0-9]{1,9}$.  |
| `include_stats` | boolean |  | Also return each player's raw stat lines (stat_id/value pairs) for the window; the fantasy points total is always included.  |

## Details

Returns a team roster for a single week from a public Yahoo Fantasy Football league. It provides player identities, assigned lineup positions, actual fantasy points scored under the league's rules, and optional raw stat lines. Requests require either a combination of `league_id` and `team_id` or a valid `team_url`.

### Use cases

- Audit which players were started or benched by a public fantasy team for a given NFL week.
- Calculate week-by-week actual point contributions per lineup slot for a public league team.
- Check the injury statuses and bye weeks across an opponent's current roster.
- Verify team-level metadata such as waiver priority, draft position, and total transaction moves.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/football-fantasysports-yahoo/public-team-roster" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": "2820", "team_id": "1", "week": 1}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_stats` | boolean | No | Also return each player's raw stat lines (stat_id/value pairs) for the window; the fantasy points total is always included. |
| `league_id` | string | No | Public league id, the number after /f1/ in a league URL (e.g. 2820). Pattern: ^[0-9]{1,9}$. |
| `team_id` | string | No | Team id inside the league (1..num_teams). Pattern: ^[0-9]{1,3}$. |
| `team_url` | string | No | A team page URL /f1/{league_id}/{team_id}; alternative to league_id + team_id. Pattern: ^https?://(www\.)?football\.fantasysports\.yahoo\.com/f1/[0-9]{1,9}/[0-9]{1,3}(/.*)?$. |
| `week` | number | No | NFL week; omitted: the league's current week. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 15,
  "game_key": "470",
  "observed_at_ms": 1798478504596,
  "roster": {
    "coverage_type": "week",
    "is_prescoring": false,
    "players": [
      {
        "bye_week": 11,
        "display_position": "QB",
        "eligible_positions": [
          "QB"
        ],
        "fantasy_points": 5.1,
        "first_name": "Matthew",
        "has_player_notes": true,
        "headshot_url": "https://s.yimg.com/iu/api/res/1.2/WB0VYA2W5C4vPf8BtjcFdg--~C/YXBwaWQ9eXNwb3J0cztjaD0yMzM2O2NyPTE7Y3c9MTc5MDtkeD04NTc7ZHk9MDtmaT11bGNyb3A7aD02MDtxPTEwMDt3PTQ2...",
        "injury_note": null,
        "is_flex": false,
        "is_undroppable": false,
        "last_name": "Stafford",
        "name": "Matthew Stafford",
        "news_url": "https://sports.yahoo.com/nfl/players/9265/news",
        "nfl_team_abbr": "LAR",
        "nfl_team_key": "nfl.t.14",
        "nfl_team_name": "Los Angeles Rams",
        "player_id": "9265",
        "player_key": "470.p.9265",
        "points_coverage": {
          "coverage_type": "week",
          "season": null,
          "week": 1
        },
        "position_type": "O",
        "primary_position": "QB",
        "profile_url": "https://sports.yahoo.com/nfl/players/9265",
        "selected_position": "QB",
        "stats": [],
        "status": null,
        "status_full": null,
        "uniform_number": "9"
      }
    ],
    "week": 1
  },
  "scoring_context": "Fantasy points, availability and ownership are specific to this league's scoring and roster settings; the scoring rules themselves are not part of this result.",
  "season": "2026",
  "source_url": "https://pub-api-ro.fantasysports.yahoo.com/fantasy/v2/team/470.l.2820.t.1/roster;week=1/players/stats?format=json",
  "team": {
    "draft_grade": "D-",
    "draft_position": 3,
    "league_id": "2820",
    "league_scoring_type": "head",
    "logo_url": "https://s.yimg.com/ep/cx/blendr/v2/image-spaceship-png_1721951810651.png",
    "name": "team 1 (bad)",
    "number_of_moves": 15,
    "number_of_trades": 0,
    "team_id": "1",
    "team_key": "470.l.2820.t.1",
    "url": "https://football.fantasysports.yahoo.com/f1/2820/1",
    "waiver_priority": 3
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of players listed on the roster. |
| `roster.week` | The NFL week number corresponding to the returned roster lineup and scoring. |
| `roster.players[].player_key` | Unique Yahoo identifier for the player combining the game key and player ID. |
| `roster.players[].selected_position` | The specific lineup slot assigned to the player for this week (e.g., 'QB', 'RB', or 'BN'). |
| `roster.players[].fantasy_points` | Total fantasy points accumulated by the player under the specific league's scoring system. |
| `roster.players[].status` | Injury or roster designation code (e.g., 'IR'), or null if active and healthy. |
| `roster.players[].stats` | Array of raw stat_id and value pairs for the week, populated when include_stats is true. |
| `team.team_key` | Composite Yahoo identifier for the team formatted as {game_key}.l.{league_id}.t.{team_id}. |
| `team.waiver_priority` | Current numerical waiver claim order position for the team. |
| `scoring_context` | Human-readable disclaimer indicating that points reflect league-specific scoring settings. |

### Notes

- Private leagues are not accessible and will return an upstream authorization error (`upstream_blocked`).
- Point projections are not provided by this endpoint; values reflect actual scored points.
- You can provide either a `team_url` or the pair of `league_id` and `team_id` to select the team.
- To retrieve broader player metadata and updates outside of a team roster, see [football-fantasysports-yahoo/player-news](player-news.md) or [football-fantasysports-yahoo/search-players](search-players.md).
- Data comes from Yahoo Fantasy Football and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/football-fantasysports-yahoo/public-team-roster.json`](../../../catalog/models/football-fantasysports-yahoo/public-team-roster.json) · Store page: https://www.sandbase.ai/model/football-fantasysports-yahoo/public-team-roster
