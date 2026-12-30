# Yahoo Fantasy Football Search Players API: pricing, parameters and code examples

`football-fantasysports-yahoo/search-players` · data API · Yahoo Fantasy Football · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yahoo-fantasy-football.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=football-fantasysports-yahoo%2Fsearch-players#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a player name to Yahoo player ids/keys before list_players, public_team_roster or player_news.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=football-fantasysports-yahoo%2Fsearch-players#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=football-fantasysports-yahoo%2Fsearch-players#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "football-fantasysports-yahoo/search-players", "query": "Josh Allen"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('football-fantasysports-yahoo/search-players', {'query': 'Josh Allen'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("football-fantasysports-yahoo/search-players", {
  "query": "Josh Allen"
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
	result, err := c.Run(ctx, "football-fantasysports-yahoo/search-players", sandbase.Params{
		"query": "Josh Allen",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/football-fantasysports-yahoo/search-players` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `count` | number |  | Maximum results returned (the API answers with every match; extra rows are dropped).  |
| `query` | string | yes | Player name or name prefix.  |
| `league_id` | string |  | Public league id, the number after /f1/ in a league URL (e.g. 2820). Pattern: ^[0-9]{1,9}$.  |
| `league_url` | string |  | A league page URL; the league id is taken from its /f1/{league_id} segment. Alternative to league_id. Pattern: ^https?://(www\.)?football\.fantasysports\.yahoo\.com/f1/[0-9]{1,9}(/.*)?$.  |

## Details

This API searches NFL players by name or name prefix and returns matching player records with their Yahoo identifiers, current NFL teams, positions, and status flags. It requires a text query and either a public league_id or league_url to execute the search within a valid league context. The returned player IDs and keys are global and remain valid across any Yahoo fantasy football league.

### Use cases

- Resolve an NFL player's name into a Yahoo player_id or player_key.
- Retrieve a player's primary and eligible fantasy positions, uniform number, and bye week.
- Check whether a player is flagged as undroppable or has published player notes.
- Obtain player keys to query details in downstream endpoints like player news and rosters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/football-fantasysports-yahoo/search-players" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": "2820", "query": "Josh Allen"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `count` | number | No | Maximum results returned (the API answers with every match; extra rows are dropped). |
| `league_id` | string | No | Public league id, the number after /f1/ in a league URL (e.g. 2820). Pattern: ^[0-9]{1,9}$. |
| `league_url` | string | No | A league page URL; the league id is taken from its /f1/{league_id} segment. Alternative to league_id. Pattern: ^https?://(www\.)?football\.fantasysports\.yahoo\.com/f1/[0-9]{1,9}(/.*)?$. |
| `query` | string | Yes | Player name or name prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "game_key": "470",
  "league": {
    "current_week": 16,
    "draft_status": "postdraft",
    "league_id": "2820",
    "league_key": "470.l.2820",
    "league_type": "public",
    "name": "Yahoo Prize H2H-Pts 2820",
    "num_teams": 10,
    "scoring_label": "H2H",
    "scoring_type": "head",
    "season": "2026",
    "url": "https://football.fantasysports.yahoo.com/f1/2820"
  },
  "observed_at_ms": 1798478506744,
  "players": [
    {
      "bye_week": 7,
      "display_position": "QB",
      "eligible_positions": [
        "QB"
      ],
      "first_name": "Josh",
      "has_player_notes": true,
      "headshot_url": "https://s.yimg.com/iu/api/res/1.2/z4qe7sEEXVyMrm0j1CeEww--~C/YXBwaWQ9eXNwb3J0cztjaD0yMzM2O2NyPTE7Y3c9MTc5MDtkeD04NTc7ZHk9MDtmaT11bGNyb3A7aD02MDtxPTEwMDt3PTQ2...",
      "injury_note": null,
      "is_undroppable": true,
      "last_name": "Allen",
      "name": "Josh Allen",
      "news_url": "https://sports.yahoo.com/nfl/players/30977/news",
      "nfl_team_abbr": "Buf",
      "nfl_team_key": "nfl.t.2",
      "nfl_team_name": "Buffalo Bills",
      "player_id": "30977",
      "player_key": "470.p.30977",
      "position_type": "O",
      "primary_position": "QB",
      "profile_url": "https://sports.yahoo.com/nfl/players/30977",
      "status": null,
      "status_full": null,
      "uniform_number": "17"
    }
  ],
  "query": "Josh Allen",
  "season": "2026",
  "source_url": "https://pub-api-ro.fantasysports.yahoo.com/fantasy/v2/league/470.l.2820/players;search=Josh%20Allen?format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of matching player records returned in the response. |
| `league.league_key` | The Yahoo identifier for the queried public league, formatted as {game_key}.l.{league_id}. |
| `players[].player_id` | The league-independent numeric identifier for the NFL player. |
| `players[].player_key` | The composite Yahoo player key, formatted as {game_key}.p.{player_id}. |
| `players[].name` | The full display name of the player. |
| `players[].primary_position` | The player's standard position code, such as QB, RB, or WR. |
| `players[].eligible_positions[]` | List of fantasy roster slot positions for which the player is eligible. |
| `players[].bye_week` | The NFL regular-season week number during which the player's team is on bye. |
| `players[].is_undroppable` | Boolean indicating whether the player is currently on Yahoo's can't-cut list. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the player data was retrieved. |

### Notes

- Provide either league_id (up to 9 digits) or league_url; any valid public league can be used to execute the search.
- Use the count parameter to cap results; all matches are evaluated and any results beyond count are dropped.
- Pass the resulting player_id or player_key to [football-fantasysports-yahoo/player-news](player-news.md) or [football-fantasysports-yahoo/public-team-roster](public-team-roster.md).
- Data comes from Yahoo Fantasy Football and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/football-fantasysports-yahoo/search-players.json`](../../../catalog/models/football-fantasysports-yahoo/search-players.json) · Store page: https://www.sandbase.ai/model/football-fantasysports-yahoo/search-players
