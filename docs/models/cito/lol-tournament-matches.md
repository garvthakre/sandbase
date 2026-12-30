# Cito Lol Tournament Matches API: pricing, parameters and code examples

`cito/lol-tournament-matches` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Flol-tournament-matches#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List the matches of one League of Legends tournament, played and scheduled.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-tournament-matches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-tournament-matches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/lol-tournament-matches", "tournament": "lol-off-nova-series-2026"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/lol-tournament-matches', {'tournament': 'lol-off-nova-series-2026'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/lol-tournament-matches", {
  "tournament": "lol-off-nova-series-2026"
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
	result, err := c.Run(ctx, "cito/lol-tournament-matches", sandbase.Params{
		"tournament": "lol-off-nova-series-2026",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/lol-tournament-matches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |
| `tournament` | string | yes | Tournament id, such as lol-off-nova-series-2026 or worlds-2025, from lol/search.  |

## Details

This API returns the list of scheduled and completed matches for a specific League of Legends tournament. It requires a tournament identifier, with optional pagination parameters to control the number of returned records.

### Use cases

- Displaying match schedules and tournament bracket progression for an active League of Legends event.
- Retrieving final match scores and winner slugs to update esports fantasy leagues.
- Collecting individual game durations and game IDs for detailed post-match analysis.
- Monitoring match completion statuses to trigger automated result notifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/lol-tournament-matches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tournament": "lol-off-nova-series-2026"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `tournament` | string | Yes | Tournament id, such as lol-off-nova-series-2026 or worlds-2025, from lol/search. |
| `limit` | number | No | Rows to return, 1 to 100. |
| `offset` | number | No | Rows to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "limit": 50,
  "matches": [
    {
      "blockName": "Playoffs",
      "endTime": null,
      "games": [
        {
          "duration": 1829,
          "gameId": "lol-off-nova2026-bo3-134818_g1",
          "gameNumber": 1,
          "winnerSlug": "vitality-rising-bees"
        }
      ],
      "matchId": "lol-off-nova2026-bo3-134818",
      "round": "Playoffs",
      "startTime": "2026-12-06T16:00:00.000Z",
      "state": "completed",
      "strategy": "Bo5",
      "team1": {
        "name": "Vitality Rising Bees",
        "score": 3,
        "slug": "vitality-rising-bees"
      },
      "team2": {
        "name": "SK Gaming Avarosa",
        "score": 0,
        "slug": "sk-gaming-avarosa"
      },
      "vodUrl": null,
      "winnerSlug": "vitality-rising-bees"
    }
  ],
  "offset": 0,
  "total": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].matchId` | Unique string identifier for the tournament match. |
| `matches[].state` | Current status of the match, such as 'completed'. |
| `matches[].strategy` | Match format defining the number of games, such as 'Bo3' or 'Bo5'. |
| `matches[].startTime` | Scheduled start date and time of the match in ISO 8601 UTC format. |
| `matches[].team1.score` | Total number of individual games won by the first team. |
| `matches[].winnerSlug` | Slug identifier of the team that won the overall match. |
| `matches[].games[].duration` | Length of the individual game expressed in seconds. |
| `total` | Total number of matches available for the specified tournament. |

### Notes

- Tournament IDs such as 'lol-off-nova-series-2026' can be discovered using [cito/lol-search](lol-search.md).
- Pagination is controlled using 'limit' (1 to 100 rows, defaults to 50 in responses) and 'offset'.
- Individual games within the 'games' array contain granular IDs that can be paired with [cito/lol-match](lol-match.md) for deeper game analysis.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/lol-tournament-matches.json`](../../../catalog/models/cito/lol-tournament-matches.json) · Store page: https://www.sandbase.ai/model/cito/lol-tournament-matches
