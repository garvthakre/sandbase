# StartWho NFL fantasy projections API: pricing, parameters and code examples

`startwho/projections` · data API · StartWho NFL fantasy projections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/startwho-nfl-fantasy-projections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=startwho%2Fprojections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start/sit decisions from betting lines: this week's projected points and the props behind them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=startwho%2Fprojections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=startwho%2Fprojections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "startwho/projections", "position": "RB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('startwho/projections', {'position': 'RB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("startwho/projections", {
  "position": "RB"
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
	result, err := c.Run(ctx, "startwho/projections", sandbase.Params{
		"position": "RB",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/startwho/projections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | NFL week; 19 to 22 are the playoff rounds. Omit for the current week.  |
| `limit` | number |  | Return only the first N players. Omit for the whole list.  |
| `scoring` | string |  | Scoring format: standard, half-point PPR or full PPR. Default PPR.  |
| `position` | string | yes | Position. DST is team defense, FLX is RB/WR/TE, ALL is every position.  |

## Details

This API returns weekly NFL fantasy projections for a specified position, along with the underlying sportsbook prop betting lines used to calculate them. Each player entry includes aggregate projected fantasy points, individual prop metrics with expected values, and bookmaker-specific lines and odds. Requests accept an optional scoring format, NFL week number, and player result limit.

### Use cases

- Evaluating start-or-sit lineup options by comparing weekly fantasy point projections across players.
- Auditing projected fantasy outputs against consensus betting lines for rushing, receiving, and reception totals.
- Comparing line discrepancies across different sportsbooks like DraftKings, Caesars, and FanDuel for a single player prop.
- Building lineup tools that update as player prop betting odds shift before kickoff.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/startwho/projections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 10, "position": "RB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return only the first N players. Omit for the whole list. |
| `position` | string | Yes | Position. DST is team defense, FLX is RB/WR/TE, ALL is every position. |
| `scoring` | string | No | Scoring format: standard, half-point PPR or full PPR. Default PPR. |
| `week` | number | No | NFL week; 19 to 22 are the playoff rounds. Omit for the current week. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "last_updated": "Dec 28, 2026, 12:02 PM EST",
  "observed_at_ms": 1798478278125,
  "players": [
    {
      "bookmaker_points": [
        {
          "projected_points": 27.7,
          "prop_count": 4,
          "sportsbook": "BetOnline.ag"
        }
      ],
      "game_kickoff_at": "2026-12-29T01:00:00.000Z",
      "locked": false,
      "name": "Jahmyr Gibbs",
      "opponent": "vs NYG",
      "player_id": "jahmyr-gibbs",
      "position": "RB",
      "projected_points": 26.9,
      "props": [
        {
          "bookmakers": [
            {
              "line": 104.5,
              "over_odds": -113,
              "sportsbook": "DraftKings",
              "under_odds": -111
            }
          ],
          "ev_value": 105.51,
          "line": 106.8,
          "note": null,
          "odds": -77,
          "projected_points": 10.6,
          "prop_type": "rushing_yds",
          "source": "vegas"
        }
      ],
      "team": "Detroit Lions",
      "vegas_percent": 100
    }
  ],
  "position": "RB",
  "scoring": "PPR",
  "source_url": "https://startwho.com/api/projections?sport=NFL&format=PPR&position=RB",
  "total_count": 62,
  "week": 16,
  "week_label": "Week 16"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `players[].player_id` | Unique slug identifier for the player. |
| `players[].projected_points` | Projected fantasy points for the player based on the requested scoring format. |
| `players[].game_kickoff_at` | Scheduled game start time formatted as an ISO 8601 UTC timestamp. |
| `players[].bookmaker_points[].sportsbook` | Name of the sportsbook providing the underlying prop lines. |
| `players[].props[].prop_type` | Statistical category for the prop bet, such as rushing_yds, receiving_yds, or receptions. |
| `players[].props[].ev_value` | Expected statistical value calculated from the market lines and over/under odds. |
| `players[].props[].projected_points` | Number of fantasy points this specific prop contributes to the total projection. |
| `players[].props[].bookmakers[].over_odds` | American odds for the over outcome at the specified sportsbook. |
| `total_count` | Total number of players available for the given position and week. |

### Notes

- Omit the `week` parameter to query the current active NFL week; past weeks and future weeks without posted lines return a `not_found` error.
- Use the `limit` parameter to restrict the number of returned players, while `total_count` reflects the full pool size.
- Valid `position` values include individual designations, as well as `DST` for team defense, `FLX` for combined RB/WR/TE, or `ALL`.
- To review post-game scoring alongside these projections, consult [startwho/weekly-results](weekly-results.md).
- Data comes from StartWho NFL fantasy projections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/startwho/projections.json`](../../../catalog/models/startwho/projections.json) · Store page: https://www.sandbase.ai/model/startwho/projections
