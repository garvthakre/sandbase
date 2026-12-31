# Draft Sharks NFL rankings Rest-of-Season Values API: pricing, parameters and code examples

`draftsharks/ros-rankings` · data API · Draft Sharks NFL rankings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/draft-sharks-nfl-rankings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=draftsharks%2Fros-rankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Rest-of-season trade and waiver value for a position.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=draftsharks%2Fros-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=draftsharks%2Fros-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "draftsharks/ros-rankings", "position": "QB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('draftsharks/ros-rankings', {'position': 'QB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("draftsharks/ros-rankings", {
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
	result, err := c.Run(ctx, "draftsharks/ros-rankings", sandbase.Params{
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

Same call via the path form: `POST /v1/api/draftsharks/ros-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Return only the top N players. Omit for the whole list.  |
| `scoring` | string |  | Scoring: standard (non-PPR), half PPR, full PPR or TE premium. Default PPR.  |
| `position` | string | yes | Position. FLX is RB/WR/TE, IDP is DL/LB/DB, DST is team defense, ALL is the site's overall board.  |
| `superflex` | boolean |  | Superflex league values. Changes the overall order and tiers; positional projections stay the same.  |

## Details

This API returns Draft Sharks rest-of-season fantasy football player rankings, projections, and valuation metrics for a specified position. Requests require a position identifier such as QB, FLX, IDP, DST, or ALL, with optional settings for scoring format, superflex leagues, and player count limits.

### Use cases

- Evaluating trade offers by comparing rest-of-season projections and player trade values.
- Prioritizing weekly waiver wire targets based on remaining strength of schedule and projected games.
- Identifying buy-low or sell-high candidates using tier groupings and consensus point variance.
- Adjusting roster management strategies for standard, PPR, half PPR, or TE premium formats.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/draftsharks/ros-rankings" \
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

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 34,
  "last_updated_at": "2026-12-28T16:35:02Z",
  "observed_at_ms": 1798475919180,
  "players": [
    {
      "bye_week": 7,
      "consensus_points": 19.9,
      "ds_value": 41,
      "injury_risk": 33,
      "name": "Josh Allen",
      "player_id": 9962,
      "pos_rank": "QB1",
      "position": "QB",
      "projected_ceiling": 18.6,
      "projected_floor": 12.4,
      "projected_games": 2,
      "projected_points": 13.8,
      "rank": 1,
      "rookie": false,
      "strength_of_schedule": 1.8,
      "team": "BUF",
      "tier": 1,
      "tier_overall": 2
    }
  ],
  "position": "QB",
  "scoring": "PPR",
  "season": 2026,
  "source_url": "https://www.draftsharks.com/ros-rankings/load-table?pprSuperflexSlug=ppr&fantasyPosition=QB",
  "superflex": false,
  "total_count": 34
}
```

### Response fields

| Field | Meaning |
|---|---|
| `players[].rank` | Overall rank of the player within the requested positional filter and scoring format. |
| `players[].name` | Full name of the NFL player. |
| `players[].ds_value` | Draft Sharks proprietary 3D rest-of-season trade value score. |
| `players[].projected_points` | Projected median fantasy points per game for the remainder of the season. |
| `players[].projected_floor` | Estimated lower-bound fantasy points per game. |
| `players[].projected_ceiling` | Estimated upper-bound fantasy points per game. |
| `players[].strength_of_schedule` | Relative difficulty of the player's remaining opponent schedule, where positive numbers indicate more favorable matchups. |
| `players[].injury_risk` | Projected injury risk index represented as a percentage or scale score. |
| `players[].tier` | Positional tier grouping assigned to the player, starting at 1 for top-tier players. |

### Notes

- The `position` parameter accepts standard positions like QB, RB, WR, and TE, as well as composite boards like FLX (RB/WR/TE), IDP (DL/LB/DB), DST (team defense), or ALL.
- Enabling `superflex` reorders overall tiers and player valuations without altering raw positional per-game projections.
- For single-week matchups and lineup decisions rather than rest-of-season outlooks, use [draftsharks/weekly-rankings](weekly-rankings.md).
- Data comes from Draft Sharks NFL rankings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/draftsharks/ros-rankings.json`](../../../catalog/models/draftsharks/ros-rankings.json) · Store page: https://www.sandbase.ai/model/draftsharks/ros-rankings
