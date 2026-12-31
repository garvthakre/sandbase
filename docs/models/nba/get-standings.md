# NBA.com League Standings API: pricing, parameters and code examples

`nba/get-standings` · data API · NBA.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nba-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nba%2Fget-standings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For the standings table; past seasons work with the season parameter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nba%2Fget-standings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nba%2Fget-standings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nba/get-standings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nba/get-standings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nba/get-standings", {});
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
	result, err := c.Run(ctx, "nba/get-standings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nba/get-standings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `season` | string |  | NBA season as nba.com writes it, YYYY-YY (2026-27). Default: the season in progress today. Pattern: ^[0-9]{4}-[0-9]{2}$.  |
| `season_type` | string |  | stats.nba.com SeasonType. Default Regular Season.  |

## Details

This API returns complete NBA team standings for a specified season and season type. It provides team records, conference and division ranks, games back, scoring averages, and home/road splits. Requests accept optional parameters for season year and season type, defaulting to the active regular season.

### Use cases

- Render a current or historical NBA conference standings table in a sports app.
- Track team playoff seeding, division rankings, and games back throughout the regular season.
- Analyze team performance splits including home, road, and last-10-game records.
- Monitor active winning or losing streaks and point differentials across the league.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nba/get-standings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `season` | string | No | NBA season as nba.com writes it, YYYY-YY (2026-27). Default: the season in progress today. Pattern: ^[0-9]{4}-[0-9]{2}$. |
| `season_type` | string | No | stats.nba.com SeasonType. Default Regular Season. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "observed_at_ms": 1798475882467,
  "season": "2026-27",
  "season_type": "Regular Season",
  "source_url": "https://stats.nba.com/stats/leaguestandingsv3?GroupBy=conf&LeagueID=00&Season=2026-27&SeasonType=Regular%20Season&Section=overall",
  "teams": [
    {
      "city": "Boston",
      "clinch_indicator": null,
      "conference": "East",
      "conference_games_back": 0,
      "conference_record": "19-3",
      "current_streak": "W 11",
      "division": "Atlantic",
      "division_games_back": 0,
      "division_rank": 1,
      "division_record": "5-0",
      "home": "13-2",
      "last_10": "10-0",
      "league_games_back": 3.5,
      "league_rank": 4,
      "losses": 8,
      "name": "Celtics",
      "opp_points_per_game": 103.9,
      "playoff_rank": 1,
      "point_diff_per_game": 10.3,
      "points_per_game": 114.2,
      "record": "23-8",
      "road": "10-6",
      "slug": "celtics",
      "team_id": 1610612738,
      "url": "https://www.nba.com/team/1610612738/celtics",
      "win_pct": 0.742,
      "wins": 23
    }
  ],
  "url": "https://www.nba.com/standings"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of team records returned in the teams array, typically 30. |
| `season` | The NBA season identifier formatted as YYYY-YY, such as '2026-27'. |
| `teams[].team_id` | Unique integer identifier for the NBA franchise. |
| `teams[].playoff_rank` | The team's current ranking for playoff qualification within its conference. |
| `teams[].record` | Total regular season record formatted as 'wins-losses'. |
| `teams[].win_pct` | Team winning percentage expressed as a decimal between 0 and 1. |
| `teams[].conference_games_back` | Number of games behind the conference leader, expressed as an integer or float. |
| `teams[].current_streak` | Active streak indicating result direction ('W' for win, 'L' for loss) and count, such as 'W 11'. |
| `teams[].point_diff_per_game` | Average point differential per game (points scored minus opponent points allowed). |
| `teams[].clinch_indicator` | Playoff or division clinching status code, or null if not yet applicable. |

### Notes

- The 'season' parameter must match the 'YYYY-YY' pattern (for example, '2026-27').
- Fields like 'league_rank' and 'clinch_indicator' can return null depending on tiebreakers and the point in the season.
- To look up scheduled or completed matchups for teams in the standings, use [nba/list-games](list-games.md).
- Data comes from NBA.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nba/get-standings.json`](../../../catalog/models/nba/get-standings.json) · Store page: https://www.sandbase.ai/model/nba/get-standings
