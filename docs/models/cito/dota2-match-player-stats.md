# Cito Dota2 Match Player Stats API: pricing, parameters and code examples

`cito/dota2-match-player-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fdota2-match-player-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get every player's line in one Dota 2 series: hero, kills, deaths, assists, GPM, XPM, damage, tower damage and last hits at 10 minutes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-match-player-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-match-player-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/dota2-match-player-stats", "match_id": "664286"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/dota2-match-player-stats', {'match_id': '664286'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/dota2-match-player-stats", {
  "match_id": "664286"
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
	result, err := c.Run(ctx, "cito/dota2-match-player-stats", sandbase.Params{
		"match_id": "664286",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/dota2-match-player-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | string | yes | Dota 2 match id, such as 664286, from dota2/matches-upcoming, dota2/matches-past or dota2/search.  |

## Details

The Cito Dota2 Match Player Stats API retrieves detailed per-player performance data for each game within a specified Dota 2 match series. It requires a valid `match_id` string as input. The returned data includes combat stats, farm efficiency, benchmark percentiles, and early-game metrics.

### Use cases

- Displaying individual player scoreboards and hero picks for a completed Dota 2 match.
- Evaluating early-game laning phase performance using 10-minute last hit statistics.
- Benchmarking player efficiency metrics like GPM and XPM against standard percentiles.
- Aggregating warding and vision contribution data for competitive team analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/dota2-match-player-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"match_id": "664286"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `match_id` | string | Yes | Dota 2 match id, such as 664286, from dota2/matches-upcoming, dota2/matches-past or dota2/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "players": [
    {
      "accountId": "136829091",
      "assists": 8,
      "benchmarkPercentiles": {
        "gpm": 21.25693160813309,
        "heroDamage": 18.48428835489834,
        "heroHealing": 36.59889094269871,
        "kda": null,
        "lastHits": 70.79482439926062,
        "towerDamage": 45.10166358595194,
        "xpm": 10.90573012939002
      },
      "damagePerMinute": "269.77",
      "deaths": 13,
      "denies": 0,
      "gameId": "1365009",
      "gpm": 269,
      "healing": 1984,
      "heroDamage": 10575,
      "heroId": 58,
      "heroName": "Enchantress",
      "id": "803a3685-a9cf-43b8-8096-747fef1d1ca0",
      "isRadiant": true,
      "kda": "0.85",
      "killParticipation": 0.6111,
      "kills": 3,
      "lastHits": 112,
      "lastHitsAt10": 13,
      "matchId": "664286",
      "netWorth": 8552,
      "playerId": "dota-player-136829091",
      "playerName": "NongMon",
      "role": null,
      "teamId": "52570",
      "teamName": "1win",
      "towerDamage": 1441,
      "wardsKilled": 4,
      "wardsPlaced": 24,
      "xpm": 389
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `players[].heroName` | The plain-text name of the hero played by the player during the match. |
| `players[].kda` | The kill-death-assist ratio calculated as a string formatted to two decimal places. |
| `players[].killParticipation` | The fraction of the team's total kills that the player participated in, represented as a decimal between 0 and 1. |
| `players[].gpm` | Average gold per minute earned by the player as an integer. |
| `players[].xpm` | Average experience points per minute earned by the player as an integer. |
| `players[].lastHitsAt10` | The total number of lane creep or neutral last hits secured by the 10-minute mark. |
| `players[].heroDamage` | Total damage dealt to enemy heroes across the match as an integer. |
| `players[].damagePerMinute` | The average damage dealt to enemy heroes per minute of gameplay as a decimal string. |
| `players[].benchmarkPercentiles.gpm` | The player's gold per minute relative to performance benchmarks, expressed as a percentile float from 0 to 100. |
| `players[].isRadiant` | Boolean flag indicating whether the player was on the Radiant team (true) or Dire team (false). |

### Notes

- The required `match_id` can be found using [cito/dota2-matches-past](dota2-matches-past.md) or [cito/dota2-search](dota2-search.md).
- Each entry in the `players` list represents one player in a single map, identified by the combination of `gameId` and `accountId`.
- Certain fields like `benchmarkPercentiles.kda` or `role` may return `null` if the data was not calculated or assigned.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/dota2-match-player-stats.json`](../../../catalog/models/cito/dota2-match-player-stats.json) · Store page: https://www.sandbase.ai/model/cito/dota2-match-player-stats
