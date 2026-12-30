# NHL Stats & Standings Get Scoreboard API: pricing, parameters and code examples

`nhl/get-scoreboard` · data API · NHL Stats & Standings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhl-stats-standings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhl%2Fget-scoreboard#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

When checking NHL schedules, live scores, or final scores for a given date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhl%2Fget-scoreboard#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhl%2Fget-scoreboard#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhl/get-scoreboard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhl/get-scoreboard', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhl/get-scoreboard", {});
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
	result, err := c.Run(ctx, "nhl/get-scoreboard", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhl/get-scoreboard` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Optional date in YYYY-MM-DD format (defaults to today).  |

## Details

This API returns the list of NHL games, schedules, and scores for a specific calendar day. It accepts an optional date parameter in YYYY-MM-DD format and defaults to the current date when no value is provided. Responses include team abbreviations, venue locations, game state indicators, and relative dates for sequential browsing.

### Use cases

- Displaying daily final scores and ongoing match states on a sports dashboard.
- Presenting scheduled NHL start times in UTC for upcoming games.
- Building calendar navigation to browse past or future game slates using adjacent date pointers.
- Checking home and away score totals for a specific historical match date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhl/get-scoreboard" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Optional date in YYYY-MM-DD format (defaults to today). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "current_date": "2026-12-27",
  "games": [
    {
      "away_score": 1,
      "away_team": "PHI",
      "game_state": "OFF",
      "home_score": 3,
      "home_team": "CHI",
      "id": 2026020612,
      "start_time_utc": "2026-12-27T20:00:00Z",
      "venue": "United Center"
    }
  ],
  "next_date": "2026-12-28",
  "prev_date": "2026-12-26"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `current_date` | The date of the returned scoreboard in YYYY-MM-DD format. |
| `games[]` | List of NHL games scheduled or played on the current date. |
| `games[].id` | Unique integer identifier for the game. |
| `games[].game_state` | Current status code of the match, such as 'OFF' for finished games. |
| `games[].home_team` | Standard three-letter abbreviation for the home team. |
| `games[].away_team` | Standard three-letter abbreviation for the away team. |
| `games[].home_score` | Total goals scored by the home team. |
| `games[].away_score` | Total goals scored by the away team. |
| `games[].start_time_utc` | Scheduled game start time in ISO 8601 UTC format. |
| `games[].venue` | Name of the arena where the game is hosted. |

### Notes

- The `date` parameter must be provided in YYYY-MM-DD format; omitting it returns games for today.
- Use `prev_date` and `next_date` values to step forward or backward through game days without manual date calculation.
- To view broader league positions alongside daily match results, consult [nhl/get-standings](get-standings.md).
- Data comes from NHL Stats & Standings and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhl/get-scoreboard.json`](../../../catalog/models/nhl/get-scoreboard.json) · Store page: https://www.sandbase.ai/model/nhl/get-scoreboard
