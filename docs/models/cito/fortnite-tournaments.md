# Cito Fortnite Tournaments API: pricing, parameters and code examples

`cito/fortnite-tournaments` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ffortnite-tournaments#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List Fortnite competitive tournaments and cups with ids and region, for fortnite/tournament-leaderboard.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-tournaments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-tournaments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/fortnite-tournaments"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/fortnite-tournaments', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/fortnite-tournaments", {});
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
	result, err := c.Run(ctx, "cito/fortnite-tournaments", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/fortnite-tournaments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |

## Details

Returns a paginated catalog of competitive Fortnite tournaments, events, and cash cups. It accepts optional limit and offset parameters to page through records. Each tournament entry provides tournament identifiers, names, regions, and scheduling dates.

### Use cases

- Retrieve tournament IDs required to query [cito/fortnite-tournament-leaderboard](fortnite-tournament-leaderboard.md).
- List historical Fortnite competitive events partitioned by regional servers like Oceania or NA East.
- Audit past Battle Royale and Zero Build competitive cash cup schedules and dates.
- Build an archive of completed tournaments and their event status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/fortnite-tournaments" \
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
  "hasMore": true,
  "limit": 50,
  "offset": 0,
  "total": 18636,
  "tournaments": [
    {
      "confidenceScore": 0.65,
      "confidence_score": 0.65,
      "endDate": "2026-12-20T09:40:00.000Z",
      "entityType": "tournament",
      "entity_type": "tournament",
      "format": null,
      "id": "epic-epicgames-s44-trioscashcup-oce-s44-trioscashcup-event2round2-oce",
      "identifier_type": "cito_tournament_id",
      "isCompleted": true,
      "lastVerifiedAt": "2026-12-20T07:37:19.602Z",
      "last_verified": "2026-12-20T07:37:19.602Z",
      "name": "Trios Cash Cup Battle Royale",
      "organizer": null,
      "prizePool": null,
      "region": "Oceania",
      "startDate": "2026-12-20T07:00:00.000Z",
      "status": "completed",
      "tier": null,
      "tournamentId": "epic-epicgames-s44-trioscashcup-oce-s44-trioscashcup-event2round2-oce",
      "tournament_tier": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of tournament records available across all pages. |
| `hasMore` | Boolean indicating whether additional tournament records exist beyond the current page. |
| `tournaments[].id` | Unique string identifier for the tournament. |
| `tournaments[].name` | Official display name of the tournament or competitive cup. |
| `tournaments[].region` | Geographic competition region, such as Oceania or NA East. |
| `tournaments[].startDate` | ISO 8601 UTC timestamp indicating when the tournament began. |
| `tournaments[].endDate` | ISO 8601 UTC timestamp indicating when the tournament concluded. |
| `tournaments[].status` | Lifecycle status of the tournament, such as completed. |
| `tournaments[].isCompleted` | Boolean flag indicating whether the event has finished. |

### Notes

- Pagination is configured via the limit parameter (1 to 100 rows) and the offset parameter.
- This dataset reflects historical records up to June 2026, so recently hosted tournaments are not included.
- Use values from tournaments[].id or tournaments[].tournamentId to query event standings via [cito/fortnite-tournament-leaderboard](fortnite-tournament-leaderboard.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/fortnite-tournaments.json`](../../../catalog/models/cito/fortnite-tournaments.json) · Store page: https://www.sandbase.ai/model/cito/fortnite-tournaments
