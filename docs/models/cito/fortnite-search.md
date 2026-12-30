# Cito Fortnite Search API: pricing, parameters and code examples

`cito/fortnite-search` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ffortnite-search#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Find a Fortnite competitive player, org or tournament by name, for the other fortnite capabilities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/fortnite-search", "q": "bugha"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/fortnite-search', {'q': 'bugha'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/fortnite-search", {
  "q": "bugha"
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
	result, err := c.Run(ctx, "cito/fortnite-search", sandbase.Params{
		"q": "bugha",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/fortnite-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Name to search for, such as bugha.  |

## Details

The Cito Fortnite Search API queries competitive Fortnite entities matching a text string. It accepts a search term and returns categorized lists of matching organizations, players, and tournaments. Each record provides unique identifiers and basic metadata required for downstream entity lookups.

### Use cases

- Resolve a competitive player's in-game name to their unique entity ID.
- Locate specific Fortnite tournament identifiers for querying match leaderboards.
- Look up esports organizations and their associated player rosters.
- Validate current player aliases and their active organization affiliations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/fortnite-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "bugha"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Name to search for, such as bugha. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "orgs": [],
  "players": [
    {
      "currentOrg": null,
      "currentOrgSlug": null,
      "id": "1c7cc297-58b0-4ea4-ba83-ef202952620a",
      "ign": "EDG bugha",
      "matchType": "current_ign",
      "matchedPreviousIgns": [],
      "nationality": null,
      "realName": null,
      "totalEarnings": 0,
      "type": "player"
    }
  ],
  "tournaments": [
    {
      "endDate": "2026-01-14T08:37:32.494Z",
      "id": "epic-epicgames-s13-bughathrowbackcup-eu-s13-bughathrowbackcup-eu-event2",
      "isCompleted": true,
      "name": "epicgames S13 BughaThrowbackCup EU",
      "prizePool": null,
      "region": "EU",
      "resultCount": 100,
      "startDate": "2026-01-14T08:37:32.494Z",
      "type": "tournament"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `orgs` | List of esports organizations matching the search query. |
| `players[].id` | Unique UUID assigned to the player entity. |
| `players[].ign` | Current in-game name displayed for the player. |
| `players[].currentOrg` | Name of the esports team or organization the player currently represents, or null if unaffiliated. |
| `players[].totalEarnings` | Total tournament prize money earned by the player in whole currency units. |
| `tournaments[].id` | Unique string identifier for the tournament event. |
| `tournaments[].name` | Official display name of the tournament. |
| `tournaments[].region` | Geographic competitive region code where the tournament is hosted, such as EU. |
| `tournaments[].startDate` | Timestamp indicating when the tournament began, in ISO 8601 format. |
| `tournaments[].isCompleted` | Boolean flag indicating whether the tournament has finished. |

### Notes

- Input requires a single text string passed in the 'q' parameter.
- Categories with no matches return an empty array rather than null or an omitted field.
- Use retrieved player IDs with [cito/fortnite-player-profile](fortnite-player-profile.md) and tournament IDs with [cito/fortnite-tournament-leaderboard](fortnite-tournament-leaderboard.md) to access detailed stats.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/fortnite-search.json`](../../../catalog/models/cito/fortnite-search.json) · Store page: https://www.sandbase.ai/model/cito/fortnite-search
