# Yahoo Fantasy Basketball Player Rankings API: pricing, parameters and code examples

`basketball-fantasysports-yahoo/player-rankings` · data API · Yahoo Fantasy Basketball · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yahoo-fantasy-basketball.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=basketball-fantasysports-yahoo%2Fplayer-rankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare players by Yahoo's pre-season and actual rank windows in a public league.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=basketball-fantasysports-yahoo%2Fplayer-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=basketball-fantasysports-yahoo%2Fplayer-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "basketball-fantasysports-yahoo/player-rankings", "league_id": "10000"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('basketball-fantasysports-yahoo/player-rankings', {'league_id': '10000'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("basketball-fantasysports-yahoo/player-rankings", {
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
	result, err := c.Run(ctx, "basketball-fantasysports-yahoo/player-rankings", sandbase.Params{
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

Same call via the path form: `POST /v1/api/basketball-fantasysports-yahoo/player-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sdir` | string |  | Sort direction as the site encodes it (sdir).  |
| `sort` | string |  | Rank column to sort by: OR pre-season; AR_S / AR_L30 / AR_L14 / AR_L7 actual rank on total stats (season / last 30 / 14 / 7 days); AR_AS / AR_AL30 / AR_AL14 / AR_AL7 the same windows on average stats.  |
| `offset` | number |  | Row offset; the page serves 25 rows. Use next_offset from the previous page.  |
| `status` | string |  | Availability in this league: ALL, A (available), FA (free agents), W (waivers), T (taken), K (keepers), STATE_IL (available, IL eligible). Watch list (WL) needs a login and is not supported.  |
| `nba_team` | string |  | NBA team filter code from the page's team dropdown (ET_2 = Boston, ET_13 = LA Lakers). Pattern: ^ET_[0-9]{1,2}$.  |
| `position` | string |  | Position filter: P (all players), PG, SG, G, SF, PF, F, C, Util.  |
| `league_id` | string |  | Public league id, the number after /nba/ in a league URL (e.g. 10000). Pattern: ^[0-9]{1,9}$.  |
| `league_url` | string |  | A league page URL; the league id is taken from its /nba/{league_id} segment. Alternative to league_id. Pattern: ^https?://(www\.)?basketball\.fantasysports\.yahoo\.com/nba/[0-9]{1,9}(/.*)?$.  |
| `fantasy_team_id` | string |  | Fantasy team id in this league (fteam filter). Pattern: ^[0-9]{1,3}$.  |

## Details

This API retrieves a 25-player page of rankings for a public Yahoo Fantasy Basketball league, comparing preseason ranks against actual performance across multiple time windows. Requests require either a numeric public league ID or a full league URL, with optional filters for positions, fantasy teams, NBA teams, and player availability. It returns separate total-stat and average-stat ranking breakdowns alongside ownership and roster status.

### Use cases

- Identify buy-low or sell-high targets by comparing a player's preseason rank against their 7-, 14-, and 30-day performance ranks.
- Filter for unowned free agents sorted by average rank over the last 14 days to pick up trending waiver wire talent.
- Audit player values based on a specific public league's unique scoring and roster configuration.
- Monitor active roster health and short-term trends for opposing fantasy teams within a league.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/basketball-fantasysports-yahoo/player-rankings" \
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
| `sort` | string | No | Rank column to sort by: OR pre-season; AR_S / AR_L30 / AR_L14 / AR_L7 actual rank on total stats (season / last 30 / 14 / 7 days); AR_AS / AR_AL30 / AR_AL14 / AR_AL7 the same windows on average stats. |
| `status` | string | No | Availability in this league: ALL, A (available), FA (free agents), W (waivers), T (taken), K (keepers), STATE_IL (available, IL eligible). Watch list (WL) needs a login and is not supported. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Rotowire",
  "count": 25,
  "fantasy_team": null,
  "league_id": "10000",
  "league_type": "public",
  "nba_team": null,
  "next_offset": 25,
  "observed_at_ms": 1798478305103,
  "offset": 0,
  "players": [
    {
      "actual": {
        "last_14_days": 3,
        "last_30_days": 1,
        "last_7_days": 97,
        "season": 1
      },
      "average": {
        "last_14_days": 3,
        "last_30_days": 1,
        "last_7_days": 18,
        "season": 1
      },
      "game_status": null,
      "injury_status": "Q",
      "injury_status_title": "Questionable",
      "name": "Victor Wembanyama",
      "nba_team_abbr": "SAS",
      "news_url": "https://sports.yahoo.com/nba/players/10094/news",
      "opponent": null,
      "owner_team_id": "4",
      "player_id": "10094",
      "positions": "C",
      "preseason_rank": 1,
      "profile_url": "https://sports.yahoo.com/nba/players/10094",
      "roster_status": "--- Fuel ---"
    }
  ],
  "position": "P",
  "rank_windows": {
    "actual": [
      "Season"
    ],
    "average": [
      "Season"
    ]
  },
  "scoring_context": "Ranks, availability and ownership are specific to this league's scoring and roster settings; the league's own category or points rules are not part of this r...",
  "scoring_type": "head",
  "sdir": "1",
  "sort": "AR_S",
  "source_url": "https://basketball.fantasysports.yahoo.com/nba/10000/players?status=ALL&pos=P&eteam=ALL&fteam=NONE&cut_type=33&stat1=K_K&myteam=0&sort=AR_S&sdir=1&count=0",
  "status": {
    "code": "ALL",
    "label": "All Players"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of player records returned in the current page. |
| `next_offset` | The offset value to pass into the next request to fetch the subsequent page of players. |
| `players[].player_id` | The unique Yahoo player identifier string. |
| `players[].preseason_rank` | The player's baseline rank entering the season based on pre-draft projections. |
| `players[].actual.season` | The player's overall rank for the entire season based on cumulative total statistics. |
| `players[].actual.last_14_days` | The player's rank calculated over the previous 14 calendar days using total stats. |
| `players[].average.season` | The player's rank across the full season based on per-game average stats. |
| `players[].injury_status` | The player's current short injury designation code, such as 'Q' for questionable, or null if healthy. |
| `players[].owner_team_id` | The league fantasy team ID that currently rosters the player, or null if unowned. |
| `scoring_type` | The scoring format of the public league, such as 'head' for head-to-head competition. |

### Notes

- Pagination is handled via 25-row steps using the `offset` parameter; set it to `next_offset` from the previous response to retrieve the next page.
- Target leagues by passing either `league_id` (a 1-to-9 digit string) or a full `league_url`; watch list (`WL`) status filtering is not supported for public leagues.
- Sort keys differentiate between total-stat rank windows (`AR_S`, `AR_L30`, `AR_L14`, `AR_L7`) and per-game average rank windows (`AR_AS`, `AR_AL30`, `AR_AL14`, `AR_AL7`).
- To view full rosters for a specific fantasy team rather than the league-wide pool, use the [basketball-fantasysports-yahoo/public-team-roster](public-team-roster.md) API.
- Data comes from Yahoo Fantasy Basketball and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/basketball-fantasysports-yahoo/player-rankings.json`](../../../catalog/models/basketball-fantasysports-yahoo/player-rankings.json) · Store page: https://www.sandbase.ai/model/basketball-fantasysports-yahoo/player-rankings
