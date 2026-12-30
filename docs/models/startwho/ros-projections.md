# StartWho NFL fantasy projections Ros Projections API: pricing, parameters and code examples

`startwho/ros-projections` · data API · StartWho NFL fantasy projections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/startwho-nfl-fantasy-projections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=startwho%2Fros-projections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

In-season rankings for trades and waivers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=startwho%2Fros-projections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=startwho%2Fros-projections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "startwho/ros-projections", "position": "QB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('startwho/ros-projections', {'position': 'QB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("startwho/ros-projections", {
  "position": "QB"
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
	result, err := c.Run(ctx, "startwho/ros-projections", sandbase.Params{
		"position": "QB",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/startwho/ros-projections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Return only the first N players. Omit for the whole list.  |
| `scoring` | string |  | Scoring format: standard, half-point PPR or full PPR. Default PPR.  |
| `position` | string | yes | Position. FLX is RB/WR/TE, ALL is every position.  |

## Details

The StartWho NFL fantasy projections Ros Projections API returns rest-of-season fantasy projections, statistical lines, and rankings for active offensive NFL players (QB, RB, WR, and TE). It accepts parameters to set the scoring format, filter by specific position groupings, and limit the number of returned players. Data includes projected points for the remaining games, per-game averages, current week estimates, and specific statistical prop breakdowns.

### Use cases

- Evaluate player values and future expected output when proposing or accepting fantasy football trades.
- Prioritize weekly waiver wire pickups by comparing projected rest-of-season points and value over replacement (VOR).
- Identify buy-low or sell-high targets by comparing past production to future projected per-game rates.
- Track individual statistical prop lines like projected passing yards and touchdowns for sports betting research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/startwho/ros-projections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 10, "position": "QB", "scoring": "PPR"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return only the first N players. Omit for the whole list. |
| `position` | string | Yes | Position. FLX is RB/WR/TE, ALL is every position. |
| `scoring` | string | No | Scoring format: standard, half-point PPR or full PPR. Default PPR. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "last_updated_at": "2026-12-28T17:05:15.473Z",
  "observed_at_ms": 1798478273659,
  "players": [
    {
      "games_played": 14,
      "games_remaining": 3,
      "name": "Jared Goff",
      "player_id": "Jared Goff",
      "points_per_game": 17.7,
      "position": "QB",
      "position_rank": 1,
      "projected_points": 53,
      "props": [
        {
          "line": 787.6,
          "projected_points": 31.4,
          "prop_type": "passing_yds",
          "season_line": 4058.7,
          "source": "vegas",
          "to_date": 3740
        }
      ],
      "rank": 6,
      "season_projected_points": 273.2,
      "sources": [
        "FanDuel"
      ],
      "team": "Detroit Lions",
      "vegas_percent": 89,
      "vor": 19.5,
      "week_projected_points": 18.1
    }
  ],
  "position": "QB",
  "scoring": "PPR",
  "season": 2026,
  "source_url": "https://startwho.com/api/projections/rest-of-season?format=PPR&position=QB",
  "total_count": 33
}
```

### Response fields

| Field | Meaning |
|---|---|
| `players[].name` | The full name of the NFL player. |
| `players[].position_rank` | The rest-of-season positional ranking of the player based on projected points. |
| `players[].projected_points` | The total projected fantasy points expected across the player's remaining games. |
| `players[].games_remaining` | The number of regular-season games left for the player's team. |
| `players[].vor` | Value Over Replacement, measuring the player's projected point margin over a baseline replacement player. |
| `players[].week_projected_points` | The projected fantasy points for the player for the immediate upcoming matchup week. |
| `players[].props[].prop_type` | The statistical metric projected, such as 'passing_yds', 'passing_tds', or 'rushing_tds'. |
| `players[].props[].line` | The projected statistical total remaining for that specific metric over the rest of the season. |
| `players[].props[].to_date` | The cumulative statistical total already recorded by the player in the current season for that metric. |
| `total_count` | The total number of available players matching the query criteria regardless of the applied limit. |

### Notes

- Position filters support individual positions (QB, RB, WR, TE), 'FLX' for offensive skill positions, or 'ALL' for every covered position.
- Supported scoring formats are standard, half-point PPR, and full PPR ('PPR').
- To analyze single-week matchups instead of full rest-of-season forecasts, pair this endpoint with [startwho/projections](projections.md) or inspect historical performance via [startwho/weekly-results](weekly-results.md).
- Data comes from StartWho NFL fantasy projections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/startwho/ros-projections.json`](../../../catalog/models/startwho/ros-projections.json) · Store page: https://www.sandbase.ai/model/startwho/ros-projections
