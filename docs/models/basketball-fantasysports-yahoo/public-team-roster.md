# Yahoo Fantasy Basketball Public Team Roster API: pricing, parameters and code examples

`basketball-fantasysports-yahoo/public-team-roster` · data API · Yahoo Fantasy Basketball · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yahoo-fantasy-basketball.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=basketball-fantasysports-yahoo%2Fpublic-team-roster#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull lineup slots, player injury statuses, and category stats for Yahoo Fantasy Basketball teams using a league ID, team ID, and date or week number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=basketball-fantasysports-yahoo%2Fpublic-team-roster#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=basketball-fantasysports-yahoo%2Fpublic-team-roster#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "basketball-fantasysports-yahoo/public-team-roster", "league_id": "10000", "team_id": "1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('basketball-fantasysports-yahoo/public-team-roster', {'league_id': '10000', 'team_id': '1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("basketball-fantasysports-yahoo/public-team-roster", {
  "league_id": "10000",
  "team_id": "1"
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
	result, err := c.Run(ctx, "basketball-fantasysports-yahoo/public-team-roster", sandbase.Params{
		"league_id": "10000",
		"team_id": "1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/basketball-fantasysports-yahoo/public-team-roster` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Roster date YYYY-MM-DD (NBA rosters change daily). Omitted (and no week): the league's current date. Pattern: ^20[0-9]{2}-(0[1-9]\|1[0-2])-(0[1-9]\|[12][0-9]\|3[01])$.  |
| `week` | number |  | Fantasy week; the API answers with the first date of that week. Alternative to date.  |
| `team_id` | string |  | Team id inside the league (1..num_teams). Pattern: ^[0-9]{1,3}$.  |
| `team_url` | string |  | A team page URL /nba/{league_id}/{team_id}; alternative to league_id + team_id. Pattern: ^https?://(www\.)?basketball\.fantasysports\.yahoo\.com/nba/[0-9]{1,9}/[0-9]{1,3}(/.*)?$.  |
| `league_id` | string |  | Public league id, the number after /nba/ in a league URL (e.g. 10000). Pattern: ^[0-9]{1,9}$.  |
| `include_stats` | boolean |  | Also return each player's raw stat lines (stat_id/value pairs for the league's categories) for the window; the 9-category values are always included.  |

## Details

This API retrieves the daily roster and lineup slot assignments for a team in a public Yahoo Fantasy Basketball league. It accepts a league ID and team ID combination (or team URL) alongside an optional calendar date or fantasy week number. The response contains player identity details, injury statuses, active lineup slots, and standard category performance values for the specified window.

### Use cases

- Verify which lineup slots a fantasy team's players are assigned to on a specific calendar date.
- Track active injuries, injury notes, and playing statuses across an opponent's roster.
- Extract 9-category production values and fantasy point totals for an active roster over a given day or week.
- Inspect roster depth and eligible player positions to evaluate potential trade offers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/basketball-fantasysports-yahoo/public-team-roster" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": "10000", "team_id": "1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Roster date YYYY-MM-DD (NBA rosters change daily). Omitted (and no week): the league's current date. Pattern: ^20[0-9]{2}-(0[1-9]/1[0-2])-(0[1-9]/[12][0-9]/3[01])$. |
| `include_stats` | boolean | No | Also return each player's raw stat lines (stat_id/value pairs for the league's categories) for the window; the 9-category values are always included. |
| `league_id` | string | No | Public league id, the number after /nba/ in a league URL (e.g. 10000). Pattern: ^[0-9]{1,9}$. |
| `team_id` | string | No | Team id inside the league (1..num_teams). Pattern: ^[0-9]{1,3}$. |
| `team_url` | string | No | A team page URL /nba/{league_id}/{team_id}; alternative to league_id + team_id. Pattern: ^https?://(www\.)?basketball\.fantasysports\.yahoo\.com/nba/[0-9]{1,9}/[0-9]{1,3}(/.*)?$. |
| `week` | number | No | Fantasy week; the API answers with the first date of that week. Alternative to date. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 13,
  "game_key": "478",
  "observed_at_ms": 1798478307293,
  "roster": {
    "coverage_type": "date",
    "date": "2026-12-28",
    "is_prescoring": false,
    "players": [
      {
        "categories": {
          "assists": null,
          "blocks": null,
          "fg_pct": null,
          "fgm_fga": null,
          "ft_pct": null,
          "ftm_fta": null,
          "points": null,
          "rebounds": null,
          "steals": null,
          "threes_made": null,
          "turnovers": null
        },
        "display_position": "PG",
        "eligible_positions": [
          "PG"
        ],
        "fantasy_points": null,
        "first_name": "De'Aaron",
        "has_player_notes": null,
        "headshot_url": "https://s.yimg.com/iu/api/res/1.2/G8qokE8GnMXdwYAm1NZv2w--~C/YXBwaWQ9eXNwb3J0cztjaD0yMzM2O2NyPTE7Y3c9MTc5MDtkeD04NTc7ZHk9MDtmaT11bGNyb3A7aD02MDtxPTEwMDt3PTQ2...",
        "injury_note": "Hamstring",
        "is_flex": false,
        "is_undroppable": false,
        "last_name": "Fox",
        "name": "De'Aaron Fox",
        "nba_team_abbr": "SAS",
        "nba_team_key": "nba.t.24",
        "nba_team_name": "San Antonio Spurs",
        "news_url": "https://sports.yahoo.com/nba/players/5767/news",
        "player_id": "5767",
        "player_key": "478.p.5767",
        "points_coverage": null,
        "position_type": "P",
        "primary_position": "PG",
        "profile_url": "https://sports.yahoo.com/nba/players/5767",
        "selected_position": "PG",
        "stats": [],
        "stats_coverage": {
          "coverage_type": "date",
          "date": "2026-12-28",
          "season": null,
          "week": null
        },
        "status": "O",
        "status_full": "Out (short-term injury)",
        "uniform_number": "4"
      }
    ],
    "week": null
  },
  "scoring_context": "Ranks, availability and ownership are specific to this league's scoring and roster settings; the league's own category or points rules are not part of this r...",
  "season": "2026",
  "source_url": "https://pub-api-ro.fantasysports.yahoo.com/fantasy/v2/team/478.l.10000.t.1/roster/players/stats?format=json",
  "stat_categories": [
    {
      "abbr": "FGM/A",
      "display_only": true,
      "key": "fgm_fga",
      "name": "Field Goals Made / Field Goals Attempted",
      "stat_id": "9004003"
    }
  ],
  "team": {
    "draft_grade": null,
    "draft_position": 4,
    "league_id": "10000",
    "league_scoring_type": "head",
    "logo_url": "https://s.yimg.com/ep/cx/blendr/v2/image-fire-png_1721175557050.png",
    "name": "Lawrence's Wonderful Team",
    "number_of_moves": 3,
    "number_of_trades": 0,
    "team_id": "1",
    "team_key": "478.l.10000.t.1",
    "url": "https://basketball.fantasysports.yahoo.com/nba/10000/1",
    "waiver_priority": 6
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `roster.date` | The calendar date corresponding to the roster snapshot in YYYY-MM-DD format. |
| `roster.players[].player_id` | The unique Yahoo player identification number as a string. |
| `roster.players[].selected_position` | The active roster slot the player was assigned to for this date, such as PG, SG, or G. |
| `roster.players[].status` | Short code indicating the player's injury or roster status, such as 'O' for out. |
| `roster.players[].categories` | An object containing the player's standard fantasy basketball stat category totals for the specified date window. |
| `roster.players[].eligible_positions[]` | List of all lineup positions for which the player is eligible in this league. |
| `team.team_key` | The full composite identifier for the team formatted as {game_key}.l.{league_id}.t.{team_id}. |
| `stat_categories[].stat_id` | The numeric ID corresponding to a tracked scoring category in the league's configuration. |

### Notes

- Specify either 'date' (YYYY-MM-DD) or 'week', but not both; omitting both defaults to the league's current active date.
- Teams can be targeted using either 'league_id' and 'team_id' or by supplying a direct team page URL via 'team_url'.
- Private leagues are not accessible through this endpoint and will return an 'upstream_blocked' error.
- To look up broader league availability and free agents, consult [basketball-fantasysports-yahoo/list-players](list-players.md) or search for specific targets via [basketball-fantasysports-yahoo/search-players](search-players.md).
- Data comes from Yahoo Fantasy Basketball and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/basketball-fantasysports-yahoo/public-team-roster.json`](../../../catalog/models/basketball-fantasysports-yahoo/public-team-roster.json) · Store page: https://www.sandbase.ai/model/basketball-fantasysports-yahoo/public-team-roster
