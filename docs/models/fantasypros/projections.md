# FantasyPros NFL rankings and projections API: pricing, parameters and code examples

`fantasypros/projections` · data API · FantasyPros NFL rankings and projections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fantasypros-nfl-rankings-and-projections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fantasypros%2Fprojections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Weekly projected points and stat lines for a position, or season-long projections with week 0.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fantasypros%2Fprojections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fantasypros%2Fprojections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fantasypros/projections", "position": "QB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fantasypros/projections', {'position': 'QB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fantasypros/projections", {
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
	result, err := c.Run(ctx, "fantasypros/projections", sandbase.Params{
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

Same call via the path form: `POST /v1/api/fantasypros/projections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | NFL week; 0 for the full-season projection. Omit for the current week. A week without projections yet is a not_found failure.  |
| `season` | number |  | Season year. Omit for the current season.  |
| `position` | string | yes | Position to project. FLX returns RB, WR and TE together.  |

## Details

This API returns consensus NFL fantasy projections for a specific position, including projected stat lines and projected fantasy point totals across standard, half-PPR, and full PPR scoring formats. It requires a position code such as QB or FLX, with optional parameters to specify the season year and week number.

### Use cases

- Retrieve weekly projected fantasy points and detailed passing or rushing stat lines for starting lineup decisions.
- Fetch season-long baseline projections by setting the week parameter to 0 for draft prep models.
- Compare projected scoring totals across standard, half-PPR, and PPR scoring formats for flex-eligible players.
- Identify which contributing expert IDs were included in a position's consensus projection.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fantasypros/projections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position": "QB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `position` | string | Yes | Position to project. FLX returns RB, WR and TE together. |
| `season` | number | No | Season year. Omit for the current season. |
| `week` | number | No | NFL week; 0 for the full-season projection. Omit for the current week. A week without projections yet is a not_found failure. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 71,
  "expert_ids": [
    71
  ],
  "observed_at_ms": 1798475793281,
  "players": [
    {
      "filename": "joe-burrow.php",
      "mfl_id": 14777,
      "name": "Joe Burrow",
      "player_id": 19196,
      "player_url": "https://www.fantasypros.com/nfl/players/joe-burrow.php",
      "points": {
        "half": 23.03,
        "ppr": 23.03,
        "std": 23.03
      },
      "position": "QB",
      "stats": {
        "2pt_tds": 0.1,
        "fumbles": 0.18,
        "pass_att": 36.36,
        "pass_cmp": 25.13,
        "pass_ints": 0.55,
        "pass_tds": 2.33,
        "pass_yds": 301.54,
        "pass_yds_300": 0,
        "pass_yds_400": 0,
        "points": 23.03,
        "points_half": 23.03,
        "points_ppr": 23.03,
        "ret_tds": 0,
        "rush_att": 2.97,
        "rush_tds": 0.21,
        "rush_yds": 12.98,
        "rush_yds_100": 0,
        "rush_yds_200": 0,
        "scrimage_yards_100": 0,
        "scrimage_yards_200": 0
      },
      "team": "CIN"
    }
  ],
  "positions": [
    "QB"
  ],
  "requested_position": "QB",
  "scoring_basis": "STD",
  "season": 2026,
  "source_url": "https://api.fantasypros.com/v2/json/nfl/2026/projections?position=QB",
  "sport": "NFL",
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of projected players returned for the specified position and week. |
| `expert_ids[]` | Numeric identifier of an analyst or expert whose projections contribute to the consensus. |
| `observed_at_ms` | Unix timestamp in milliseconds when the projection data was recorded. |
| `players[].player_id` | Unique FantasyPros identifier for the player. |
| `players[].points.half` | Projected fantasy points calculated using half-PPR scoring rules. |
| `players[].points.ppr` | Projected fantasy points calculated using full PPR (point per reception) scoring rules. |
| `players[].points.std` | Projected fantasy points calculated using standard non-PPR scoring rules. |
| `players[].stats.pass_yds` | Projected passing yards for the player. |
| `players[].stats.pass_tds` | Projected passing touchdowns for the player. |
| `week` | The NFL week number evaluated, where 0 indicates full-season projections. |

### Notes

- Omitting the week parameter defaults to the current NFL week; setting week to 0 returns full-season projections.
- Requesting a week that does not yet have published projections results in a not_found error.
- Use FLX as the position value to receive combined projections for RB, WR, and TE players.
- For consensus expert ranks instead of projected stat lines, use [fantasypros/rankings](rankings.md).
- Data comes from FantasyPros NFL rankings and projections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fantasypros/projections.json`](../../../catalog/models/fantasypros/projections.json) · Store page: https://www.sandbase.ai/model/fantasypros/projections
