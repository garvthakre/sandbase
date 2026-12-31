# NHL Stats & Standings Team Rankings API: pricing, parameters and code examples

`nhl/get-standings` · data API · NHL Stats & Standings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhl-stats-standings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhl%2Fget-standings#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

When checking NHL team records, points, goal differential, and division/conference rankings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhl%2Fget-standings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhl%2Fget-standings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhl/get-standings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhl/get-standings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhl/get-standings", {});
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
	result, err := c.Run(ctx, "nhl/get-standings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhl/get-standings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Optional date in YYYY-MM-DD format (defaults to current standings).  |
| `division` | string |  | Optional division filter ('Atlantic', 'Metropolitan', 'Central', 'Pacific').  |
| `conference` | string |  | Optional conference filter ('Eastern', 'Western', 'E', or 'W').  |

## Details

This API returns NHL league standings, including team win-loss records, point totals, goal metrics, current streaks, and league ranks. All query parameters are optional, allowing users to filter by conference, division, or historical date. When called with no parameters, it returns the current league-wide standings.

### Use cases

- Displaying up-to-date division and conference tables on sports media websites.
- Fetching historical standings snapshots from past dates to evaluate playoff races over time.
- Analyzing team performance metrics like goal differential and point percentages across divisions.
- Tracking active winning or losing streaks for teams entering upcoming matchups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhl/get-standings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `conference` | string | No | Optional conference filter ('Eastern', 'Western', 'E', or 'W'). |
| `date` | string | No | Optional date in YYYY-MM-DD format (defaults to current standings). |
| `division` | string | No | Optional division filter ('Atlantic', 'Metropolitan', 'Central', 'Pacific'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "standings": [
    {
      "conference": "Western",
      "division": "Pacific",
      "games_played": 40,
      "goal_differential": 37,
      "goals_against": 108,
      "goals_for": 145,
      "league_sequence": 1,
      "losses": 8,
      "ot_losses": 4,
      "point_pctg": 0.75,
      "points": 60,
      "streak_code": "W",
      "streak_count": 4,
      "team_abbrev": "EDM",
      "team_name": "Edmonton Oilers",
      "wins": 28
    }
  ],
  "standings_date_utc": "2026-12-28T16:21:45Z",
  "total_teams": 32
}
```

### Response fields

| Field | Meaning |
|---|---|
| `standings[].team_name` | The full name of the NHL franchise. |
| `standings[].league_sequence` | The team's overall numerical ranking across the entire league. |
| `standings[].points` | Total standings points accumulated by the team. |
| `standings[].point_pctg` | Point percentage calculated as points earned divided by total possible points. |
| `standings[].goal_differential` | The net difference between total goals scored and total goals allowed. |
| `standings[].streak_code` | Single-letter code indicating the type of active streak, such as 'W' for wins or 'L' for losses. |
| `standings[].streak_count` | The consecutive number of games in the team's active streak. |
| `standings_date_utc` | The UTC timestamp representing when the standings data was captured, in ISO 8601 format. |
| `total_teams` | The total count of teams included in the response. |

### Notes

- The optional `date` parameter must be formatted as YYYY-MM-DD; omitting it defaults to current standings.
- The `conference` filter accepts full names ('Eastern', 'Western') or single-letter abbreviations ('E', 'W').
- To view live or scheduled game results alongside standings, use [nhl/get-scoreboard](get-scoreboard.md).
- Data comes from NHL Stats & Standings and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhl/get-standings.json`](../../../catalog/models/nhl/get-standings.json) · Store page: https://www.sandbase.ai/model/nhl/get-standings
