# Draft Sharks NFL rankings Weekly Projections API: pricing, parameters and code examples

`draftsharks/weekly-rankings` · data API · Draft Sharks NFL rankings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/draft-sharks-nfl-rankings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=draftsharks%2Fweekly-rankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Weekly start/sit rankings and point projections for a position, for example week 4 half-PPR quarterbacks.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=draftsharks%2Fweekly-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=draftsharks%2Fweekly-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "draftsharks/weekly-rankings", "position": "QB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('draftsharks/weekly-rankings', {'position': 'QB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("draftsharks/weekly-rankings", {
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
	result, err := c.Run(ctx, "draftsharks/weekly-rankings", sandbase.Params{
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

Same call via the path form: `POST /v1/api/draftsharks/weekly-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | NFL week, 1-18 regular season and 19-23 playoffs. Omit for the current week.  |
| `limit` | number |  | Return only the top N players. Omit for the whole list.  |
| `scoring` | string |  | Scoring: standard (non-PPR), half PPR, full PPR or TE premium. Default PPR.  |
| `position` | string | yes | Position. FLX is RB/WR/TE, IDP is DL/LB/DB, DST is team defense, ALL is the site's overall board.  |
| `superflex` | boolean |  | Superflex league values. Changes the overall order and tiers; positional projections stay the same.  |

## Details

This API returns weekly fantasy football rankings, tiers, and point projections for a specified position across NFL weeks 1 through 23. It delivers median, floor, ceiling, consensus, and 3D projected points alongside weekly matchup and strength-of-schedule details. Requests require a target position, with optional parameters to adjust scoring formats, enable superflex rankings, select specific weeks, or limit returned rows.

### Use cases

- Setting weekly fantasy football start/sit lineups based on positional tiers and median point projections.
- Evaluating risk and upside using weekly projected floor and ceiling point values.
- Targeting favorable defensive matchups using weekly opponent and strength-of-schedule metrics.
- Calculating baseline values for DFS lineup construction across standard, PPR, and half-PPR formats.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/draftsharks/weekly-rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position": "QB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return only the top N players. Omit for the whole list. |
| `position` | string | Yes | Position. FLX is RB/WR/TE, IDP is DL/LB/DB, DST is team defense, ALL is the site's overall board. |
| `scoring` | string | No | Scoring: standard (non-PPR), half PPR, full PPR or TE premium. Default PPR. |
| `superflex` | boolean | No | Superflex league values. Changes the overall order and tiers; positional projections stay the same. |
| `week` | number | No | NFL week, 1-18 regular season and 19-23 playoffs. Omit for the current week. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 32,
  "last_updated_at": "2026-12-28T16:35:02Z",
  "observed_at_ms": 1798475919218,
  "players": [
    {
      "bye_week": 7,
      "consensus_points": 22.6,
      "name": "Josh Allen",
      "opponent": "at DEN",
      "opponent_id": "DEN",
      "player_id": 9962,
      "pos_rank": "QB1",
      "position": "QB",
      "projected_3d": 22.3,
      "projected_ceiling": 26.8,
      "projected_floor": 18.7,
      "projected_points": 22,
      "rank": 1,
      "rookie": false,
      "strength_of_schedule": 4.6,
      "team": "BUF",
      "tier": 1,
      "tier_overall": 2
    }
  ],
  "position": "QB",
  "scoring": "PPR",
  "season": 2026,
  "source_url": "https://www.draftsharks.com/weekly-rankings/load-table?pprSuperflexSlug=ppr&fantasyPosition=QB",
  "superflex": false,
  "total_count": 32,
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `players[].rank` | Overall numerical ranking assigned to the player for the selected week and scoring format. |
| `players[].pos_rank` | Positional rank designation, such as 'QB1' or 'QB2'. |
| `players[].tier` | Positional tier grouping number, with 1 representing the top tier. |
| `players[].projected_points` | Projected median fantasy points for the week in the selected scoring system. |
| `players[].projected_floor` | Low-end fantasy point projection reflecting a downside outcome. |
| `players[].projected_ceiling` | High-end fantasy point projection reflecting an upside outcome. |
| `players[].opponent` | Weekly opponent display string showing venue status and team abbreviation, such as 'at DEN'. |
| `players[].strength_of_schedule` | Numerical score representing the matchup difficulty against the scheduled opponent. |
| `last_updated_at` | ISO 8601 UTC timestamp indicating when the rankings were last updated. |

### Notes

- Omitting the week parameter defaults to rankings and projections for the current NFL week.
- Valid position parameters include standard positions (such as QB, RB, WR, TE), FLX (RB/WR/TE), IDP (DL/LB/DB), DST (team defense), and ALL (overall board).
- For rest-of-season valuations rather than single-week matchups, use [draftsharks/ros-rankings](ros-rankings.md).
- Data comes from Draft Sharks NFL rankings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/draftsharks/weekly-rankings.json`](../../../catalog/models/draftsharks/weekly-rankings.json) · Store page: https://www.sandbase.ai/model/draftsharks/weekly-rankings
