# Cito Dota2 Search API: pricing, parameters and code examples

`cito/dota2-search` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fdota2-search#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Find the Cito id or slug of a Dota 2 team, player, tournament or match by name, for the other dota2 capabilities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/dota2-search", "q": "spirit"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/dota2-search', {'q': 'spirit'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/dota2-search", {
  "q": "spirit"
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
	result, err := c.Run(ctx, "cito/dota2-search", sandbase.Params{
		"q": "spirit",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/dota2-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Name to search for, such as spirit or yatoro.  |

## Details

The Cito Dota2 Search API performs text-based entity resolution across professional Dota 2 matches, players, teams, and tournaments. It accepts a search query string and returns categorized arrays of matching entities with their identifiers and metadata. Use this endpoint to retrieve IDs and slugs required by other Dota 2 endpoints.

### Use cases

- Resolve a Dota 2 team name to its ID or slug to query team-level performance statistics.
- Look up a pro player's unique identifier by their handle to track their match history.
- Find tournament IDs by competition name to fetch full event brackets and schedules.
- Search for specific matches involving a team to inspect scores and outcomes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/dota2-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "spirit"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Name to search for, such as spirit or yatoro. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "matches": [
    {
      "bestOf": 3,
      "groupName": null,
      "id": "dota-1ec0f8ce7fdd140f",
      "matchNumber": null,
      "matchResult": 1,
      "roundName": "League Play",
      "stageName": "Decider stage A",
      "startsAt": "2026-12-28T12:00:00.000Z",
      "status": "completed",
      "team1Id": "57510",
      "team1Name": "Spirit Academy",
      "team1Score": 0,
      "team2Id": "59142",
      "team2Name": "Team Synapse",
      "team2Score": 2,
      "tournamentId": "cito-esports-pro-circuit-season-5",
      "tournamentName": "Esports Pro Circuit Season 5",
      "tournamentSlug": "esports-pro-circuit-season-5",
      "winnerTeamId": "59142"
    }
  ],
  "players": [
    {
      "countryCode": "RU",
      "countryName": "Russia",
      "currentTeamId": "58939",
      "id": "338210",
      "name": "Spirit",
      "role": null,
      "slug": "spirit-4"
    }
  ],
  "teams": [
    {
      "countryCode": null,
      "countryName": null,
      "id": "spirit",
      "name": "Spirit",
      "slug": "spirit",
      "tag": null,
      "worldRanking": null
    }
  ],
  "tournaments": [
    {
      "currency": null,
      "endsAt": "2026-12-27T18:15:53.793Z",
      "id": "od-16564",
      "name": "League of Spirits",
      "prizePool": null,
      "slug": "league-of-spirits",
      "startsAt": "2026-11-24T18:06:58.537Z",
      "status": "live"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].id` | Unique identifier for the Dota 2 match, used in detailed match endpoints. |
| `matches[].startsAt` | Scheduled or actual match start timestamp formatted as an ISO 8601 UTC string. |
| `matches[].status` | Current state of the match, such as 'completed' or 'postponed'. |
| `matches[].winnerTeamId` | Unique identifier of the winning team, or null if the match has not concluded. |
| `players[].id` | Unique alphanumeric identifier for the player. |
| `players[].slug` | URL-friendly string slug identifying the player. |
| `players[].currentTeamId` | Unique identifier of the team the player is currently signed to, or null if unaffiliated. |
| `teams[].id` | Unique identifier for the team, used to fetch team statistics. |
| `tournaments[].id` | Unique identifier for the tournament or event. |
| `tournaments[].status` | Lifecycle status of the tournament, such as 'live'. |

### Notes

- The search query `q` performs fuzzy string matching against names and handles across all four entity types simultaneously.
- Fields such as `role`, `tag`, `countryCode`, and `worldRanking` return `null` when the data is unrecorded or unavailable.
- Use retrieved team IDs with [cito/dota2-team-stats](dota2-team-stats.md) or player IDs with [cito/dota2-player-stats](dota2-player-stats.md) for detailed analytics.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/dota2-search.json`](../../../catalog/models/cito/dota2-search.json) · Store page: https://www.sandbase.ai/model/cito/dota2-search
