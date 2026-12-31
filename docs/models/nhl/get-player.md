# NHL Stats & Standings Player Profile API: pricing, parameters and code examples

`nhl/get-player` · data API · NHL Stats & Standings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhl-stats-standings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhl%2Fget-player#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

When looking up a specific NHL player's profile and career statistics.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhl%2Fget-player#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhl%2Fget-player#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhl/get-player", "player_id": 8478402}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhl/get-player', {'player_id': 8478402})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhl/get-player", {
  "player_id": 8478402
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
	result, err := c.Run(ctx, "nhl/get-player", sandbase.Params{
		"player_id": 8478402,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhl/get-player` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `player_id` | number | yes | Numeric NHL player ID (e.g. 8478402 for Connor McDavid).  |

## Details

This endpoint returns biographical details, current team affiliation, and regular-season career totals for an individual NHL player. It requires a numeric player identifier as input. The response provides physical measurements, active status, position, and cumulative statistics like goals, assists, and games played.

### Use cases

- Populating player bio cards with jersey numbers, positions, and physical metrics on a sports website.
- Displaying lifetime regular-season scoring milestones and game totals on a player profile screen.
- Checking handedness and active playing status for lineup preparation or scouting reports.
- Fetching full profile information for individual skaters discovered through a team roster query.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhl/get-player" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player_id": 8478402}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player_id` | number | Yes | Numeric NHL player ID (e.g. 8478402 for Connor McDavid). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "birth_city": "Richmond Hill",
  "birth_country": "CAN",
  "birth_date": "1997-01-13",
  "career_assists": 869,
  "career_games_played": 834,
  "career_goals": 436,
  "career_points": 1305,
  "current_team_abbrev": "EDM",
  "first_name": "Connor",
  "height_in_inches": 74,
  "is_active": true,
  "last_name": "McDavid",
  "player_id": 8478402,
  "position": "C",
  "shoots_catches": "L",
  "sweater_number": 97,
  "weight_in_pounds": 190
}
```

### Response fields

| Field | Meaning |
|---|---|
| `player_id` | Unique numeric identifier for the NHL player. |
| `birth_date` | Player date of birth formatted as YYYY-MM-DD. |
| `current_team_abbrev` | Standard three-letter abbreviation of the player's current NHL club. |
| `is_active` | Boolean flag indicating whether the player is currently active in the league. |
| `position` | Abbreviation representing the player's primary position, such as 'C' for center. |
| `shoots_catches` | Dominant shooting or catching hand, represented as 'L' for left or 'R' for right. |
| `height_in_inches` | Player height measured in total inches. |
| `weight_in_pounds` | Player weight measured in pounds. |
| `career_points` | Total regular-season points accumulated over the player's career. |

### Notes

- You can obtain numeric player IDs by querying [nhl/get-team-roster](get-team-roster.md).
- Career statistic fields reflect regular-season games and exclude playoff totals.
- Physical attributes are formatted in imperial units: height in inches and weight in pounds.
- Data comes from NHL Stats & Standings and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhl/get-player.json`](../../../catalog/models/nhl/get-player.json) · Store page: https://www.sandbase.ai/model/nhl/get-player
