# NBA.com Games and Scores API: pricing, parameters and code examples

`nba/list-games` · data API · NBA.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nba-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nba%2Flist-games#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find game ids for get_game_box_score; today's date gives live scores (cached up to 5 minutes upstream).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nba%2Flist-games#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nba%2Flist-games#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nba/list-games", "date": "2026-10-29"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nba/list-games', {'date': '2026-10-29'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nba/list-games", {
  "date": "2026-10-29"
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
	result, err := c.Run(ctx, "nba/list-games", sandbase.Params{
		"date": "2026-10-29",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nba/list-games` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string | yes | Game date YYYY-MM-DD, US Eastern. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

Returns all NBA games scheduled on a single calendar date in US Eastern time. It requires a `date` string formatted as YYYY-MM-DD. The response includes game statuses, tip-off times, scores by period, team records, national broadcasters, and statistical game leaders.

### Use cases

- Look up game IDs to pass into detailed endpoints like [nba/get-game-box-score](get-game-box-score.md).
- Track live scores, current periods, and clock states for active games on the current date.
- Display daily scoreboards showing final scores and quarter-by-quarter points for past dates.
- Check national broadcast schedules and tip-off times for upcoming matchups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nba/list-games" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-10-29"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | Yes | Game date YYYY-MM-DD, US Eastern. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "date": "2026-10-29",
  "games": [
    {
      "away_team": {
        "city": "Cleveland",
        "losses": 2,
        "name": "Cavaliers",
        "period_scores": [
          {
            "period": 1,
            "period_type": "REGULAR",
            "score": 28
          }
        ],
        "score": 111,
        "slug": "cavaliers",
        "team_id": 1610612739,
        "tricode": "CLE",
        "wins": 3
      },
      "game_clock": null,
      "game_code": "20261029/CLEATL",
      "game_id": "0022600144",
      "game_label": null,
      "game_leaders": {
        "away": {
          "assists": 4,
          "jersey_num": "1",
          "name": "James Harden",
          "person_id": 201935,
          "points": 24,
          "position": "G",
          "rebounds": 5,
          "slug": "james-harden",
          "team_tricode": "CLE"
        },
        "home": {
          "assists": 2,
          "jersey_num": "17",
          "name": "Onyeka Okongwu",
          "person_id": 1630168,
          "points": 29,
          "position": "F-C",
          "rebounds": 12,
          "slug": "onyeka-okongwu",
          "team_tricode": "ATL"
        }
      },
      "game_sub_label": null,
      "game_time_et": "2026-10-29T20:00:00Z",
      "game_time_utc": "2026-10-30T00:00:00Z",
      "home_team": {
        "city": "Atlanta",
        "losses": 3,
        "name": "Hawks",
        "period_scores": [
          {
            "period": 1,
            "period_type": "REGULAR",
            "score": 16
          }
        ],
        "score": 114,
        "slug": "hawks",
        "team_id": 1610612737,
        "tricode": "ATL",
        "wins": 3
      },
      "is_neutral": false,
      "national_broadcasters": [
        "NBA TV"
      ],
      "period": 4,
      "regulation_periods": 4,
      "series_text": null,
      "status": 3,
      "status_text": "Final",
      "url": "https://www.nba.com/game/cle-vs-atl-0022600144"
    }
  ],
  "league_id": "00",
  "league_name": "National Basketball Association",
  "observed_at_ms": 1798475884827,
  "source_url": "https://www.nba.com/games?date=2026-10-29"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of games scheduled on the requested calendar date. |
| `games[].game_id` | Unique 10-digit string identifier for the game. |
| `games[].status_text` | Current progress or conclusion state of the game, such as 'Final' or scheduled tip-off time. |
| `games[].game_time_utc` | Scheduled game tip-off timestamp in ISO 8601 UTC format. |
| `games[].home_team.score` | Total points accumulated by the home team. |
| `games[].away_team.period_scores[].score` | Points scored by the away team in a specific quarter or overtime period. |
| `games[].game_leaders.home.points` | Point total achieved by the home team's top statistical leader. |
| `games[].national_broadcasters[]` | Names of television networks with national broadcasting rights for the game. |

### Notes

- The `date` parameter must strictly match the YYYY-MM-DD regex pattern and is interpreted in US Eastern time.
- Dates without scheduled games return an empty `games` array with `count` equal to 0.
- Scores for the current date reflect live game action cached up to 5 minutes upstream.
- Use the returned `game_id` to query full game statistics using [nba/get-game-box-score](get-game-box-score.md).
- Data comes from NBA.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nba/list-games.json`](../../../catalog/models/nba/list-games.json) · Store page: https://www.sandbase.ai/model/nba/list-games
