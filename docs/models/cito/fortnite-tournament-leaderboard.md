# Cito Fortnite Tournament Leaderboard API: pricing, parameters and code examples

`cito/fortnite-tournament-leaderboard` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ffortnite-tournament-leaderboard#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get the final leaderboard of one Fortnite tournament: placement, players, points and earnings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-tournament-leaderboard#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-tournament-leaderboard#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/fortnite-tournament-leaderboard", "tournament": "freshd-solo-cup-1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/fortnite-tournament-leaderboard', {'tournament': 'freshd-solo-cup-1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/fortnite-tournament-leaderboard", {
  "tournament": "freshd-solo-cup-1"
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
	result, err := c.Run(ctx, "cito/fortnite-tournament-leaderboard", sandbase.Params{
		"tournament": "freshd-solo-cup-1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/fortnite-tournament-leaderboard` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |
| `tournament` | string | yes | Tournament id, such as freshd-solo-cup-1, from fortnite/tournaments or fortnite/search.  |

## Details

This API returns the final leaderboard standings for a specific Fortnite tournament, including player ranks, points, and prize earnings. It requires a tournament identifier and supports optional limit and offset parameters for pagination.

### Use cases

- Displaying final placements and prize money distribution for a completed Fortnite tournament.
- Looking up a competitor's finishing rank and total points in a specific event.
- Aggregating player prize earnings across multiple regional tournaments.
- Exporting complete tournament placement records into an esports analytics database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/fortnite-tournament-leaderboard" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tournament": "freshd-solo-cup-1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `tournament` | string | Yes | Tournament id, such as freshd-solo-cup-1, from fortnite/tournaments or fortnite/search. |
| `limit` | number | No | Rows to return, 1 to 100. |
| `offset` | number | No | Rows to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "hasMore": false,
  "leaderboard": [
    {
      "accountId": "player_detiq",
      "data": null,
      "displayName": "deTiq",
      "earnings": "17.68",
      "kills": null,
      "matchesPlayed": null,
      "orgSlug": null,
      "points": "0",
      "rank": 1,
      "teamName": null,
      "wins": null
    }
  ],
  "limit": 100,
  "offset": 0,
  "total": 6
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hasMore` | Boolean indicating whether more leaderboard rows are available beyond the current page. |
| `total` | Total number of placement entries available for the tournament. |
| `leaderboard[].rank` | Final placement position of the participant, starting at 1. |
| `leaderboard[].accountId` | Unique account identifier for the player. |
| `leaderboard[].displayName` | In-game display name of the participant. |
| `leaderboard[].earnings` | Prize money awarded to the player, represented as a numeric string. |
| `leaderboard[].points` | Total tournament points earned, represented as a numeric string. |
| `leaderboard[].kills` | Total eliminations scored during the tournament, or null if not recorded. |
| `leaderboard[].matchesPlayed` | Total number of matches played by the participant, or null if not recorded. |

### Notes

- Tournament identifiers can be retrieved using [cito/fortnite-tournaments](fortnite-tournaments.md) or [cito/fortnite-search](fortnite-search.md).
- Pagination is controlled using the `limit` parameter (accepts 1 to 100) and `offset` to skip rows.
- Optional performance metrics such as `kills`, `wins`, `teamName`, and `matchesPlayed` frequently return as null depending on the tournament.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/fortnite-tournament-leaderboard.json`](../../../catalog/models/cito/fortnite-tournament-leaderboard.json) · Store page: https://www.sandbase.ai/model/cito/fortnite-tournament-leaderboard
