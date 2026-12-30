# Cito Fortnite Pro Rankings API: pricing, parameters and code examples

`cito/fortnite-pro-rankings` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ffortnite-pro-rankings#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Rank Fortnite competitive players by Cito's power-ranking score from recent placements and earnings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-pro-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-pro-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/fortnite-pro-rankings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/fortnite-pro-rankings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/fortnite-pro-rankings", {});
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
	result, err := c.Run(ctx, "cito/fortnite-pro-rankings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/fortnite-pro-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |

## Details

This API returns global competitive Fortnite player rankings based on calculated Cito PR scores, which incorporate tournament placements and earnings. It accepts optional pagination parameters to page through ranked players.

### Use cases

- Display global and regional leaderboards for competitive Fortnite players.
- Track pro player performance trends across rolling 30, 90, 180, and 365-day windows.
- Lookup a player's current esports organization and competitive region.
- Compare player power-ranking scores against total career prize earnings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/fortnite-pro-rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows to return, 1 to 100. |
| `offset` | number | No | Rows to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "limit": 100,
  "offset": 0,
  "players": [
    {
      "account_id": "fortnite-wiki:L0WK3Y",
      "best_event_score": 2787.73,
      "calculated_at": "2026-12-28T11:35:11.413Z",
      "cito_pr_score": 505178.82,
      "confidence": "medium",
      "country": "Denmark",
      "current_org_slug": "2r-esport",
      "display_name": "L0WK3Y",
      "earnings_score": 704.53,
      "events_count": 643,
      "formula_version": "cito-pr-v1",
      "last_event_date": "2026-07-30T00:00:00.000Z",
      "player_id": "5463c7df-b7f2-48f4-a735-316043c57daf",
      "rank_global": 1,
      "rank_region": 1,
      "region": "Europe",
      "score_180d": 667.21,
      "score_30d": 0,
      "score_365d": 500734.46,
      "score_90d": 0,
      "score_key": "player:5463c7df-b7f2-48f4-a735-316043c57daf",
      "total_earnings": 24512.05,
      "tournament_score": 504474.29
    }
  ],
  "total": 424345
}
```

### Response fields

| Field | Meaning |
|---|---|
| `players[].display_name` | The competitive display name or handle of the player. |
| `players[].rank_global` | The player's worldwide ranking position based on their overall PR score. |
| `players[].rank_region` | The player's ranking position within their assigned competitive region. |
| `players[].cito_pr_score` | Composite power-ranking score calculated from placements and prize money. |
| `players[].total_earnings` | Total career tournament prize money recorded for the player in US dollars. |
| `players[].score_365d` | Points accumulated from tournament results within the trailing 365 days. |
| `players[].current_org_slug` | Slug identifying the esports organization the player currently represents. |
| `total` | Total count of ranked players available in the dataset. |

### Notes

- Pagination is handled using `limit` (accepts values between 1 and 100) and `offset` to traverse the list.
- Rolling interval metrics like `score_30d` and `score_90d` evaluate to 0 if the player has no recorded activity within that timeframe.
- Detailed tournament history and match data for a returned `player_id` can be retrieved using [cito/fortnite-player-profile](fortnite-player-profile.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/fortnite-pro-rankings.json`](../../../catalog/models/cito/fortnite-pro-rankings.json) · Store page: https://www.sandbase.ai/model/cito/fortnite-pro-rankings
