# CBS Sports fantasy football Stats API: pricing, parameters and code examples

`cbssports/stats` · data API · CBS Sports fantasy football · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cbs-sports-fantasy-football.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cbssports%2Fstats#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Actual fantasy production: last week's football scores, this season to date, a past season's totals, or recent NBA fantasy basketball form.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cbssports%2Fstats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cbssports%2Fstats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cbssports/stats", "position": "QB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cbssports/stats', {'position': 'QB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cbssports/stats", {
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
	result, err := c.Run(ctx, "cbssports/stats", sandbase.Params{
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

Same call via the path form: `POST /v1/api/cbssports/stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | Current season only; omit for season totals. Football: a single NFL week 1-18; the site posts only the last completed week. Basketball: a scoring period; the site posts only the current one ("This Period"). Others are…  |
| `limit` | number |  | Return only the top N rows. Omit for the whole table.  |
| `sport` | string |  | football (default, NFL) or basketball (NBA). Positions, scoring and periods differ by sport; an option of the other sport is invalid_input.  |
| `period` | string |  | Basketball only, current season, without week: yesterday, the last 7/14/21/28 days, or the three-year averages (published before the season starts). Periods the site is not showing are not_found.  |
| `season` | number |  | Season year; an NBA season is labelled by the year it starts (2025 is 2025-26). Omit for the current season. The site posts the current and the two previous seasons (three before an NBA season starts); others are…  |
| `scoring` | string |  | Football only: PPR (a point per reception, the default) or STD (non-PPR). The site posts no half-PPR tables. Omit for basketball, whose tables use CBS points scoring.  |
| `position` | string | yes | Football: QB, RB, WR, TE, K or DST (team defense and special teams). Basketball: PG, SG, SF, PF, C, or G (guards) and F (forwards).  |

## Details

This API returns actual fantasy scoring totals, points-per-game averages, and detailed box score stat lines for top-performing players by position in NFL football or NBA basketball. Queries require a target position and can be configured with parameters for season year, scoring type, single weeks, or time periods.

### Use cases

- Checking season-to-date fantasy point totals and points-per-game averages for NFL positions.
- Reviewing box score and fantasy output from the most recently completed NFL week.
- Evaluating NBA player fantasy form over rolling windows such as the last 7, 14, or 28 days.
- Comparing historical player production and raw statistical totals across previous seasons.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cbssports/stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position": "QB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return only the top N rows. Omit for the whole table. |
| `period` | string | No | Basketball only, current season, without week: yesterday, the last 7/14/21/28 days, or the three-year averages (published before the season starts). Periods the site is not showing are not_found. |
| `position` | string | Yes | Football: QB, RB, WR, TE, K or DST (team defense and special teams). Basketball: PG, SG, SF, PF, C, or G (guards) and F (forwards). |
| `scoring` | string | No | Football only: PPR (a point per reception, the default) or STD (non-PPR). The site posts no half-PPR tables. Omit for basketball, whose tables use CBS points scoring. |
| `season` | number | No | Season year; an NBA season is labelled by the year it starts (2025 is 2025-26). Omit for the current season. The site posts the current and the two previous seasons (three before an NBA season starts); others are not_found. |
| `sport` | string | No | football (default, NFL) or basketball (NBA). Positions, scoring and periods differ by sport; an option of the other sport is invalid_input. |
| `week` | number | No | Current season only; omit for season totals. Football: a single NFL week 1-18; the site posts only the last completed week. Basketball: a scoring period; the site posts only the current one ("This Period"). Others are not_found. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 83,
  "observed_at_ms": 1798475805871,
  "period_label": "2026 (YTD)",
  "players": [
    {
      "fantasy_points": 407.6,
      "fantasy_points_per_game": 27.2,
      "name": "Josh Allen",
      "player_id": 2181054,
      "player_url": "https://www.cbssports.com/nfl/players/2181054/josh-allen/fantasy/",
      "position": "QB",
      "stats": {
        "gp": 15,
        "misc_fl": 1,
        "passing_att": 455,
        "passing_cmp": 293,
        "passing_int": 14,
        "passing_rate": 96.3,
        "passing_td": 27,
        "passing_yds": 3668,
        "passing_yds_per_g": 244.5,
        "rushing_att": 102,
        "rushing_avg": 5.1,
        "rushing_td": 12,
        "rushing_yds": 524
      },
      "team": "BUF"
    }
  ],
  "position": "QB",
  "scoring": "PPR",
  "season": 2026,
  "source_url": "https://www.cbssports.com/fantasy/football/stats/QB/2026/ytd/stats/ppr/",
  "sport": "NFL",
  "total_count": 83,
  "week": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of player records returned in the current response. |
| `period_label` | The human-readable time span for the data, such as '2026 (YTD)' or a specific week. |
| `players[].name` | The full name of the player. |
| `players[].player_id` | Unique CBS Sports numerical identifier for the player. |
| `players[].team` | Standard three-letter abbreviation of the player's team, such as 'BUF' or 'CIN'. |
| `players[].fantasy_points` | Total fantasy points accumulated during the period under the specified scoring system. |
| `players[].fantasy_points_per_game` | Average fantasy points scored per contest played. |
| `players[].stats.passing_yds` | Total passing yards accumulated over the selected period. |
| `scoring` | The scoring rule applied to calculate fantasy points, such as 'PPR' or 'STD'. |
| `season` | Four-digit year representing the season; NBA seasons use the start year. |

### Notes

- Omit week or period parameters to retrieve year-to-date season totals; weekly football stats are only available for the most recently completed week.
- Available historical data covers only the active season and the two preceding seasons; unposted weeks or invalid historical years return not_found errors.
- Sport-specific parameters cannot be mixed; for example, basketball does not support scoring or football positions, and football does not accept multi-day period strings.
- For forward-looking player values instead of realized production, consult [cbssports/projections](projections.md) and [cbssports/rankings](rankings.md).
- Data comes from CBS Sports fantasy football and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cbssports/stats.json`](../../../catalog/models/cbssports/stats.json) · Store page: https://www.sandbase.ai/model/cbssports/stats
