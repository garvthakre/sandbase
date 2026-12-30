# FFToday NFL projections and rankings Weekly Rankings API: pricing, parameters and code examples

`fftoday/weekly-rankings` · data API · FFToday NFL projections and rankings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fftoday-nfl-projections-and-rankings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fftoday%2Fweekly-rankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Weekly start/sit order for a position.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fftoday%2Fweekly-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fftoday%2Fweekly-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fftoday/weekly-rankings", "position": "QB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fftoday/weekly-rankings', {'position': 'QB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fftoday/weekly-rankings", {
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
	result, err := c.Run(ctx, "fftoday/weekly-rankings", sandbase.Params{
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

Same call via the path form: `POST /v1/api/fftoday/weekly-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | NFL week: 1-18, or 21-24 for the wild-card, divisional, conference and Super Bowl rounds. Omit for the site's current week. A week the site has not published is not_found.  |
| `limit` | number |  | Return only the top N players. Omit for the full list.  |
| `season` | number |  | Season year; requires week. Omit for the current season.  |
| `position` | string | yes | Position. DEF is team defense / special teams; DL, LB and DB are IDP.  |

## Details

This API returns FFToday staff weekly fantasy football player rankings for a specified position under Half-PPR scoring rules. Each record includes positional rank, tier, opponent, and editorial notes on upside or risk. Requests accept an optional position, season year, week number, and result limit.

### Use cases

- Determine weekly start/sit decisions for fantasy football rosters by position.
- Group players by positional tier to identify lineup substitution thresholds.
- Flag players with injury or performance risks using staff editorial notes.
- Analyze week-to-week rank movement and matchup difficulty for specific matchups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fftoday/weekly-rankings" \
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
| `season` | number | No | Season year; requires week. Omit for the current season. |
| `week` | number | No | NFL week: 1-18, or 21-24 for the wild-card, divisional, conference and Super Bowl rounds. Omit for the site's current week. A week the site has not published is not_found. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 32,
  "last_updated": "12/27/2026",
  "observed_at_ms": 1798475948845,
  "players": [
    {
      "name": "Josh Allen",
      "opponent": "at DEN",
      "opponent_id": "DEN",
      "player_id": 16228,
      "player_url": "https://www.fftoday.com/stats/players/16228/Josh_Allen",
      "rank": 1,
      "rank_change": null,
      "risk": null,
      "team": "BUF",
      "tier": 1,
      "upside": null
    }
  ],
  "position": "QB",
  "scoring": "HALF",
  "season": 2026,
  "source_url": "https://www.fftoday.com/rankings/playerwkrank.php?PosID=10",
  "total_count": 32,
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of player records returned in the current response. |
| `last_updated` | The date when the staff rankings were last updated, formatted as MM/DD/YYYY. |
| `scoring` | The fantasy scoring format applied to the rankings, which is Half-PPR (HALF). |
| `players[].rank` | The numeric ranking of the player at their position for the given week, starting at 1. |
| `players[].tier` | The assigned grouping tier for the player within their position. |
| `players[].team` | The three-letter abbreviation of the player's NFL team. |
| `players[].opponent` | The player's opponent for the week, indicating home (vs.) or away (at) status. |
| `players[].risk` | Editorial text detailing injury, workload, or matchup risk factors, or null if none. |
| `players[].upside` | Editorial text detailing positive potential outcomes, or null if none. |

### Notes

- Valid week values are 1-18 for the regular season and 21-24 for the postseason (wild-card through Super Bowl).
- Providing a season parameter requires also providing a week parameter; unpublished weeks return a not_found error.
- Valid position strings include offensive roles (such as QB, RB, WR, TE), DEF for team defense/special teams, and DL, LB, or DB for IDP leagues.
- For projected fantasy point totals rather than ordinal ranks, see [fftoday/weekly-projections](weekly-projections.md).
- Data comes from FFToday NFL projections and rankings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fftoday/weekly-rankings.json`](../../../catalog/models/fftoday/weekly-rankings.json) · Store page: https://www.sandbase.ai/model/fftoday/weekly-rankings
