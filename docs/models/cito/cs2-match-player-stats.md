# Cito Cs2 Match Player Stats API: pricing, parameters and code examples

`cito/cs2-match-player-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcs2-match-player-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get every player's statistics on each map of one Counter-Strike 2 match as flat rows keyed by mapId, with CT-side and T-side splits (kills, deaths, ADR, KAST, rating) where Cito has them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-match-player-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-match-player-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cs2-match-player-stats", "match_id": "cs2-match-2401270"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cs2-match-player-stats', {'match_id': 'cs2-match-2401270'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cs2-match-player-stats", {
  "match_id": "cs2-match-2401270"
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
	result, err := c.Run(ctx, "cito/cs2-match-player-stats", sandbase.Params{
		"match_id": "cs2-match-2401270",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cs2-match-player-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | string | yes | Cito match id, such as cs2-match-2400788, from cs2/matches-upcoming, cs2/matches-past, cs2/event-matches or cs2/search.  |

## Details

The Cito Cs2 Match Player Stats API retrieves individual player performance statistics broken down by map for a Counter-Strike 2 match. It requires a Cito match identifier to return flat rows containing combat metrics, ratings, and map identifiers. Where recorded, statistics also include side-specific splits for CT and T rounds.

### Use cases

- Populate post-match scoreboards with individual player combat metrics for each map played.
- Evaluate player efficiency across maps by analyzing KAST, ADR, and overall performance ratings.
- Extract headshot counts and first-kill metrics to assess entry-fragging effectiveness.
- Aggregate per-map player data to calculate overall tournament or series averages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cs2-match-player-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"match_id": "cs2-match-2401270"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `match_id` | string | Yes | Cito match id, such as cs2-match-2400788, from cs2/matches-upcoming, cs2/matches-past, cs2/event-matches or cs2/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "hasNext": false,
  "limit": 20,
  "page": 1,
  "players": [
    {
      "adr": 95.94,
      "assists": 1,
      "deaths": 7,
      "firstDeaths": 0,
      "firstKills": 2,
      "headshotPercent": 0.4,
      "headshots": 6,
      "kast": 0.9333,
      "kills": 15,
      "mapId": "cs2-match-2401270-map-1",
      "playerId": "cs2-player-23100",
      "playerName": "C4LLM3SU3",
      "plusMinus": 8,
      "rating": 1.41,
      "teamId": "cs2-team-8840",
      "teamName": "Lynn Vision"
    }
  ],
  "total": 20,
  "totalPages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `players[].mapId` | Identifier for the specific map played within the match, formatted as a string. |
| `players[].playerId` | Unique Cito identifier for the player. |
| `players[].kills` | Total count of kills secured by the player on the specified map. |
| `players[].deaths` | Total count of deaths suffered by the player on the specified map. |
| `players[].adr` | Average damage dealt per round by the player on the specified map. |
| `players[].kast` | Percentage of rounds where the player had a kill, assist, survived, or was traded, represented as a decimal between 0 and 1. |
| `players[].headshotPercent` | Ratio of headshot kills to total kills, represented as a decimal between 0 and 1. |
| `players[].rating` | Overall performance rating assigned to the player for that map. |
| `players[].plusMinus` | Kill-to-death differential, calculated as kills minus deaths. |
| `total` | Total number of player-map statistical records available across all pages for the match. |

### Notes

- Valid `match_id` strings can be discovered via [cito/cs2-matches-past](cs2-matches-past.md) or [cito/cs2-search](cs2-search.md).
- Results are paginated, with pagination metadata provided in `page`, `totalPages`, `limit`, and `hasNext`.
- Each item in the `players` array represents a single player's performance on one individual map rather than an aggregated series total.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cs2-match-player-stats.json`](../../../catalog/models/cito/cs2-match-player-stats.json) · Store page: https://www.sandbase.ai/model/cito/cs2-match-player-stats
