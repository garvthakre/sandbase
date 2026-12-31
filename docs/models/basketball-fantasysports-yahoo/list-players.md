# Yahoo Fantasy Basketball Player Stats API: pricing, parameters and code examples

`basketball-fantasysports-yahoo/list-players` · data API · Yahoo Fantasy Basketball · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yahoo-fantasy-basketball.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=basketball-fantasysports-yahoo%2Flist-players#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse or rank players by 9-category stats in a public league.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=basketball-fantasysports-yahoo%2Flist-players#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=basketball-fantasysports-yahoo%2Flist-players#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "basketball-fantasysports-yahoo/list-players", "league_id": "10000"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('basketball-fantasysports-yahoo/list-players', {'league_id': '10000'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("basketball-fantasysports-yahoo/list-players", {
  "league_id": "10000"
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
	result, err := c.Run(ctx, "basketball-fantasysports-yahoo/list-players", sandbase.Params{
		"league_id": "10000",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/basketball-fantasysports-yahoo/list-players` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sdir` | string |  | Sort direction as the site encodes it (sdir).  |
| `sort` | string |  | Sort column as the site encodes it: OR (pre-season rank), AR (current rank), R_PO (% rostered), MPG, NAME, 0 (games played) or a stat id (5 FG%, 8 FT%, 10 3PTM, 12 PTS, 15 REB, 16 AST, 17 ST, 18 BLK, 19 TO; 4/3…  |
| `offset` | number |  | Row offset; the page serves 25 rows. Use next_offset from the previous page.  |
| `status` | string |  | Availability in this league: ALL, A (available), FA (free agents), W (waivers), T (taken), K (keepers), STATE_IL (available, IL eligible). Watch list (WL) needs a login and is not supported.  |
| `nba_team` | string |  | NBA team filter code from the page's team dropdown (ET_2 = Boston, ET_13 = LA Lakers). Pattern: ^ET_[0-9]{1,2}$.  |
| `position` | string |  | Position filter: P (all players), PG, SG, G, SF, PF, F, C, Util.  |
| `league_id` | string |  | Public league id, the number after /nba/ in a league URL (e.g. 10000). Pattern: ^[0-9]{1,9}$.  |
| `league_url` | string |  | A league page URL; the league id is taken from its /nba/{league_id} segment. Alternative to league_id. Pattern: ^https?://(www\.)?basketball\.fantasysports\.yahoo\.com/nba/[0-9]{1,9}(/.*)?$.  |
| `stat_period` | string |  | Stat window code from the page's dropdown. Projected: S_PS7, S_PS14, S_PSR (remaining games). Totals: S_L (today), S_L7, S_L14, S_L30, S_S_{season}. Averages: S_AL7, S_AL14, S_AL30, S_AS_{season}. Standard deviation:…  |
| `fantasy_team_id` | string |  | Fantasy team id in this league (fteam filter). Pattern: ^[0-9]{1,3}$.  |

## Details

This API returns a paginated list of 25 players from a public Yahoo Fantasy Basketball league along with their 9-category statistics, current fantasy ownership, and league ranks. It requires either a public league ID or league URL, and accepts optional filters for position, NBA team, fantasy team, availability status, stat time window, and sort order.

### Use cases

- Identify top-performing available free agents and waiver wire targets using recent 7-day or 14-day statistical averages.
- Evaluate league-wide 9-category production across specific position designations such as point guards or centers.
- Compare pre-season rankings against current league performance ranks to identify overperforming and underperforming players.
- Inspect fantasy roster status, ownership percentages, and active injury designations across all players in a league.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/basketball-fantasysports-yahoo/list-players" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": "10000"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fantasy_team_id` | string | No | Fantasy team id in this league (fteam filter). Pattern: ^[0-9]{1,3}$. |
| `league_id` | string | No | Public league id, the number after /nba/ in a league URL (e.g. 10000). Pattern: ^[0-9]{1,9}$. |
| `league_url` | string | No | A league page URL; the league id is taken from its /nba/{league_id} segment. Alternative to league_id. Pattern: ^https?://(www\.)?basketball\.fantasysports\.yahoo\.com/nba/[0-9]{1,9}(/.*)?$. |
| `nba_team` | string | No | NBA team filter code from the page's team dropdown (ET_2 = Boston, ET_13 = LA Lakers). Pattern: ^ET_[0-9]{1,2}$. |
| `offset` | number | No | Row offset; the page serves 25 rows. Use next_offset from the previous page. |
| `position` | string | No | Position filter: P (all players), PG, SG, G, SF, PF, F, C, Util. |
| `sdir` | string | No | Sort direction as the site encodes it (sdir). |
| `sort` | string | No | Sort column as the site encodes it: OR (pre-season rank), AR (current rank), R_PO (% rostered), MPG, NAME, 0 (games played) or a stat id (5 FG%, 8 FT%, 10 3PTM, 12 PTS, 15 REB, 16 AST, 17 ST, 18 BLK, 19 TO; 4/3 FGM/FGA, 7/6 FTM/FTA). Must be one of the page's column sort keys (see columns[].sort_key). Pattern: ^([A-Z][A-Z0-9_]{0,11}/[0-9]{1,7})$. |
| `stat_period` | string | No | Stat window code from the page's dropdown. Projected: S_PS7, S_PS14, S_PSR (remaining games). Totals: S_L (today), S_L7, S_L14, S_L30, S_S_{season}. Averages: S_AL7, S_AL14, S_AL30, S_AS_{season}. Standard deviation: S_SDL7, S_SDL14, S_SDL30, S_SD_{season}. {season} is the starting year (2025 = 2025-26). Omitted: the page's default (reported in stat_period). Pattern: ^S_(PS7/PS14/PSR/L/L7/L14/L30/S_[0-9]{4}/AL7/AL14/AL30/AS_[0-9]{4}/SDL7/SDL14/SDL30/SD_[0-9]{4})$. |
| `status` | string | No | Availability in this league: ALL, A (available), FA (free agents), W (waivers), T (taken), K (keepers), STATE_IL (available, IL eligible). Watch list (WL) needs a login and is not supported. |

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
      "sort_key": "0",
      "title": "Games Played"
    }
  ],
  "count": 25,
  "fantasy_team": null,
  "league_id": "10000",
  "league_type": "public",
  "nba_team": null,
  "next_offset": 25,
  "observed_at_ms": 1798478300059,
  "offset": 0,
  "players": [
    {
      "categories": {
        "assists": 2.9,
        "blocks": 3.6,
        "fg_pct": 0.522,
        "fgm_fga": "11.4/21.8",
        "ft_pct": 0.799,
        "ftm_fta": "7.0/8.8",
        "points": 31.9,
        "rebounds": 12.7,
        "steals": 1.4,
        "threes_made": 2.1,
        "turnovers": 2.3
      },
      "current_rank": 1,
      "fantasy_points": null,
      "game_status": null,
      "games_played": 30,
      "injury_status": "Q",
      "injury_status_title": "Questionable",
      "minutes": "31:52",
      "name": "Victor Wembanyama",
      "nba_team_abbr": "SAS",
      "news_url": "https://sports.yahoo.com/nba/players/10094/news",
      "opponent": null,
      "owner_team_id": "4",
      "percent_rostered": 100,
      "player_id": "10094",
      "positions": "C",
      "preseason_rank": 1,
      "profile_url": "https://sports.yahoo.com/nba/players/10094",
      "roster_status": "--- Fuel ---",
      "values": [
        "30"
      ]
    }
  ],
  "position": "P",
  "scoring_context": "Ranks, availability and ownership are specific to this league's scoring and roster settings; the league's own category or points rules are not part of this r...",
  "scoring_type": "head",
  "sdir": "1",
  "sort": "OR",
  "source_url": "https://basketball.fantasysports.yahoo.com/nba/10000/players?status=ALL&pos=P&eteam=ALL&fteam=NONE&cut_type=33&myteam=0&sort=OR&sdir=1&count=0",
  "stat_categories": [
    {
      "abbr": "FGM/A",
      "display_only": true,
      "key": "fgm_fga",
      "name": "Field Goals Made / Field Goals Attempted",
      "stat_id": "9004003"
    }
  ],
  "stat_period": {
    "code": "S_AS_2026",
    "group": "Average Stats",
    "kind": "average",
    "label": "Season (avg)"
  },
  "stat_periods": [
    {
      "code": "S_PS7",
      "group": "Projected Stats",
      "label": "Next 7 Days (proj)"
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
| `players[].player_id` | Yahoo unique player identifier as a string. |
| `players[].name` | Full name of the NBA player. |
| `players[].positions` | Comma-separated list of eligible fantasy basketball positions for the player (e.g., 'PG,SG'). |
| `players[].categories` | Object containing standard 9-category statistics for the selected time window, including counting stats, shooting percentages, and make/attempt ratios. |
| `players[].minutes` | Playing time formatted as minutes and seconds ('MM:SS'). |
| `players[].current_rank` | Integer rank of the player based on the league's scoring system for the selected stat period. |
| `players[].percent_rostered` | Percentage of all Yahoo fantasy leagues where the player is currently rostered, from 0 to 100. |
| `players[].owner_team_id` | Fantasy team ID of the roster owning the player in this league, or null if the player is unowned. |
| `next_offset` | Offset index to pass into the next request to fetch the following page of 25 players. |

### Notes

- Results are returned in pages of 25 rows; use the value from next_offset as the offset parameter to page through the roster pool.
- Requests must supply either league_id or league_url pointing to a public Yahoo Fantasy Basketball league.
- Statistical categories in players[].categories update based on the stat_period code provided (such as S_AL14 for last 14 days average or S_PS7 for next 7 days projected).
- To analyze player performance across custom historical rank windows rather than the live player list, use [basketball-fantasysports-yahoo/player-rankings](player-rankings.md).
- Data comes from Yahoo Fantasy Basketball and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/basketball-fantasysports-yahoo/list-players.json`](../../../catalog/models/basketball-fantasysports-yahoo/list-players.json) · Store page: https://www.sandbase.ai/model/basketball-fantasysports-yahoo/list-players
