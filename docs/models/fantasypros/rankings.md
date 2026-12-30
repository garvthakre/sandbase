# FantasyPros NFL rankings and projections Rankings API: pricing, parameters and code examples

`fantasypros/rankings` · data API · FantasyPros NFL rankings and projections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fantasypros-nfl-rankings-and-projections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fantasypros%2Frankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Weekly start/sit rankings for a position (for example Week 3 PPR running backs), rest-of-season or draft consensus, or to find a player_id for the player function.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fantasypros%2Frankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fantasypros%2Frankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fantasypros/rankings", "position": "QB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fantasypros/rankings', {'position': 'QB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fantasypros/rankings", {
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
	result, err := c.Run(ctx, "fantasypros/rankings", sandbase.Params{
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

Same call via the path form: `POST /v1/api/fantasypros/rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | weekly: one game week (default). ros: rest of season. draft: preseason draft consensus (cheat sheet).  |
| `week` | number |  | NFL regular-season week, weekly type only. Omit for the current week. A week the site has not published yet is a not_found failure, never another week's data.  |
| `limit` | number |  | Return only the top N ranked players. Omit for the whole list (the API always sends it in full).  |
| `season` | number |  | Season year. Omit for the current season as the site reports it.  |
| `scoring` | string |  | Scoring format: standard, half-point PPR or full PPR. Default PPR.  |
| `position` | string | yes | FantasyPros position code. FLX is RB/WR/TE flex, OP is superflex (QB/RB/WR/TE), IDP is all defensive players, DST is team defense. ALL (overall) is published for ros and draft only.  |
| `expert_ids` | array |  | Restrict the consensus to these FantasyPros expert ids (the API's filters parameter). Omit for the site's default expert set.  |

## Details

Returns expert consensus rankings (ECR), projected points, and consensus dispersion metrics for NFL players by position and scoring format. It supports weekly, rest-of-season, and preseason draft rankings. At minimum, queries accept a position code and default to the current week and season in PPR scoring.

### Use cases

- Identify optimal weekly start and sit options based on expert consensus grades and projected fantasy points.
- Evaluate trade targets by comparing current weekly ranks against rest-of-season consensus rankings.
- Generate custom draft cheat sheets across standard, half-PPR, or full PPR formats.
- Lookup FantasyPros player IDs to fetch detailed player profiles in downstream requests.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fantasypros/rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position": "QB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `expert_ids` | array<number> | No | Restrict the consensus to these FantasyPros expert ids (the API's filters parameter). Omit for the site's default expert set. |
| `limit` | number | No | Return only the top N ranked players. Omit for the whole list (the API always sends it in full). |
| `position` | string | Yes | FantasyPros position code. FLX is RB/WR/TE flex, OP is superflex (QB/RB/WR/TE), IDP is all defensive players, DST is team defense. ALL (overall) is published for ros and draft only. |
| `scoring` | string | No | Scoring format: standard, half-point PPR or full PPR. Default PPR. |
| `season` | number | No | Season year. Omit for the current season as the site reports it. |
| `type` | string | No | weekly: one game week (default). ros: rest of season. draft: preseason draft consensus (cheat sheet). |
| `week` | number | No | NFL regular-season week, weekly type only. Omit for the current week. A week the site has not published yet is a not_found failure, never another week's data. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 67,
  "expert_ids": [
    317
  ],
  "last_updated": "12/27",
  "last_updated_at": "2026-12-27T17:58:28Z",
  "last_updated_ts": 1798394308,
  "observed_at_ms": 1798475794576,
  "players": [
    {
      "bye_week": 7,
      "cbs_id": "2181054",
      "ecr_delta": null,
      "eligibility": "QB",
      "filename": "josh-allen-qb.php",
      "game_kickoff_at": "2026-12-25T21:30:00Z",
      "game_kickoff_ts": 1798234200,
      "game_status": "closed",
      "image_url": "https://images.fantasypros.com/images/players/nfl/17298/headshot/210x210.png",
      "name": "Josh Allen",
      "note": null,
      "opponent": "at DEN",
      "opponent_id": "DEN",
      "ownership": {
        "avg": 99.8,
        "espn": 99.9,
        "yahoo": 100
      },
      "player_id": 17298,
      "player_url": "https://www.fantasypros.com/nfl/players/josh-allen-qb.php",
      "pos_rank": "QB1",
      "position": "QB",
      "positions": "QB",
      "projected_points": 21.8,
      "rank_ave": 1.18,
      "rank_ecr": 1,
      "rank_max": 2,
      "rank_min": 1,
      "rank_std": 0.39,
      "short_name": "J. Allen",
      "sportsdata_id": "3069db07-aa43-4503-ab11-2ae5c0002721",
      "start_sit_grade": "A+",
      "tag": null,
      "team": "BUF",
      "yahoo_id": "30977"
    }
  ],
  "position": "QB",
  "ranking_type": "weekly",
  "scoring": "PPR",
  "season": 2026,
  "source_url": "https://api.fantasypros.com/v2/json/nfl/2026/consensus-rankings?position=QB&scoring=PPR&type=weekly",
  "sport": "NFL",
  "total_count": 67,
  "total_experts": 35,
  "type_label": "Weekly",
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `players[].player_id` | Unique integer identifier for the player on FantasyPros. |
| `players[].rank_ecr` | Overall expert consensus rank position as an integer. |
| `players[].rank_ave` | Average ranking value calculated across all contributing experts. |
| `players[].rank_std` | Standard deviation of rankings across the included experts, measuring consensus agreement. |
| `players[].projected_points` | Projected fantasy points for the selected scoring format and week as a float. |
| `players[].start_sit_grade` | Letter grade representing weekly recommendation quality, such as A+ or A. |
| `players[].ownership.avg` | Average percentage of leagues where the player is currently rostered across tracked platforms. |
| `players[].game_kickoff_at` | Scheduled game kickoff time formatted as an ISO 8601 UTC timestamp string. |
| `total_experts` | Total number of expert rankers included in the aggregated consensus calculations. |
| `last_updated_at` | ISO 8601 UTC timestamp indicating when the consensus data was last refreshed. |

### Notes

- The endpoint does not use pagination; every ranked player for the chosen position is returned in a single array.
- Requesting a week that has not yet been published by FantasyPros returns a not_found error rather than falling back to previous weeks.
- Use player identifiers returned in `players[].player_id` with [fantasypros/player](player.md) to view full biographical information or [fantasypros/projections](projections.md) for raw statistical breakdown metrics.
- Data comes from FantasyPros NFL rankings and projections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fantasypros/rankings.json`](../../../catalog/models/fantasypros/rankings.json) · Store page: https://www.sandbase.ai/model/fantasypros/rankings
