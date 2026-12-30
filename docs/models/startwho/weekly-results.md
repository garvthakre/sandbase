# StartWho NFL fantasy projections Weekly Results API: pricing, parameters and code examples

`startwho/weekly-results` · data API · StartWho NFL fantasy projections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/startwho-nfl-fantasy-projections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=startwho%2Fweekly-results#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Checking how projections held up, or a week's actual fantasy scores.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=startwho%2Fweekly-results#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=startwho%2Fweekly-results#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "startwho/weekly-results", "position": "QB", "week": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('startwho/weekly-results', {'position': 'QB', 'week': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("startwho/weekly-results", {
  "position": "QB",
  "week": 10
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
	result, err := c.Run(ctx, "startwho/weekly-results", sandbase.Params{
		"position": "QB",
		"week": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/startwho/weekly-results` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number | yes | NFL week of the current season; 19 to 22 are the playoff rounds.  |
| `limit` | number |  | Return only the first N players. Omit for the whole list.  |
| `scoring` | string |  | Scoring format: standard, half-point PPR or full PPR. Default PPR.  |
| `position` | string | yes | Position. DST is team defense, FLX is RB/WR/TE, ALL is every position.  |

## Details

The StartWho NFL Fantasy Projections Weekly Results API returns post-game fantasy scores and underlying box score statistics alongside original pre-game projections for a specified NFL week. Requests accept parameters to filter by week number, position, fantasy scoring format, and player count limits. It also includes overall accuracy metrics comparing projections against actual outcomes.

### Use cases

- Evaluate fantasy projection accuracy using mean absolute error and correlation metrics across a specific week.
- Display actual fantasy point totals and box score statistics alongside projected numbers for review after games conclude.
- Compare player prop betting lines and expected values with final performance metrics.
- Audit model performance across standard, half-PPR, and full-PPR scoring systems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/startwho/weekly-results" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position": "QB", "week": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return only the first N players. Omit for the whole list. |
| `position` | string | Yes | Position. DST is team defense, FLX is RB/WR/TE, ALL is every position. |
| `scoring` | string | No | Scoring format: standard, half-point PPR or full PPR. Default PPR. |
| `week` | number | Yes | NFL week of the current season; 19 to 22 are the playoff rounds. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accuracy": {
    "bias": 0.3,
    "correlation": 0.67,
    "dnp": 14,
    "graded": 279,
    "mae": 5,
    "pending": 0,
    "within_three_pct": 39
  },
  "actuals_synced_at": "2026-11-17T10:00:27.290Z",
  "count": 28,
  "first_kickoff_at": "2026-11-13T01:00:00.000Z",
  "observed_at_ms": 1798475917196,
  "players": [
    {
      "actual_points": 23.3,
      "actual_stats": {
        "anytime_td": 2,
        "passing_interceptions": 1,
        "passing_tds": 1,
        "passing_yds": 196,
        "receiving_tds": 0,
        "receiving_yds": 0,
        "receptions": 0,
        "rushing_tds": 2,
        "rushing_yds": 5
      },
      "game_kickoff_at": "2026-11-15T18:00:00.000Z",
      "name": "Josh Allen",
      "opponent": "@ NYJ",
      "player_id": "josh-allen",
      "position": "QB",
      "projected_points": 23.6,
      "props": [
        {
          "ev_value": 235.77,
          "line": 240,
          "projected_points": 9.4,
          "prop_type": "passing_yds",
          "source": "vegas"
        }
      ],
      "status": "final",
      "team": "Buffalo Bills",
      "vegas_percent": 100
    }
  ],
  "position": "QB",
  "scoring": "PPR",
  "season": 2026,
  "source_url": "https://startwho.com/api/week-results?week=10&format=PPR&position=QB",
  "total_count": 28,
  "week": 10,
  "week_label": "Week 10",
  "week_status": "final"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `accuracy.mae` | Mean absolute error measuring the average absolute difference between projected and actual fantasy points across all graded players. |
| `accuracy.correlation` | Statistical correlation coefficient between projected and actual point totals for the week. |
| `players[].player_id` | Unique string identifier for the player formatted as a slug. |
| `players[].projected_points` | Pre-game fantasy points projected for the player in the selected scoring format. |
| `players[].actual_points` | Total fantasy points actually earned by the player according to the scoring format. |
| `players[].actual_stats.passing_yds` | Total actual passing yards recorded by the player during the game. |
| `players[].props[].prop_type` | Statistical category for the underlying betting prop line, such as passing_yds or passing_tds. |
| `players[].props[].line` | Sportsbook betting threshold set for the specific statistical prop. |
| `week_status` | Current processing state of the NFL week, such as final. |

### Notes

- The week parameter accepts integer values for the regular season, with values 19 through 22 representing the NFL playoff rounds.
- If a requested week has no graded or scheduled players yet, the endpoint returns a not_found response.
- Allowed values for position include specific offensive positions like QB, aggregations like FLX and ALL, or DST for team defenses.
- Compare these retrospective results against current forecasts using [startwho/projections](projections.md).
- Data comes from StartWho NFL fantasy projections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/startwho/weekly-results.json`](../../../catalog/models/startwho/weekly-results.json) · Store page: https://www.sandbase.ai/model/startwho/weekly-results
