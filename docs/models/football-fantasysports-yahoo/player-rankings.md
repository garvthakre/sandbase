# Yahoo Fantasy Football Player Rankings API: pricing, parameters and code examples

`football-fantasysports-yahoo/player-rankings` · data API · Yahoo Fantasy Football · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yahoo-fantasy-football.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=football-fantasysports-yahoo%2Fplayer-rankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare players by Yahoo's projected vs actual rank windows in a public league.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=football-fantasysports-yahoo%2Fplayer-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=football-fantasysports-yahoo%2Fplayer-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "football-fantasysports-yahoo/player-rankings", "league_id": "2820"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('football-fantasysports-yahoo/player-rankings', {'league_id': '2820'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("football-fantasysports-yahoo/player-rankings", {
  "league_id": "2820"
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
	result, err := c.Run(ctx, "football-fantasysports-yahoo/player-rankings", sandbase.Params{
		"league_id": "2820",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/football-fantasysports-yahoo/player-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sdir` | string |  | Sort direction as the site encodes it (sdir).  |
| `sort` | string |  | Rank column to sort by: PR_W / PR_N4W / PR_S projected (this week / next 4 weeks / season), AR_LW / AR_L4W / AR_S actual (last week / last 4 weeks / season).  |
| `offset` | number |  | Row offset; the page serves 25 rows. Use next_offset from the previous page.  |
| `status` | string |  | Availability in this league: ALL, A (available), FA (free agents), W (waivers), T (taken), K (keepers), STATE_IR (available, IR eligible). Watch list (WL) needs a login and is not supported.  |
| `nfl_team` | string |  | NFL team filter code from the page's team dropdown (ET_2 = Buffalo). Pattern: ^ET_[0-9]{1,2}$.  |
| `position` | string |  | Position tab: O (all offense), QB, WR, RB, TE, K, DEF... as the league's player list offers. Pattern: ^[A-Z][A-Z/]{0,5}$.  |
| `league_id` | string |  | Public league id, the number after /f1/ in a league URL (e.g. 2820). Pattern: ^[0-9]{1,9}$.  |
| `league_url` | string |  | A league page URL; the league id is taken from its /f1/{league_id} segment. Alternative to league_id. Pattern: ^https?://(www\.)?football\.fantasysports\.yahoo\.com/f1/[0-9]{1,9}(/.*)?$.  |
| `fantasy_team_id` | string |  | Fantasy team id in this league (fteam filter). Pattern: ^[0-9]{1,3}$.  |

## Details

This API returns a list of 25 NFL players with their league-specific actual and projected fantasy rank windows from a public Yahoo Fantasy Football league. It provides actual ranks for last week, the last four weeks, and the full season, alongside projected ranks for this week, the next four weeks, and the full season. Requests require either a league ID or league URL, with optional filters for position, availability status, NFL team, and custom rank sorting.

### Use cases

- Identify buy-low trade targets by comparing high projected season rankings against lower actual season rankings.
- Find available free-agent streaming options by filtering for unowned players and sorting by this week's projected rank.
- Assess player momentum leading into matchups by analyzing actual ranking trends over the last four weeks versus the full season.
- Evaluate roster depth across specific positions by filtering to offensive or defensive positional groups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/football-fantasysports-yahoo/player-rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": "2820"}'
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
| `sort` | string | No | Rank column to sort by: PR_W / PR_N4W / PR_S projected (this week / next 4 weeks / season), AR_LW / AR_L4W / AR_S actual (last week / last 4 weeks / season). |
| `status` | string | No | Availability in this league: ALL, A (available), FA (free agents), W (waivers), T (taken), K (keepers), STATE_IR (available, IR eligible). Watch list (WL) needs a login and is not supported. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Rotowire",
  "count": 25,
  "fantasy_team": null,
  "league_id": "2820",
  "league_type": "public",
  "next_offset": 25,
  "nfl_team": null,
  "observed_at_ms": 1798478502473,
  "offset": 0,
  "players": [
    {
      "actual": {
        "last_4_weeks": 1,
        "last_week": 1,
        "season": 1
      },
      "game_status": "Final W 24-20 @ Den",
      "injury_status": null,
      "injury_status_title": null,
      "name": "Josh Allen",
      "news_url": "https://sports.yahoo.com/nfl/players/30977/news",
      "nfl_team_abbr": "Buf",
      "opponent": "Den",
      "owner_team_id": "6",
      "player_id": "30977",
      "positions": "QB",
      "profile_url": "https://sports.yahoo.com/nfl/players/30977",
      "projected": {
        "next_4_weeks": 2,
        "season": 2,
        "this_week": 3
      },
      "roster_status": "Camden's Commanders"
    }
  ],
  "position": "O",
  "rank_windows": {
    "actual": [
      "Last Week"
    ],
    "projected": [
      "This Week"
    ]
  },
  "scoring_context": "Fantasy points, availability and ownership are specific to this league's scoring and roster settings; the scoring rules themselves are not part of this result.",
  "scoring_type": "head",
  "sdir": "1",
  "sort": "AR_S",
  "source_url": "https://football.fantasysports.yahoo.com/f1/2820/players?status=ALL&pos=O&eteam=ALL&fteam=NONE&cut_type=9&stat1=K_K&myteam=0&sort=AR_S&sdir=1&count=0",
  "status": {
    "code": "ALL",
    "label": "All Players"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `players[].player_id` | Yahoo's numeric identifier for the NFL player as a string. |
| `players[].name` | Full display name of the player. |
| `players[].positions` | Eligible fantasy position abbreviations for the player, such as QB or RB. |
| `players[].actual.season` | The player's actual performance rank across the entire fantasy season to date based on this league's scoring settings. |
| `players[].actual.last_4_weeks` | The player's actual performance rank over the previous four weeks. |
| `players[].projected.this_week` | The player's projected rank for the current fantasy week. |
| `players[].projected.next_4_weeks` | The player's projected rank over the upcoming four-week period. |
| `players[].owner_team_id` | Numeric ID of the fantasy team in this league that rosters the player, or null if unowned. |
| `players[].roster_status` | Current ownership status, showing the fantasy team name or free agency label. |
| `next_offset` | Integer offset to supply in subsequent requests to retrieve the next 25 players. |

### Notes

- Pagination delivers 25 rows per request; supply the returned `next_offset` value into the `offset` parameter to fetch subsequent pages.
- Sorting is controlled via the `sort` parameter, which accepts projected windows (`PR_W`, `PR_N4W`, `PR_S`) and actual windows (`AR_LW`, `AR_L4W`, `AR_S`).
- Watch list status (`status: "WL"`) requires private user authentication and is not supported by this endpoint.
- For standard statistical totals rather than ordinal ranking windows, see the [football-fantasysports-yahoo/list-players](list-players.md) API.
- Data comes from Yahoo Fantasy Football and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/football-fantasysports-yahoo/player-rankings.json`](../../../catalog/models/football-fantasysports-yahoo/player-rankings.json) · Store page: https://www.sandbase.ai/model/football-fantasysports-yahoo/player-rankings
