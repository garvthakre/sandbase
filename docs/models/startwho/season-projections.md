# StartWho NFL fantasy projections Season Projections API: pricing, parameters and code examples

`startwho/season-projections` · data API · StartWho NFL fantasy projections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/startwho-nfl-fantasy-projections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=startwho%2Fseason-projections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Season-long rankings for drafts or trades.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=startwho%2Fseason-projections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=startwho%2Fseason-projections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "startwho/season-projections", "position": "TE"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('startwho/season-projections', {'position': 'TE'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("startwho/season-projections", {
  "position": "TE"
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
	result, err := c.Run(ctx, "startwho/season-projections", sandbase.Params{
		"position": "TE",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/startwho/season-projections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Return only the first N players. Omit for the whole list.  |
| `scoring` | string |  | Scoring format: standard, half-point PPR or full PPR. Default PPR.  |
| `position` | string | yes | Position. FLX is RB/WR/TE, ALL is every position.  |

## Details

This API returns full-season fantasy football projections for offensive players (QB, RB, WR, and TE), including overall ranks, positional ranks, projected fantasy points, and value over replacement (VOR). Each player entry includes underlying betting prop lines and projected statistical breakdowns across categories like receptions, yards, and touchdowns. Requests can filter by position, scoring format, and result limit.

### Use cases

- Build pre-draft fantasy football cheat sheets and draft boards based on projected season totals and value over replacement.
- Evaluate long-term dynasty or season-long trade offers by comparing rest-of-season projected points across positions.
- Compare player fantasy expectations against sports betting consensus lines for player season totals.
- Calculate custom league draft values by exporting projected statistics across standard, half-PPR, and full-PPR formats.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/startwho/season-projections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 10, "position": "TE"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return only the first N players. Omit for the whole list. |
| `position` | string | Yes | Position. FLX is RB/WR/TE, ALL is every position. |
| `scoring` | string | No | Scoring format: standard, half-point PPR or full PPR. Default PPR. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "last_updated_at": "2026-12-28T13:00:36.756Z",
  "observed_at_ms": 1798478278366,
  "players": [
    {
      "name": "Trey McBride",
      "player_id": "Trey McBride",
      "position": "TE",
      "position_rank": 1,
      "projected_points": 231.3,
      "props": [
        {
          "bookmakers": [
            {
              "line": 98.5,
              "over_odds": -114,
              "sportsbook": "Consensus (Action Network)",
              "under_odds": -114
            }
          ],
          "ev_value": null,
          "line": 98.5,
          "model_value": 94.1,
          "odds": -114,
          "projected_points": 98.5,
          "prop_type": "receptions",
          "source": "vegas"
        }
      ],
      "rank": 8,
      "sources": [
        "Consensus (Action Network)"
      ],
      "team": "Arizona Cardinals",
      "vegas_percent": 100,
      "vor": 104
    }
  ],
  "position": "TE",
  "scoring": "PPR",
  "season": 2026,
  "source_url": "https://startwho.com/api/projections/season?sport=NFL&format=PPR&position=TE",
  "total_count": 14
}
```

### Response fields

| Field | Meaning |
|---|---|
| `players[].name` | Full name of the NFL player. |
| `players[].position_rank` | Projected ranking among players at the same position, starting at 1. |
| `players[].rank` | Overall projected fantasy rank across all tracked positions. |
| `players[].projected_points` | Total projected fantasy points for the full season based on the requested scoring format. |
| `players[].vor` | Value over replacement metric, measuring projected points above the baseline replacement player at that position. |
| `players[].props[].prop_type` | The statistical category for the prop line, such as 'receptions', 'receiving_yds', or 'receiving_tds'. |
| `players[].props[].line` | The betting line benchmark for the specific statistical prop. |
| `players[].props[].bookmakers[].over_odds` | American odds value for the over outcome on the prop line. |
| `last_updated_at` | ISO 8601 UTC timestamp indicating when the projections were last recalculated. |

### Notes

- Projections are available only for offensive skill positions (QB, RB, WR, TE); use 'FLX' to query combined flex positions (RB/WR/TE) or 'ALL' for every available position.
- The 'scoring' parameter accepts 'standard', 'half-point PPR', or 'PPR' (defaulting to 'PPR').
- For in-season weekly outlooks rather than full-season totals, check [startwho/projections](projections.md) or [startwho/ros-projections](ros-projections.md).
- Data comes from StartWho NFL fantasy projections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/startwho/season-projections.json`](../../../catalog/models/startwho/season-projections.json) · Store page: https://www.sandbase.ai/model/startwho/season-projections
