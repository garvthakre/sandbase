# FantasyData NFL rankings API: pricing, parameters and code examples

`fantasydata/rankings` · data API · FantasyData NFL rankings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fantasydata-nfl-rankings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fantasydata%2Frankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

This week's start/sit order or projected points for a position from FantasyData, for example half-PPR running backs or the kicker ranking.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fantasydata%2Frankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fantasydata%2Frankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fantasydata/rankings", "position": "ALL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fantasydata/rankings', {'position': 'ALL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fantasydata/rankings", {
  "position": "ALL"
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
	result, err := c.Run(ctx, "fantasydata/rankings", sandbase.Params{
		"position": "ALL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fantasydata/rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `scoring` | string |  | Standard, half-point PPR or full PPR. Default PPR, or STD for IDP, DL, LB and DB, which the site ranks in standard scoring only.  |
| `position` | string | yes | ALL is the overall ranking across offensive positions and kickers; IDP is all individual defensive players; DST is team defenses.  |

## Details

Returns weekly NFL fantasy rankings and projected points for a selected position and scoring system. The API requires the target player position and accepts an optional scoring format, returning data for the current NFL week only.

### Use cases

- Determine weekly start/sit decisions by checking player projected fantasy points.
- Evaluate position-specific depth charts using half-PPR running back rankings.
- Rank weekly streaming kickers and team defenses for fantasy matchups.
- Import current-week individual defensive player (IDP) projections into a fantasy roster tool.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fantasydata/rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position": "ALL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `position` | string | Yes | ALL is the overall ranking across offensive positions and kickers; IDP is all individual defensive players; DST is team defenses. |
| `scoring` | string | No | Standard, half-point PPR or full PPR. Default PPR, or STD for IDP, DL, LB and DB, which the site ranks in standard scoring only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "observed_at_ms": 1798475808004,
  "players": [
    {
      "name": "Jahmyr Gibbs",
      "opponent_id": "NYG",
      "player_id": 23200,
      "player_url": "https://fantasydata.com/nfl/jahmyr-gibbs-fantasy/23200",
      "pos_rank": "RB1",
      "position": "RB",
      "projected_points": 26.7,
      "rank": 1,
      "team": "DET"
    }
  ],
  "position": "ALL",
  "scoring": "PPR",
  "source_url": "https://fantasydata.com/nfl/ppr-rankings",
  "sport": "NFL",
  "total_count": null,
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of player records returned in the current response. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the ranking data was fetched. |
| `players[].player_id` | The unique numeric identifier for the player in FantasyData's system. |
| `players[].name` | The full name of the NFL player. |
| `players[].team` | The standard abbreviation of the player's NFL team. |
| `players[].opponent_id` | The team abbreviation of the opponent faced in the current week. |
| `players[].rank` | The player's overall rank integer among the filtered list. |
| `players[].pos_rank` | The player's ranking within their specific position, such as RB1 or QB1. |
| `players[].projected_points` | The projected fantasy points for the week as a float or integer. |
| `week` | The active NFL regular season or postseason week number for these projections. |

### Notes

- Rankings are available exclusively for the active NFL week; historical weeks cannot be requested.
- Defensive positions (IDP, DL, LB, DB) only support standard scoring ('STD'), while offensive positions default to 'PPR' unless half-point or standard scoring is requested.
- Results are capped at a maximum of 100 rows, and 'total_count' returns null when the full list exceeds this limit.
- Data comes from FantasyData NFL rankings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fantasydata/rankings.json`](../../../catalog/models/fantasydata/rankings.json) · Store page: https://www.sandbase.ai/model/fantasydata/rankings
