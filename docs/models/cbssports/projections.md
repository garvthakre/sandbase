# CBS Sports fantasy football Projections API: pricing, parameters and code examples

`cbssports/projections` · data API · CBS Sports fantasy football · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cbs-sports-fantasy-football.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cbssports%2Fprojections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

This week's or next week's projected points and stat lines for a football position, rest-of-season projections, or NBA fantasy basketball season and scoring-period projections.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cbssports%2Fprojections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cbssports%2Fprojections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cbssports/projections", "position": "QB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cbssports/projections', {'position': 'QB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cbssports/projections", {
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
	result, err := c.Run(ctx, "cbssports/projections", sandbase.Params{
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

Same call via the path form: `POST /v1/api/cbssports/projections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | weekly or ros (rest of season). Defaults to weekly for football and ros for basketball.  |
| `week` | number |  | Weekly type only. Football: NFL week 1-18; omit for the current week. The site posts the current and the next week; any other week is not_found. Basketball: a scoring period; the site posts the next two; omit for the…  |
| `limit` | number |  | Return only the top N rows. Omit for the whole table.  |
| `sport` | string |  | football (default, NFL) or basketball (NBA). Positions, scoring and periods differ by sport; an option of the other sport is invalid_input.  |
| `scoring` | string |  | Football only: PPR (a point per reception, the default) or STD (non-PPR). The site posts no half-PPR tables. Omit for basketball, whose tables use CBS points scoring.  |
| `position` | string | yes | Football: QB, RB, WR, TE, K or DST (team defense and special teams). Basketball: PG, SG, SF, PF, C, or G (guards) and F (forwards).  |

## Details

This API returns CBS Sports fantasy projections, including estimated fantasy points and detailed projected stat lines for up to 100 players by position. It requires a target position and optionally accepts sport selection (football or basketball), scoring format, projection timeframe, and specific week or scoring period.

### Use cases

- Evaluate weekly NFL lineup start/sit decisions using projected fantasy points and passing or rushing stats.
- Model rest-of-season trade values for fantasy football rosters under standard or PPR scoring rules.
- Incorporate NBA projected stat lines into daily fantasy optimization algorithms for upcoming scoring periods.
- Track position-level fantasy scoring expectations across upcoming NFL game weeks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cbssports/projections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position": "QB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return only the top N rows. Omit for the whole table. |
| `position` | string | Yes | Football: QB, RB, WR, TE, K or DST (team defense and special teams). Basketball: PG, SG, SF, PF, C, or G (guards) and F (forwards). |
| `scoring` | string | No | Football only: PPR (a point per reception, the default) or STD (non-PPR). The site posts no half-PPR tables. Omit for basketball, whose tables use CBS points scoring. |
| `sport` | string | No | football (default, NFL) or basketball (NBA). Positions, scoring and periods differ by sport; an option of the other sport is invalid_input. |
| `type` | string | No | weekly or ros (rest of season). Defaults to weekly for football and ros for basketball. |
| `week` | number | No | Weekly type only. Football: NFL week 1-18; omit for the current week. The site posts the current and the next week; any other week is not_found. Basketball: a scoring period; the site posts the next two; omit for the rest of the current period. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 63,
  "observed_at_ms": 1798475805934,
  "period_label": "Week 16 Proj",
  "players": [
    {
      "fantasy_points": 27.9,
      "fantasy_points_per_game": 27.9,
      "name": "Trevor Lawrence",
      "player_id": 2967185,
      "player_url": "https://www.cbssports.com/nfl/players/2967185/trevor-lawrence/fantasy/",
      "position": "QB",
      "stats": {
        "gp": 1,
        "misc_fl": 0.2,
        "passing_att": 30.8,
        "passing_cmp": 21.1,
        "passing_int": 0.6,
        "passing_rate": 115.4,
        "passing_td": 2.5,
        "passing_yds": 276,
        "passing_yds_per_g": 276,
        "rushing_att": 3.8,
        "rushing_avg": 4.6,
        "rushing_td": 0.3,
        "rushing_yds": 17.3
      },
      "team": "JAC"
    }
  ],
  "position": "QB",
  "projection_type": "weekly",
  "scoring": "PPR",
  "season": 2026,
  "source_url": "https://www.cbssports.com/fantasy/football/stats/QB/2026/tp/projections/ppr/",
  "sport": "NFL",
  "total_count": 63,
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of player projections returned in the current response. |
| `period_label` | Human-readable description of the projection period, such as 'Week 16 Proj'. |
| `players[].name` | Full name of the projected player. |
| `players[].player_id` | CBS Sports unique numeric identifier for the player. |
| `players[].fantasy_points` | Total projected fantasy points for the selected scoring format and period. |
| `players[].stats.passing_yds` | Projected passing yards for the period. |
| `players[].stats.passing_td` | Projected passing touchdowns for the period. |
| `players[].stats.rushing_yds` | Projected rushing yards for the period. |
| `players[].team` | Three-letter team abbreviation representing the player's team. |
| `scoring` | Scoring system applied to the projection, such as PPR or STD. |

### Notes

- Weekly projections are available only for the current and immediately following week/period; requesting other weeks returns a not_found error.
- Football scoring supports PPR (default) and STD, whereas basketball uses CBS points scoring and ignores the scoring parameter.
- Results can be trimmed using the limit parameter, which caps output to the top N projected players.
- For actual historical performance rather than future projections, query [cbssports/stats](stats.md).
- Data comes from CBS Sports fantasy football and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cbssports/projections.json`](../../../catalog/models/cbssports/projections.json) · Store page: https://www.sandbase.ai/model/cbssports/projections
