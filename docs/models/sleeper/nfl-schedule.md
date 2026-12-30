# Sleeper Nfl Schedule API: pricing, parameters and code examples

`sleeper/nfl-schedule` · data API · Sleeper · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sleeper.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sleeper%2Fnfl-schedule#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Bye weeks, and whether a team's game has started.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fnfl-schedule#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fnfl-schedule#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sleeper/nfl-schedule", "season": "2026", "week": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sleeper/nfl-schedule', {'season': '2026', 'week': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sleeper/nfl-schedule", {
  "season": "2026",
  "week": 10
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
	result, err := c.Run(ctx, "sleeper/nfl-schedule", sandbase.Params{
		"season": "2026",
		"week": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sleeper/nfl-schedule` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | Regular-season NFL week 1-18 to check. Defaults to Sleeper's current NFL week.  |
| `season` | string |  | Season year, default the current one. Pattern: ^20[0-9]{2}$.  |

## Details

This API returns the NFL schedule for a designated week, including scheduled matchups, game statuses, and kickoff flags. It also provides the list of teams on bye for that week alongside a mapping of every team's regular-season bye week. Inputs include an optional four-digit season year and a regular-season week number from 1 to 18.

### Use cases

- Check whether a team's game has kicked off to lock fantasy lineup changes.
- Identify all NFL teams on bye for a given week.
- Retrieve full-season bye week schedules for all NFL teams to plan roster depth.
- Track the operational progress of weekly matchups via game status flags.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sleeper/nfl-schedule" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"season": "2026", "week": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `season` | string | No | Season year, default the current one. Pattern: ^20[0-9]{2}$. |
| `week` | number | No | Regular-season NFL week 1-18 to check. Defaults to Sleeper's current NFL week. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bye_teams": [
    "CHI"
  ],
  "games": [
    {
      "away": "LAR",
      "date": "2026-11-15",
      "game_id": "202611001",
      "home": "ARI",
      "kicked_off": true,
      "status": "complete",
      "week": 10
    }
  ],
  "observed_at_ms": 1798478314375,
  "season": "2026",
  "season_type": "regular",
  "team_bye_weeks": [
    {
      "bye_week": 14,
      "team": "ARI"
    }
  ],
  "week": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `season` | The four-digit regular season year as a string. |
| `week` | The regular-season week number, between 1 and 18. |
| `bye_teams[]` | NFL team abbreviation for a team on a bye during the queried week. |
| `games[].game_id` | Unique string identifier for the scheduled game. |
| `games[].date` | Calendar date of the game formatted as YYYY-MM-DD. |
| `games[].status` | Current state of the game, such as pre_game, in_game, complete, or canceled. |
| `games[].kicked_off` | Boolean indicating whether the game has already started. |
| `games[].home` | Team abbreviation for the home team. |
| `games[].away` | Team abbreviation for the visiting team. |
| `team_bye_weeks[].bye_week` | The designated regular-season bye week number for the specified team. |

### Notes

- Game objects include the calendar date (`date`) but do not include specific kickoff times.
- If a requested season is not available in the system, the endpoint returns a not_found error.
- You can retrieve the current default NFL week and season parameters using the [sleeper/nfl-state](nfl-state.md) API.
- Data comes from Sleeper and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sleeper/nfl-schedule.json`](../../../catalog/models/sleeper/nfl-schedule.json) · Store page: https://www.sandbase.ai/model/sleeper/nfl-schedule
