# CBS Sports fantasy football Rankings API: pricing, parameters and code examples

`cbssports/rankings` · data API · CBS Sports fantasy football · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cbs-sports-fantasy-football.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cbssports%2Frankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start/sit rankings for a football position this week, football draft rankings, or NBA fantasy basketball roto rankings by position.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cbssports%2Frankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cbssports%2Frankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cbssports/rankings", "position": "QB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cbssports/rankings', {'position': 'QB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cbssports/rankings", {
  "position": "QB"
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
	result, err := c.Run(ctx, "cbssports/rankings", sandbase.Params{
		"position": "QB",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cbssports/rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | Football only: weekly (default), the current week, or draft, the preseason draft rankings. Omit for basketball, which posts one list.  |
| `limit` | number |  | Return only the top N rows. Omit for the whole table.  |
| `sport` | string |  | football (default, NFL) or basketball (NBA). Positions, scoring and periods differ by sport; an option of the other sport is invalid_input.  |
| `scoring` | string |  | Football only: PPR (a point per reception, the default) or STD (non-PPR). The site posts no half-PPR tables. Omit for basketball, whose rankings are roto.  |
| `position` | string | yes | Football: QB, RB, WR, TE, K, DST, FLX (top 150 RB/WR/TE, weekly only) or ALL (top 200, draft only). Basketball: G (guards), F (forwards), C (centers) or ALL (top 200).  |

## Details

This API returns CBS Sports fantasy rankings for football and basketball, including expert consensus ranks, individual analyst evaluations, and matchup or draft context. Requests specify the sport, positional list, scoring system, and whether to pull weekly matchup or preseason draft tables.

### Use cases

- Displaying weekly start-or-sit recommendations alongside opponent matchups for NFL rosters.
- Benchmarking draft board valuations and expert consensus rankings for preseason fantasy drafts.
- Comparing individual expert rankings across specific positional tiers.
- Fetching RotoWire fantasy basketball category rankings for guards, forwards, and centers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cbssports/rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position": "QB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return only the top N rows. Omit for the whole table. |
| `position` | string | Yes | Football: QB, RB, WR, TE, K, DST, FLX (top 150 RB/WR/TE, weekly only) or ALL (top 200, draft only). Basketball: G (guards), F (forwards), C (centers) or ALL (top 200). |
| `scoring` | string | No | Football only: PPR (a point per reception, the default) or STD (non-PPR). The site posts no half-PPR tables. Omit for basketball, whose rankings are roto. |
| `sport` | string | No | football (default, NFL) or basketball (NBA). Positions, scoring and periods differ by sport; an option of the other sport is invalid_input. |
| `type` | string | No | Football only: weekly (default), the current week, or draft, the preseason draft rankings. Omit for basketball, which posts one list. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "experts": [
    "Jamey Eisenberg"
  ],
  "last_updated_at": null,
  "last_updated_label": "Updated 1d ago",
  "observed_at_ms": 1798475804110,
  "players": [
    {
      "auction_value": null,
      "bye_week": null,
      "expert_ranks": [
        {
          "expert": "Jamey Eisenberg",
          "rank": 2
        }
      ],
      "name": "Josh Allen",
      "opponent": "at DEN",
      "player_id": 2181054,
      "player_url": "https://www.cbssports.com/nfl/players/2181054/josh-allen/fantasy/",
      "pos_rank": "QB1",
      "position": "QB",
      "rank_ecr": 1,
      "team": "BUF"
    }
  ],
  "position": "QB",
  "ranking_type": "weekly",
  "scoring": "PPR",
  "source_url": "https://www.cbssports.com/fantasy/football/rankings/ppr/QB/weekly/",
  "sport": "NFL",
  "total_count": 24,
  "total_experts": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of player records returned in the response array. |
| `experts[]` | The names of the analysts who contributed to the consensus rankings. |
| `players[].name` | The full name of the ranked player. |
| `players[].rank_ecr` | The player's consensus rank calculated across all participating experts. |
| `players[].pos_rank` | The player's position and relative rank within that position, such as 'QB1'. |
| `players[].opponent` | The upcoming weekly matchup and game location, such as 'at DEN', which is populated on weekly football rankings. |
| `players[].expert_ranks[].rank` | The individual integer ranking assigned to the player by a specific analyst. |
| `players[].player_id` | The unique numerical identifier for the player profile on CBS Sports. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the ranking data was retrieved. |

### Notes

- Mixing sport-specific inputs—such as applying football scoring formats or weekly types to basketball requests—results in an invalid input error.
- Draft rankings populate 'auction_value' and 'bye_week', whereas weekly rankings populate the 'opponent' field and set draft values to null.
- Pair ranking tables with projected stat totals via [cbssports/projections](projections.md) and historical performance logs via [cbssports/stats](stats.md).
- Data comes from CBS Sports fantasy football and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cbssports/rankings.json`](../../../catalog/models/cbssports/rankings.json) · Store page: https://www.sandbase.ai/model/cbssports/rankings
