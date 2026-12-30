# Cito Fortnite Player Tournaments API: pricing, parameters and code examples

`cito/fortnite-player-tournaments` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ffortnite-player-tournaments#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List one Fortnite competitive player's tournament placements and earnings, newest first.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-player-tournaments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-player-tournaments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/fortnite-player-tournaments", "player": "bugha"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/fortnite-player-tournaments', {'player': 'bugha'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/fortnite-player-tournaments", {
  "player": "bugha"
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
	result, err := c.Run(ctx, "cito/fortnite-player-tournaments", sandbase.Params{
		"player": "bugha",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/fortnite-player-tournaments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |
| `player` | string | yes | Player slug or id, such as bugha, from fortnite/search.  |

## Details

This API returns a list of competitive tournament records for a specified Fortnite player, sorted newest first. Each record includes the event name, date, region, final placement, and cash earnings. It requires a player slug or ID and supports offset-based pagination.

### Use cases

- Displaying a player's competitive tournament history on an esports profile page.
- Auditing historical prize money earnings for individual Fortnite competitors.
- Analyzing placement trends across different tournament series like FNCS.
- Filtering and comparing a player's performance across different competitive regions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/fortnite-player-tournaments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player": "bugha"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player` | string | Yes | Player slug or id, such as bugha, from fortnite/search. |
| `limit` | number | No | Rows to return, 1 to 100. |
| `offset` | number | No | Rows to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "hasMore": false,
  "limit": 1000,
  "offset": 0,
  "total": 436,
  "tournaments": [
    {
      "date": "2026-05-17T00:00:00.000Z",
      "earnings": 112.5,
      "name": "Duos FNCS Divisional Cups: Chapter 7 Season 2 - Week 4",
      "placement": 19,
      "region": "North America Central",
      "tournamentId": "fortnite-wiki:d77c7e2b33b062fe480e2099"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hasMore` | Whether more tournament records remain beyond the current offset. |
| `total` | Total count of competitive tournament entries recorded for this player. |
| `tournaments[].tournamentId` | Unique identifier for the tournament. |
| `tournaments[].name` | Full name of the tournament or competitive cup. |
| `tournaments[].date` | Tournament start date formatted as an ISO 8601 UTC timestamp. |
| `tournaments[].placement` | Final numerical placement achieved by the player in the tournament. |
| `tournaments[].earnings` | Cash prize amount earned by the player in USD. |
| `tournaments[].region` | Competitive server region where the tournament took place. |

### Notes

- Player slugs or IDs can be obtained using [cito/fortnite-search](fortnite-search.md).
- Pagination is controlled using the `limit` (1 to 100) and `offset` request parameters.
- Results are ordered in reverse chronological order based on the event date.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/fortnite-player-tournaments.json`](../../../catalog/models/cito/fortnite-player-tournaments.json) · Store page: https://www.sandbase.ai/model/cito/fortnite-player-tournaments
