# Cito Fortnite Top Earners API: pricing, parameters and code examples

`cito/fortnite-top-earners` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ffortnite-top-earners#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Rank Fortnite competitive players by career prize earnings, with wins, top-10 finishes and average placement.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-top-earners#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-top-earners#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/fortnite-top-earners"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/fortnite-top-earners', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/fortnite-top-earners", {});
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
	result, err := c.Run(ctx, "cito/fortnite-top-earners", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/fortnite-top-earners` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |

## Details

This API returns a ranking of competitive Fortnite players ordered by their cumulative career prize earnings. Each record contains player identity details along with career performance metrics like tournament counts, victories, and average placements. Requests accept an optional limit parameter to control the number of rows returned.

### Use cases

- Displaying an all-time prize money leaderboard for competitive Fortnite.
- Comparing win counts, top-10 finishes, and average placements among top-earning players.
- Identifying active esports team affiliations for leading competitive Fortnite players.
- Validating competitive Epic Games account IDs and career tournament earnings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/fortnite-top-earners" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows to return, 1 to 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "players": [
    {
      "avgPlacement": 18.55,
      "bestPlacement": 1,
      "confidenceScore": 1,
      "confidence_score": 1,
      "currentOrg": null,
      "currentOrgSlug": null,
      "display_name": "Bugha",
      "earnings_confidence": "high",
      "earnings_currency": "USD",
      "earnings_last_verified": "2026-06-14T09:08:40.368Z",
      "earnings_usd": 4234570.45,
      "entityType": "player",
      "entity_type": "player",
      "epic_account_id": "33f85e8ed7124d15ae29cfaf53340239",
      "firstPlaceCount": 43,
      "identityStatus": "verified_competitive",
      "identity_status": "verified_competitive",
      "ign": "Bugha",
      "nationality": null,
      "playerId": "c995e543-d2ad-46a8-8694-c48d03ab28af",
      "player_id": "c995e543-d2ad-46a8-8694-c48d03ab28af",
      "profile_completeness": 0.86,
      "rank": 1,
      "realName": "Kyle Giersdorf",
      "slug": "bugha",
      "top10Count": 286,
      "totalEarnings": 4234570.45,
      "tournamentCount": 436
    }
  ],
  "total": 100
}
```

### Response fields

| Field | Meaning |
|---|---|
| `players[].rank` | The player's leaderboard standing based on cumulative prize earnings, starting at 1. |
| `players[].display_name` | The public in-game name or competitive handle of the player. |
| `players[].realName` | The legal name of the player, or null if unlisted. |
| `players[].currentOrg` | The name of the esports organization the player currently represents, or null if free agent. |
| `players[].totalEarnings` | Total career tournament prize money earned, denominated in USD. |
| `players[].tournamentCount` | Total number of competitive tournaments the player has participated in. |
| `players[].firstPlaceCount` | Total number of tournament wins recorded by the player. |
| `players[].top10Count` | Total number of tournament finishes within the top 10 positions. |
| `players[].avgPlacement` | The career average finishing position across all tracked tournaments as a decimal value. |
| `total` | The total number of player entries represented in the leaderboard dataset. |

### Notes

- The limit parameter controls the number of returned players and accepts an integer value between 1 and 100.
- All monetary amounts in totalEarnings and earnings_usd are presented in USD.
- To look up specific individual competitors or their full event history, use [cito/fortnite-search](fortnite-search.md) and [cito/fortnite-player-profile](fortnite-player-profile.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/fortnite-top-earners.json`](../../../catalog/models/cito/fortnite-top-earners.json) · Store page: https://www.sandbase.ai/model/cito/fortnite-top-earners
