# Yahoo Fantasy Football List Players API: pricing, parameters and code examples

`football-fantasysports-yahoo/list-players` · data API · Yahoo Fantasy Football · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yahoo-fantasy-football.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=football-fantasysports-yahoo%2Flist-players#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse or rank players by projected or actual fantasy points in a public league.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=football-fantasysports-yahoo%2Flist-players#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=football-fantasysports-yahoo%2Flist-players#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "football-fantasysports-yahoo/list-players", "league_id": "2820", "position": "RB", "stat_period": "S_S_2026", "status": "ALL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('football-fantasysports-yahoo/list-players', {'league_id': '2820', 'position': 'RB', 'stat_period': 'S_S_2026', 'status': 'ALL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("football-fantasysports-yahoo/list-players", {
  "league_id": "2820",
  "position": "RB",
  "stat_period": "S_S_2026",
  "status": "ALL"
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
	result, err := c.Run(ctx, "football-fantasysports-yahoo/list-players", sandbase.Params{
		"league_id": "2820",
		"position": "RB",
		"stat_period": "S_S_2026",
		"status": "ALL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/football-fantasysports-yahoo/list-players` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sdir` | string |  | Sort direction as the site encodes it (sdir).  |
| `sort` | string |  | Sort key as the site encodes it: AR (actual rank), PTS (fantasy points), NAME, PR (projected rank)... Pattern: ^[A-Z0-9_]{1,12}$.  |
| `offset` | number |  | Row offset; the page serves 25 rows. Use next_offset from the previous page.  |
| `status` | string |  | Availability in this league: ALL, A (available), FA (free agents), W (waivers), T (taken), K (keepers), STATE_IR (available, IR eligible). Watch list (WL) needs a login and is not supported.  |
| `nfl_team` | string |  | NFL team filter code from the page's team dropdown (ET_2 = Buffalo). Pattern: ^ET_[0-9]{1,2}$.  |
| `position` | string |  | Position tab: O (all offense), QB, WR, RB, TE, K, DEF... as the league's player list offers. Pattern: ^[A-Z][A-Z/]{0,5}$.  |
| `league_id` | string |  | Public league id, the number after /f1/ in a league URL (e.g. 2820). Pattern: ^[0-9]{1,9}$.  |
| `league_url` | string |  | A league page URL; the league id is taken from its /f1/{league_id} segment. Alternative to league_id. Pattern: ^https?://(www\.)?football\.fantasysports\.yahoo\.com/f1/[0-9]{1,9}(/.*)?$.  |
| `stat_period` | string |  | Stat period code from the page's dropdown. Projected: S_PW_{week}, S_PN4W, S_PS_{season}, S_PSR_{season}. Actual: S_W_{week}, S_S_{season}, S_AS_{season}. Omitted: the page's default (reported in stat_period). Pattern:…  |
| `fantasy_team_id` | string |  | Fantasy team id in this league (fteam filter). Pattern: ^[0-9]{1,3}$.  |

## Details

Returns a single page of 25 players from a public Yahoo Fantasy Football league, reflecting that league's specific scoring rules, player ownership, and availability. It requires either a numeric league ID or a league URL, with optional parameters to filter by position, NFL team, roster status, and stat period.

### Use cases

- List top available free agents or waiver claims filtered by position in a specific league.
- Compare projected weekly fantasy points across players under custom league scoring.
- Track player roster percentages and owner assignments within a public league.
- Inspect season-to-date fantasy points and actual rank tables for specific positions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/football-fantasysports-yahoo/list-players" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": "2820", "position": "RB", "stat_period": "S_S_2026", "status": "ALL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fantasy_team_id` | string | No | Fantasy team id in this league (fteam filter). Pattern: ^[0-9]{1,3}$. |
| `league_id` | string | No | Public league id, the number after /f1/ in a league URL (e.g. 2820). Pattern: ^[0-9]{1,9}$. |
| `league_url` | string | No | A league page URL; the league id is taken from its /f1/{league_id} segment. Alternative to league_id. Pattern: ^https?://(www\.)?football\.fantasysports\.yahoo\.com/f1/[0-9]{1,9}(/.*)?$. |
| `nfl_team` | string | No | NFL team filter code from the page's team dropdown (ET_2 = Buffalo). Pattern: ^ET_[0-9]{1,2}$. |
| `offset` | number | No | Row offset; the page serves 25 rows. Use next_offset from the previous page. |
| `position` | string | No | Position tab: O (all offense), QB, WR, RB, TE, K, DEF... as the league's player list offers. Pattern: ^[A-Z][A-Z/]{0,5}$. |
| `sdir` | string | No | Sort direction as the site encodes it (sdir). |
| `sort` | string | No | Sort key as the site encodes it: AR (actual rank), PTS (fantasy points), NAME, PR (projected rank)... Pattern: ^[A-Z0-9_]{1,12}$. |
| `stat_period` | string | No | Stat period code from the page's dropdown. Projected: S_PW_{week}, S_PN4W, S_PS_{season}, S_PSR_{season}. Actual: S_W_{week}, S_S_{season}, S_AS_{season}. Omitted: the page's default (reported in stat_period). Pattern: ^S_(PW_[0-9]{1,2}/PN4W/PS_[0-9]{4}/PSR_[0-9]{4}/W_[0-9]{1,2}/S_[0-9]{4}/AS_[0-9]{4})$. |
| `status` | string | No | Availability in this league: ALL, A (available), FA (free agents), W (waivers), T (taken), K (keepers), STATE_IR (available, IR eligible). Watch list (WL) needs a login and is not supported. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Rotowire",
  "columns": [
    {
      "group": null,
      "index": 0,
      "label": "GP",
      "title": "Games Played"
    }
  ],
  "count": 25,
  "fantasy_team": null,
  "league_id": "2820",
  "league_type": "public",
  "next_offset": 25,
  "nfl_team": null,
  "observed_at_ms": 1798478496165,
  "offset": 0,
  "players": [
    {
      "actual_rank": 2,
      "bye_week": 6,
      "fantasy_points": 354.1,
      "game_status": "Mon 8:15 pm vs NYG",
      "games_played": 13,
      "injury_status": null,
      "injury_status_title": null,
      "name": "Jahmyr Gibbs",
      "news_url": "https://sports.yahoo.com/nfl/players/40059/news",
      "nfl_team_abbr": "Det",
      "opponent": "NYG",
      "owner_team_id": "8",
      "percent_rostered": 100,
      "player_id": "40059",
      "positions": "RB",
      "preseason_rank": 1,
      "profile_url": "https://sports.yahoo.com/nfl/players/40059",
      "roster_status": "Jenny",
      "values": [
        "13"
      ]
    }
  ],
  "position": "RB",
  "scoring_context": "Fantasy points, availability and ownership are specific to this league's scoring and roster settings; the scoring rules themselves are not part of this result.",
  "scoring_type": "head",
  "sdir": "1",
  "sort": "AR",
  "source_url": "https://football.fantasysports.yahoo.com/f1/2820/players?status=ALL&pos=RB&eteam=ALL&fteam=NONE&cut_type=9&stat1=S_S_2026&myteam=0&sort=AR&sdir=1&count=0",
  "stat_period": {
    "code": "S_S_2026",
    "group": "Season Stats",
    "kind": "actual",
    "label": "Season (total)"
  },
  "stat_periods": [
    {
      "code": "S_PW_16",
      "group": "Projected Stats",
      "label": "Week 16 (proj)"
    }
  ],
  "status": {
    "code": "ALL",
    "label": "All Players"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of player records returned in the current page. |
| `next_offset` | Row offset to supply in subsequent requests to fetch the next batch of 25 players. |
| `columns[].title` | Human-readable label for a statistic column displayed in the player table. |
| `players[].player_id` | Unique alphanumeric Yahoo identifier for the player. |
| `players[].name` | Full name of the NFL player. |
| `players[].fantasy_points` | Calculated fantasy points scored or projected for the selected stat period under this league's rules. |
| `players[].actual_rank` | Current performance rank of the player based on fantasy points accumulated. |
| `players[].percent_rostered` | Percentage of leagues across Yahoo where this player is rostered, as an integer from 0 to 100. |
| `players[].roster_status` | Ownership state in the league, displaying either the fantasy team name or roster assignment. |
| `stat_period.code` | Identifier code representing the active stat time window, such as S_S_2026 for full season actuals. |

### Notes

- Results paginate in fixed blocks of 25; use the `next_offset` value as the `offset` parameter to retrieve the next page.
- Provide `stat_period` explicitly using Yahoo codes like `S_PW_{week}` for projected points or `S_S_{season}` for actual totals to avoid defaulting to standard page views.
- The watch list filter (`WL`) requires user authentication and is not supported on this endpoint.
- For dedicated rank range queries rather than player list views, use the [football-fantasysports-yahoo/player-rankings](player-rankings.md) API.
- Data comes from Yahoo Fantasy Football and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/football-fantasysports-yahoo/list-players.json`](../../../catalog/models/football-fantasysports-yahoo/list-players.json) · Store page: https://www.sandbase.ai/model/football-fantasysports-yahoo/list-players
