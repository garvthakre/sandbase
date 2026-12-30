# Sleeper Players API: pricing, parameters and code examples

`sleeper/players` · data API · Sleeper · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sleeper.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sleeper%2Fplayers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check specific players before recommending them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fplayers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fplayers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sleeper/players", "player_ids": ["9221"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sleeper/players', {'player_ids': ['9221']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sleeper/players", {
  "player_ids": [
    "9221"
  ]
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
	result, err := c.Run(ctx, "sleeper/players", sandbase.Params{
		"player_ids": []any{"9221"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sleeper/players` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | Regular-season NFL week 1-18 to check. Defaults to Sleeper's current NFL week.  |
| `season` | string |  | Season year for the week, default the current one. Pattern: ^20[0-9]{2}$.  |
| `player_ids` | array | yes | Sleeper player ids (team abbreviation for a defense), as returned by league_rosters, matchups or transactions.  |

## Details

This API returns targeted profile, depth chart, injury, and schedule data for specific NFL players based on Sleeper player identifiers. It requires an array of player IDs and accepts optional season and week parameters to evaluate game availability. The response strips unnecessary data to provide only the fields required for lineup and roster decisions.

### Use cases

- Verify injury designations and bye weeks before recommending lineup changes.
- Check whether a player's game has started to prevent invalid roster moves.
- Look up player positions, teams, and depth chart ranks for prospective waiver claims.
- Validate player status directly from roster rosters fetched via the league API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sleeper/players" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player_ids": ["9221"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player_ids` | array<string> | Yes | Sleeper player ids (team abbreviation for a defense), as returned by league_rosters, matchups or transactions. |
| `season` | string | No | Season year for the week, default the current one. Pattern: ^20[0-9]{2}$. |
| `week` | number | No | Regular-season NFL week 1-18 to check. Defaults to Sleeper's current NFL week. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "missing_ids": [],
  "observed_at_ms": 1798478314021,
  "players": [
    {
      "bye_week": 6,
      "depth_chart_order": 1,
      "depth_chart_position": "RB",
      "fantasy_positions": [
        "RB"
      ],
      "flags": [],
      "game": {
        "date": "2026-12-28",
        "game_id": "202611611",
        "home": true,
        "opponent": "NYG",
        "status": "pre_game"
      },
      "injury_body_part": null,
      "injury_start_date": null,
      "injury_status": null,
      "locked": false,
      "name": "Jahmyr Gibbs",
      "on_bye": false,
      "player_id": "9221",
      "position": "RB",
      "practice_participation": null,
      "status": "Active",
      "team": "DET",
      "week": 16,
      "years_exp": 3
    }
  ],
  "season": "2026",
  "season_type": "regular",
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `missing_ids` | An array of requested player IDs that were not recognized or found in Sleeper's database. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the player status was recorded. |
| `players[].player_id` | The unique Sleeper identifier for the player, or the team abbreviation in the case of a team defense. |
| `players[].depth_chart_order` | The player's numeric depth order on their team's depth chart, where 1 indicates the primary starter. |
| `players[].fantasy_positions[]` | The eligible fantasy football positions for the player, such as RB, WR, or TE. |
| `players[].injury_status` | The official NFL injury designation for the player, such as Questionable or Out, or null if healthy. |
| `players[].locked` | A boolean indicating whether the player's game has started or completed, preventing further roster modifications. |
| `players[].on_bye` | A boolean indicating whether the player's team is on a bye during the queried week. |
| `players[].game.status` | The current game status string, such as 'pre_game', for the player's scheduled match. |
| `season` | The four-digit season year evaluated for the query. |

### Notes

- Player IDs can be sourced from endpoints like [sleeper/league-rosters](league-rosters.md) or [sleeper/matchups](matchups.md).
- If none of the requested player IDs are found, the API returns a not_found response, while partially matched batches populate missing IDs into missing_ids.
- The week parameter accepts values from 1 to 18 and defaults to the current NFL week if omitted.
- Data comes from Sleeper and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sleeper/players.json`](../../../catalog/models/sleeper/players.json) · Store page: https://www.sandbase.ai/model/sleeper/players
