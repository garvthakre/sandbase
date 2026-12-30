# Cito Lol Team Stats API: pricing, parameters and code examples

`cito/lol-team-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Flol-team-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one League of Legends team's statistics: record, win rate, game length and objective control.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-team-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-team-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/lol-team-stats", "team": "valerion"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/lol-team-stats', {'team': 'valerion'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/lol-team-stats", {
  "team": "valerion"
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
	result, err := c.Run(ctx, "cito/lol-team-stats", sandbase.Params{
		"team": "valerion",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/lol-team-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string | yes | Team slug, such as t1 or cloud9, from lol/search.  |

## Details

Returns aggregated performance statistics for a single League of Legends team, including match and game records, side-selection win rates, and objective metrics. Requests require a team slug identifier.

### Use cases

- Evaluating a team's overall match and individual game win rates across a season.
- Comparing team win-loss splits between blue side and red side.
- Analyzing early-game aggression through average kills, deaths, and first blood rates.
- Assessing game pacing and resource accumulation using average game duration and gold totals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/lol-team-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"team": "valerion"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `team` | string | Yes | Team slug, such as t1 or cloud9, from lol/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "avgDeathsPerGame": 13.43,
  "avgGameDuration": 1721,
  "avgGamesPerMatch": 2.21,
  "avgGoldPerGame": 60240,
  "avgKillsPerGame": 20,
  "blueLosses": 8,
  "blueWins": 31,
  "draws": 1,
  "firstBaronRate": null,
  "firstBloodRate": 38.36,
  "firstDragonRate": null,
  "firstTowerRate": null,
  "gameLosses": 21,
  "gameWinRate": 71.23,
  "gameWins": 52,
  "losses": 8,
  "redLosses": 13,
  "redWins": 21,
  "totalMatches": 33,
  "undecided": 0,
  "winRate": 75,
  "wins": 24
}
```

### Response fields

| Field | Meaning |
|---|---|
| `totalMatches` | Total number of series or matches played by the team. |
| `wins` | Total number of match series won by the team. |
| `winRate` | Match series win rate expressed as a percentage from 0 to 100. |
| `gameWins` | Total number of individual games won within match series. |
| `gameWinRate` | Individual game win rate expressed as a percentage from 0 to 100. |
| `blueWins` | Total number of individual game wins achieved while playing on the blue side. |
| `redWins` | Total number of individual game wins achieved while playing on the red side. |
| `avgGameDuration` | Average duration of a single game in seconds. |
| `avgGoldPerGame` | Average total gold earned per game across all team members. |
| `firstBloodRate` | Percentage of games in which the team secured the first kill, or null if unrecorded. |

### Notes

- Requires a valid team slug such as 't1' or 'cloud9', which can be retrieved via [cito/lol-search](lol-search.md).
- Objective tracking rates like `firstBaronRate`, `firstDragonRate`, and `firstTowerRate` can be `null` when data is unavailable for the team's matches.
- Side-specific win and loss counters apply to individual games rather than multi-game match series.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/lol-team-stats.json`](../../../catalog/models/cito/lol-team-stats.json) · Store page: https://www.sandbase.ai/model/cito/lol-team-stats
