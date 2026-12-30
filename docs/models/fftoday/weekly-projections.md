# FFToday NFL projections and rankings Weekly Projections API: pricing, parameters and code examples

`fftoday/weekly-projections` · data API · FFToday NFL projections and rankings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fftoday-nfl-projections-and-rankings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fftoday%2Fweekly-projections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Projected points and stat lines for a position in one NFL week, in a specific league's scoring.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fftoday%2Fweekly-projections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fftoday%2Fweekly-projections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fftoday/weekly-projections", "position": "QB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fftoday/weekly-projections', {'position': 'QB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fftoday/weekly-projections", {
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
	result, err := c.Run(ctx, "fftoday/weekly-projections", sandbase.Params{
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

Same call via the path form: `POST /v1/api/fftoday/weekly-projections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | NFL week: 1-18, or 21-24 for the wild-card, divisional, conference and Super Bowl rounds. Omit for the site's current week. A week the site has not published is not_found.  |
| `limit` | number |  | Return only the top N players. Omit for the full list.  |
| `season` | number |  | Season year; requires week. Omit for the current season.  |
| `scoring` | string |  | Scoring preset: FFToday STD, HALF or PPR, or the ESPN, Yahoo, FFPC, Underdog, CBS Sports, NFL.com or NFFC default league scoring. Default PPR.  |
| `position` | string | yes | Position. The site posts no weekly defense or IDP projections.  |

## Details

This API returns weekly NFL player fantasy projections for a specified offensive position, including projected statistical lines, fantasy points, and editorial risk or upside notes. It requires a position code such as QB, RB, WR, or TE, and accepts optional parameters for season year, NFL week, scoring preset, and player limits.

### Use cases

- Display projected weekly fantasy points and stat lines inside a fantasy football lineup optimizer.
- Compare projected starter output across different scoring systems like standard, half-PPR, or full PPR.
- Flag weekly injury or performance concerns using editorial risk notes alongside projected point totals.
- Power automated start-or-sit recommendation tools for weekly fantasy matchups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fftoday/weekly-projections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position": "QB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return only the top N players. Omit for the full list. |
| `position` | string | Yes | Position. The site posts no weekly defense or IDP projections. |
| `scoring` | string | No | Scoring preset: FFToday STD, HALF or PPR, or the ESPN, Yahoo, FFPC, Underdog, CBS Sports, NFL.com or NFFC default league scoring. Default PPR. |
| `season` | number | No | Season year; requires week. Omit for the current season. |
| `week` | number | No | NFL week: 1-18, or 21-24 for the wild-card, divisional, conference and Super Bowl rounds. Omit for the site's current week. A week the site has not published is not_found. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 32,
  "observed_at_ms": 1798475947833,
  "players": [
    {
      "name": "Josh Allen",
      "opponent": "at DEN",
      "opponent_id": "DEN",
      "player_id": 16228,
      "player_url": "https://www.fftoday.com/stats/players/16228/Josh_Allen",
      "projected_points": 26.7,
      "rank_change": null,
      "risk": null,
      "stats": {
        "pass_att": 30,
        "pass_cmp": 19,
        "pass_ints": 1,
        "pass_tds": 1.5,
        "pass_yds": 240,
        "rush_att": 8,
        "rush_tds": 0.8,
        "rush_yds": 39
      },
      "team": "BUF",
      "upside": null
    }
  ],
  "position": "QB",
  "scoring": "PPR",
  "scoring_label": "FFToday PPR",
  "season": 2026,
  "source_url": "https://www.fftoday.com/rankings/playerwkproj.php?PosID=10&LeagueID=107644&order_by=FFPts&sort_order=DESC&cur_page=0",
  "total_count": 32,
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of players returned in the current response. |
| `players[].name` | Full name of the projected player. |
| `players[].team` | Three-letter abbreviation for the player's current NFL team. |
| `players[].opponent` | Display string indicating matchup location and opponent, such as 'at DEN' or 'vs. JAC'. |
| `players[].projected_points` | Total projected fantasy points for the week based on the selected scoring format. |
| `players[].risk` | Editorial note detailing player health or workload risk factors, or null if none. |
| `players[].stats.pass_yds` | Projected passing yards for the week. |
| `players[].stats.pass_tds` | Projected passing touchdowns for the week. |
| `players[].stats.rush_yds` | Projected rushing yards for the week. |
| `scoring_label` | Human-readable label of the active scoring rule preset, such as 'FFToday PPR'. |

### Notes

- Weekly projections do not cover team defense/special teams (DST) or individual defensive players (IDP).
- Use weeks 1–18 for the regular season, or 21–24 for the postseason (wild-card through Super Bowl rounds).
- If the requested week has not yet been published by the source site, the endpoint returns a not_found error.
- For full-year expectations rather than single-week matchups, query [fftoday/season-projections](season-projections.md) or check [fftoday/weekly-rankings](weekly-rankings.md).
- Data comes from FFToday NFL projections and rankings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fftoday/weekly-projections.json`](../../../catalog/models/fftoday/weekly-projections.json) · Store page: https://www.sandbase.ai/model/fftoday/weekly-projections
