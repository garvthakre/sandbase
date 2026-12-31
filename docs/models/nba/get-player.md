# NBA.com Player Profile API: pricing, parameters and code examples

`nba/get-player` · data API · NBA.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nba-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nba%2Fget-player#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a person id (search_players, box scores) or a pasted nba.com/player URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nba%2Fget-player#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nba%2Fget-player#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nba/get-player", "player_id": "201935"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nba/get-player', {'player_id': '201935'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nba/get-player", {
  "player_id": "201935"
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
	result, err := c.Run(ctx, "nba/get-player", sandbase.Params{
		"player_id": "201935",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nba/get-player` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.nba.com/player/{personId}/{slug} URL; alternative to player_id.  |
| `player_id` | string |  | Numeric nba.com person id (201935), as returned by search_players, list_player_box_scores and get_game_box_score. Pattern: ^[0-9]{1,12}$.  |

## Details

This endpoint returns detailed biographical data, physical measurements, draft history, current team affiliation, and current-season headline averages for a single NBA player. It requires either a numeric NBA player ID or a direct NBA.com player profile URL.

### Use cases

- Displaying player profile summaries including jersey number, college, draft pick, and physical measurements.
- Resolving full player details from IDs obtained via search or box score endpoints.
- Checking a player's current team assignment, roster status, and years of NBA experience.
- Identifying which season IDs contain statistical records before requesting historical logs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nba/get-player" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player_id": "201935"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player_id` | string | No | Numeric nba.com person id (201935), as returned by search_players, list_player_box_scores and get_game_box_score. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A pasted https://www.nba.com/player/{personId}/{slug} URL; alternative to player_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_season_ids": [
    "12009"
  ],
  "birthdate": "1989-08-26",
  "country": "USA",
  "draft": {
    "number": "3",
    "round": "1",
    "year": "2009"
  },
  "first_name": "James",
  "from_year": 2009,
  "greatest_75": true,
  "headline_stats": {
    "assists": 6.7,
    "pie": 0,
    "points": 19.6,
    "rebounds": 4.5,
    "season": "2026-27"
  },
  "height": "6-4",
  "jersey": "1",
  "last_name": "Harden",
  "name": "James Harden",
  "observed_at_ms": 1798478267323,
  "person_id": 201935,
  "position": "Guard",
  "roster_status": "Active",
  "school": "Arizona State",
  "season_experience": 17,
  "slug": "james-harden",
  "source_url": "https://stats.nba.com/stats/commonplayerinfo?PlayerID=201935&LeagueID=00",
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
```

### Response fields

| Field | Meaning |
|---|---|
| `person_id` | The unique numeric identifier assigned to the player by the NBA. |
| `height` | The player's listed height formatted in feet and inches (e.g., '6-4'). |
| `weight` | The player's listed weight in pounds as a string. |
| `roster_status` | The player's current status with their organization, such as 'Active'. |
| `draft.year` | The four-digit calendar year the player was drafted into the NBA. |
| `team.tricode` | The standard three-letter abbreviation for the player's current NBA team. |
| `headline_stats.points` | The player's scoring average per game for the referenced current season. |
| `available_season_ids[]` | NBA season identifier codes where historical statistical data exists for this player. |

### Notes

- Requests accept either a numeric `player_id` (1 to 12 digits) or a canonical NBA.com player profile URL using the `url` parameter.
- Player IDs can be resolved by searching names with [nba/search-players](search-players.md) or extracting them from box scores using [nba/list-player-box-scores](list-player-box-scores.md).
- Physical attributes such as `height` and `weight` are returned as formatted strings rather than numeric types.
- Data comes from NBA.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nba/get-player.json`](../../../catalog/models/nba/get-player.json) · Store page: https://www.sandbase.ai/model/nba/get-player
