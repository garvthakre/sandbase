# Cito Lol Player Stats API: pricing, parameters and code examples

`cito/lol-player-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Flol-player-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one League of Legends pro player's statistics: games, win rate, KDA, CS per minute, damage and vision.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-player-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-player-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/lol-player-stats", "player": "4c7afd31-3a18-4a75-a42c-5e56073a7923"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/lol-player-stats', {'player': '4c7afd31-3a18-4a75-a42c-5e56073a7923'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/lol-player-stats", {
  "player": "4c7afd31-3a18-4a75-a42c-5e56073a7923"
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
	result, err := c.Run(ctx, "cito/lol-player-stats", sandbase.Params{
		"player": "4c7afd31-3a18-4a75-a42c-5e56073a7923",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/lol-player-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `player` | string | yes | Player id or slug, such as faker, from lol/search.  |

## Details

This API returns aggregated performance metrics for an individual professional League of Legends player, including match records, KDA, farming averages, and multikills. It requires a single request parameter containing the player's identifier or slug.

### Use cases

- Display career win rates and game counts on professional player profile cards.
- Compare average KDA and CS totals across players in competitive analysis dashboards.
- Feed historical performance data into fantasy esports scoring algorithms.
- Assess player impact by reviewing average kills, deaths, and assists over recorded games.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/lol-player-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player": "4c7afd31-3a18-4a75-a42c-5e56073a7923"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player` | string | Yes | Player id or slug, such as faker, from lol/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "avgAssists": 4.8930952380952375,
  "avgCs": 304.85773809523806,
  "avgCsPerMin": 0,
  "avgDamage": 0,
  "avgDamagePerMin": 0,
  "avgDeaths": 2.369761904761905,
  "avgGold": 15083.429166666667,
  "avgGoldPerMin": 0,
  "avgKda": 4.054405706822063,
  "avgKills": 4.714880952380952,
  "avgVisionScore": 0,
  "coverage": {
    "detailedStatsGames": 0,
    "gamesFromGameData": 0,
    "gamesFromSplitHistory": 84,
    "note": "Record, kills, deaths, assists, CS and gold include older split history; damage, vision, per-minute rates, kill participation, first bloods and multikills co..."
  },
  "firstBloodRate": 0,
  "gamesPlayed": 84,
  "killParticipation": 0,
  "losses": 42,
  "pentaKills": 0,
  "quadraKills": 0,
  "tripleKills": 0,
  "winRate": 0.5,
  "wins": 42
}
```

### Response fields

| Field | Meaning |
|---|---|
| `gamesPlayed` | Total number of professional games included in the aggregated statistics. |
| `wins` | Total number of games won by the player. |
| `losses` | Total number of games lost by the player. |
| `winRate` | Ratio of games won to games played, expressed as a decimal from 0 to 1. |
| `avgKda` | Calculated average kill-death-assist ratio across recorded games. |
| `avgKills` | Average number of champion kills secured per game. |
| `avgDeaths` | Average number of deaths incurred per game. |
| `avgAssists` | Average number of kill assists recorded per game. |
| `avgCs` | Average total creep score (minions and monsters slain) per game. |
| `coverage.note` | Descriptive note detailing which statistics are supported by the underlying match data and historical splits. |

### Notes

- The required `player` parameter accepts a UUID string or a player slug, which can be looked up using [cito/lol-search](lol-search.md).
- Detailed metrics such as `avgDamage`, `avgVisionScore`, and `killParticipation` will return `0` if the player's recorded matches only exist in summary split history rather than detailed game logs.
- Match coverage details can be evaluated using the `coverage` object to check how many games included full game data versus split history.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/lol-player-stats.json`](../../../catalog/models/cito/lol-player-stats.json) · Store page: https://www.sandbase.ai/model/cito/lol-player-stats
