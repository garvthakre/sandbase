# Yahoo Fantasy Basketball Player ID Lookup API: pricing, parameters and code examples

`basketball-fantasysports-yahoo/search-players` · data API · Yahoo Fantasy Basketball · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yahoo-fantasy-basketball.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=basketball-fantasysports-yahoo%2Fsearch-players#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a player name to Yahoo player ids/keys before list_players, public_team_roster or player_news.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=basketball-fantasysports-yahoo%2Fsearch-players#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=basketball-fantasysports-yahoo%2Fsearch-players#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "basketball-fantasysports-yahoo/search-players", "query": "LeBron James"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('basketball-fantasysports-yahoo/search-players', {'query': 'LeBron James'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("basketball-fantasysports-yahoo/search-players", {
  "query": "LeBron James"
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
	result, err := c.Run(ctx, "basketball-fantasysports-yahoo/search-players", sandbase.Params{
		"query": "LeBron James",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/basketball-fantasysports-yahoo/search-players` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `count` | number |  | Maximum results returned (the API answers with every match; extra rows are dropped).  |
| `query` | string | yes | Player name or name prefix.  |
| `league_id` | string |  | Public league id, the number after /nba/ in a league URL (e.g. 10000). Pattern: ^[0-9]{1,9}$.  |
| `league_url` | string |  | A league page URL; the league id is taken from its /nba/{league_id} segment. Alternative to league_id. Pattern: ^https?://(www\.)?basketball\.fantasysports\.yahoo\.com/nba/[0-9]{1,9}(/.*)?$.  |

## Details

This API searches NBA players by name or name prefix within the context of a public fantasy league and returns player profiles, positions, and current injury statuses. Requests require a search query string along with either a public league ID or public league URL. The resulting player IDs and keys are global across Yahoo Fantasy Basketball and can be used in other player endpoints.

### Use cases

- Resolve player names to persistent Yahoo player IDs and player keys for downstream API calls.
- Power autocomplete and search inputs in fantasy basketball roster and drafting tools.
- Retrieve a player's current injury status, injury note, and eligible fantasy positions.
- Look up a player's current NBA team abbreviation and uniform number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/basketball-fantasysports-yahoo/search-players" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": "10000", "query": "LeBron James"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `count` | number | No | Maximum results returned (the API answers with every match; extra rows are dropped). |
| `league_id` | string | No | Public league id, the number after /nba/ in a league URL (e.g. 10000). Pattern: ^[0-9]{1,9}$. |
| `league_url` | string | No | A league page URL; the league id is taken from its /nba/{league_id} segment. Alternative to league_id. Pattern: ^https?://(www\.)?basketball\.fantasysports\.yahoo\.com/nba/[0-9]{1,9}(/.*)?$. |
| `query` | string | Yes | Player name or name prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "game_key": "478",
  "league": {
    "current_week": 10,
    "draft_status": "postdraft",
    "league_id": "10000",
    "league_key": "478.l.10000",
    "league_type": "public",
    "name": "Yahoo H2H-Cat 10000",
    "num_teams": 10,
    "scoring_label": "H2H Cat",
    "scoring_type": "head",
    "season": "2026",
    "url": "https://basketball.fantasysports.yahoo.com/nba/10000"
  },
  "observed_at_ms": 1798478307038,
  "players": [
    {
      "display_position": "SF,PF",
      "eligible_positions": [
        "SF"
      ],
      "first_name": "LeBron",
      "has_player_notes": true,
      "headshot_url": "https://s.yimg.com/iu/api/res/1.2/4FkD8iJO6zI0zgkZl.6xMA--~C/YXBwaWQ9eXNwb3J0cztjaD0yMzM2O2NyPTE7Y3c9MTc5MDtkeD04NTc7ZHk9MDtmaT11bGNyb3A7aD02MDtxPTEwMDt3PTQ2...",
      "injury_note": "Back",
      "is_undroppable": false,
      "last_name": "James",
      "name": "LeBron James",
      "nba_team_abbr": "PHI",
      "nba_team_key": "nba.t.20",
      "nba_team_name": "Philadelphia 76ers",
      "news_url": "https://sports.yahoo.com/nba/players/3704/news",
      "player_id": "3704",
      "player_key": "478.p.3704",
      "position_type": "P",
      "primary_position": "SF",
      "profile_url": "https://sports.yahoo.com/nba/players/3704",
      "status": "Q",
      "status_full": "Questionable",
      "uniform_number": "23"
    }
  ],
  "query": "LeBron James",
  "season": "2026",
  "source_url": "https://pub-api-ro.fantasysports.yahoo.com/fantasy/v2/league/478.l.10000/players;search=LeBron%20James?format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of player search results returned in the response. |
| `players[].player_id` | Unique numeric identifier for the player across Yahoo Fantasy Sports. |
| `players[].player_key` | Composite Yahoo player key combining the game key and player ID, such as '478.p.3704'. |
| `players[].name` | Full display name of the player. |
| `players[].eligible_positions[]` | List of fantasy position codes the player is eligible to fill, such as 'SF', 'PF', or 'F'. |
| `players[].nba_team_abbr` | Standard three-letter abbreviation for the player's current NBA team. |
| `players[].status` | Short code indicating injury or availability status, such as 'Q' for Questionable. |
| `players[].status_full` | Full text description of the player's current injury status. |

### Notes

- You must provide either `league_id` (such as '10000' for a default public league) or `league_url`; player identifiers returned are independent of the specific league used.
- The `count` parameter specifies the maximum number of matches returned, dropping extra rows if the match set exceeds the limit.
- Use the returned `player_key` values to fetch detailed updates with [basketball-fantasysports-yahoo/player-news](player-news.md) or inspect team rosters via [basketball-fantasysports-yahoo/public-team-roster](public-team-roster.md).
- Data comes from Yahoo Fantasy Basketball and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/basketball-fantasysports-yahoo/search-players.json`](../../../catalog/models/basketball-fantasysports-yahoo/search-players.json) · Store page: https://www.sandbase.ai/model/basketball-fantasysports-yahoo/search-players
