# FFToday NFL projections and rankings Season Projections API: pricing, parameters and code examples

`fftoday/season-projections` · data API · FFToday NFL projections and rankings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fftoday-nfl-projections-and-rankings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fftoday%2Fseason-projections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Season-long projected totals for drafts or rest-of-season planning.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fftoday%2Fseason-projections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fftoday%2Fseason-projections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fftoday/season-projections", "position": "QB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fftoday/season-projections', {'position': 'QB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fftoday/season-projections", {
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
	result, err := c.Run(ctx, "fftoday/season-projections", sandbase.Params{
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

Same call via the path form: `POST /v1/api/fftoday/season-projections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Return only the top N players. Omit for the full list.  |
| `season` | number |  | Season year. Omit for the current season.  |
| `scoring` | string |  | Scoring preset: FFToday STD, HALF or PPR, or the ESPN, Yahoo, FFPC, Underdog, CBS Sports, NFL.com or NFFC default league scoring. Default PPR.  |
| `position` | string | yes | Position. DEF is team defense / special teams; DL, LB and DB are IDP.  |

## Details

This API retrieves full-season fantasy football projections and rankings for a single position based on selected scoring rules. It accepts parameters for position, league scoring system, season year, and row limits, returning player stat lines alongside projected fantasy points.

### Use cases

- Building fantasy football draft cheat sheets customized to specific league scoring formats.
- Forecasting rest-of-season output to evaluate multi-player trade offers.
- Evaluating replacement-level depth across standard positions and individual defensive players (IDP).
- Tracking projected season totals for passing, rushing, and scoring stats across quarterbacks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fftoday/season-projections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position": "QB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return only the top N players. Omit for the full list. |
| `position` | string | Yes | Position. DEF is team defense / special teams; DL, LB and DB are IDP. |
| `scoring` | string | No | Scoring preset: FFToday STD, HALF or PPR, or the ESPN, Yahoo, FFPC, Underdog, CBS Sports, NFL.com or NFFC default league scoring. Default PPR. |
| `season` | number | No | Season year. Omit for the current season. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 63,
  "last_updated": "9/6/2026",
  "observed_at_ms": 1798475947836,
  "players": [
    {
      "bye_week": 7,
      "name": "Josh Allen",
      "player_id": 16228,
      "player_url": "https://www.fftoday.com/stats/players/16228/Josh_Allen",
      "projected_points": 422.1,
      "rank_change": null,
      "risk": null,
      "stats": {
        "pass_att": 479,
        "pass_cmp": 326,
        "pass_ints": 9,
        "pass_tds": 26,
        "pass_yds": 3787,
        "rush_att": 113,
        "rush_tds": 12,
        "rush_yds": 567
      },
      "team": "BUF",
      "upside": null
    }
  ],
  "position": "QB",
  "scoring": "PPR",
  "scoring_label": "FFToday PPR",
  "season": 2026,
  "source_url": "https://www.fftoday.com/rankings/playerproj.php?PosID=10&LeagueID=107644&order_by=FFPts&sort_order=DESC&cur_page=0",
  "total_count": 63
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of player records returned in the current response. |
| `total_count` | The total number of projected players available for the selected position and season. |
| `players[].name` | The full name of the projected player. |
| `players[].team` | The standard abbreviation of the NFL team the player belongs to. |
| `players[].bye_week` | The NFL regular season week during which the player's team is scheduled for a bye. |
| `players[].projected_points` | The total projected fantasy points for the season under the specified scoring preset. |
| `players[].stats.pass_yds` | The total projected regular season passing yards for the player. |
| `players[].stats.pass_tds` | The total projected regular season passing touchdowns for the player. |
| `players[].stats.rush_yds` | The total projected regular season rushing yards for the player. |
| `scoring_label` | The display name of the scoring system applied to calculate fantasy point projections. |

### Notes

- Supported position codes include offensive positions like QB, team defense (DEF), and individual defensive players (DL, LB, DB).
- The scoring parameter defaults to PPR if omitted, but also accepts STD, HALF, or platform presets such as ESPN, Yahoo, and FFPC.
- The response automatically aggregates all paginated rows for the requested position unless restricted by the limit parameter.
- For game-by-game projections instead of full-season totals, refer to the [fftoday/weekly-projections](weekly-projections.md) API.
- Data comes from FFToday NFL projections and rankings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fftoday/season-projections.json`](../../../catalog/models/fftoday/season-projections.json) · Store page: https://www.sandbase.ai/model/fftoday/season-projections
