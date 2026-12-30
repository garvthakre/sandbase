# NBA.com Search Players API: pricing, parameters and code examples

`nba/search-players` · data API · NBA.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nba-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nba%2Fsearch-players#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To resolve a player name to a person id before get_player or get_player_game_log.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nba%2Fsearch-players#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nba%2Fsearch-players#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nba/search-players", "query": "harden"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nba/search-players', {'query': 'harden'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nba/search-players", {
  "query": "harden"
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
	result, err := c.Run(ctx, "nba/search-players", sandbase.Params{
		"query": "harden",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nba/search-players` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string |  | Three-letter team tricode (ATL, CLE); case-insensitive. Pattern: ^[A-Za-z]{3}$.  |
| `query` | string | yes | Name words, e.g. 'harden' or 'james har'.  |
| `season` | string |  | NBA season as nba.com writes it, YYYY-YY (2026-27). Default: the season in progress today. Pattern: ^[0-9]{4}-[0-9]{2}$.  |

## Details

This endpoint searches active NBA players by name for a specified season and returns biological profiles, team assignments, and season per-game averages. It requires a text query string and accepts optional filters for season format and team tricode.

### Use cases

- Resolve a player's name into a numerical person_id for use in downstream statistical queries.
- Power auto-suggest search fields for active NBA players in fantasy or sports tracking apps.
- Retrieve high-level season averages for points, rebounds, and assists along with player bio details.
- Filter a specific team roster by name fragments to verify player contract or jersey numbers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nba/search-players" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "harden"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Name words, e.g. 'harden' or 'james har'. |
| `season` | string | No | NBA season as nba.com writes it, YYYY-YY (2026-27). Default: the season in progress today. Pattern: ^[0-9]{4}-[0-9]{2}$. |
| `team` | string | No | Three-letter team tricode (ATL, CLE); case-insensitive. Pattern: ^[A-Za-z]{3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "observed_at_ms": 1798475886796,
  "players": [
    {
      "college": "Arizona State",
      "country": "USA",
      "draft_number": 3,
      "draft_round": 1,
      "draft_year": 2009,
      "first_name": "James",
      "from_year": 2009,
      "height": "6-4",
      "jersey_number": "1",
      "last_name": "Harden",
      "name": "James Harden",
      "person_id": 201935,
      "position": "G",
      "season_stats": {
        "assists": 6.7,
        "points": 19.6,
        "rebounds": 4.5,
        "timeframe": "Season"
      },
      "slug": "james-harden",
      "team": {
        "city": "Cleveland",
        "name": "Cavaliers",
        "slug": "cavaliers",
        "team_id": 1610612739,
        "tricode": "CLE"
      },
      "to_year": 2026,
      "url": "https://www.nba.com/player/201935/james-harden",
      "weight": "220"
    }
  ],
  "query": "harden",
  "season": "2026-27",
  "source_url": "https://stats.nba.com/stats/playerindex?College=&Country=&DraftPick=&DraftRound=&DraftYear=&Height=&Historical=0&LeagueID=00&Season=2026-27&SeasonType=Regula...",
  "team": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of player records matching the query and filter parameters. |
| `players[].person_id` | Unique numerical identifier for the player used across NBA data endpoints. |
| `players[].name` | The player's full display name. |
| `players[].jersey_number` | The player's current jersey number as a string. |
| `players[].position` | Player position code, such as G for Guard or F for Forward. |
| `players[].height` | Player height formatted as feet-inches (e.g., '6-4'). |
| `players[].team.tricode` | Three-letter team tricode representing the player's current team. |
| `players[].season_stats.points` | Average points scored per game in the queried season. |
| `players[].season_stats.assists` | Average assists per game in the queried season. |

### Notes

- Every word in the `query` parameter must appear in the player's name for a match to occur.
- The `season` parameter requires the `YYYY-YY` format (such as '2026-27') and defaults to the current season in progress.
- Use the retrieved `person_id` to query detailed logs and profiles via [nba/get-player](get-player.md) and [nba/get-player-game-log](get-player-game-log.md).
- Only active players listed on official rosters for the selected season are returned.
- Data comes from NBA.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nba/search-players.json`](../../../catalog/models/nba/search-players.json) · Store page: https://www.sandbase.ai/model/nba/search-players
