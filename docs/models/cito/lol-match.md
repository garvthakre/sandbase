# Cito Lol Match API: pricing, parameters and code examples

`cito/lol-match` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Flol-match#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one League of Legends match: teams, score, format, tournament and its games.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-match#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-match#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/lol-match", "match_id": "lol-off-nova2026-bo3-134818"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/lol-match', {'match_id': 'lol-off-nova2026-bo3-134818'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/lol-match", {
  "match_id": "lol-off-nova2026-bo3-134818"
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
	result, err := c.Run(ctx, "cito/lol-match", sandbase.Params{
		"match_id": "lol-off-nova2026-bo3-134818",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/lol-match` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | string | yes | League of Legends match id, such as lol-off-nova2026-bo3-134818, from lol/matches-upcoming, lol/matches-past or lol/search.  |

## Details

The Cito Lol Match API retrieves details for a single League of Legends series using its unique match ID. It returns team names, final scores, series formats, tournament context, and scheduling timestamps.

### Use cases

- Displaying series scores and the winning team on an esports match details page.
- Checking the scheduling time and completion state of a League of Legends fixture.
- Categorizing matches by tournament stage such as group rounds or playoffs.
- Retrieving team slugs and match identifiers to chain requests into player-level statistics endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/lol-match" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"match_id": "lol-off-nova2026-bo3-134818"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `match_id` | string | Yes | League of Legends match id, such as lol-off-nova2026-bo3-134818, from lol/matches-upcoming, lol/matches-past or lol/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "blockName": "Playoffs",
  "endTime": null,
  "firstInGameAt": null,
  "gameCount": 3,
  "gamesAvailable": true,
  "leagueId": "lol-nova_series",
  "leagueName": "Nova Series",
  "leagueSlug": "nova_series",
  "matchId": "lol-off-nova2026-bo3-134818",
  "round": "Playoffs",
  "startTime": "2026-12-06T16:00:00.000Z",
  "startTimeType": "scheduled",
  "state": "completed",
  "strategy": "Bo5",
  "team1": {
    "name": "Vitality Rising Bees",
    "score": 3,
    "shortName": "VRB",
    "slug": "vitality-rising-bees"
  },
  "team2": {
    "name": "SK Gaming Avarosa",
    "score": 0,
    "shortName": null,
    "slug": "sk-gaming-avarosa"
  },
  "tournamentId": "lol-off-nova-series-2026",
  "vodUrl": null,
  "winnerSlug": "vitality-rising-bees"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matchId` | Unique string identifier for the League of Legends match. |
| `state` | Current progress status of the match, such as completed. |
| `strategy` | Series format rules determining the number of games, such as Bo5 or Bo3. |
| `startTime` | Scheduled match start time represented as an ISO 8601 UTC timestamp. |
| `gameCount` | Total number of games played in the series. |
| `team1.name` | Full display name of the first competing team. |
| `team1.score` | Number of games won by the first team in the series. |
| `winnerSlug` | URL-friendly slug of the team that won the match. |
| `leagueName` | Display name of the professional league hosting the match. |
| `tournamentId` | Identifier for the specific tournament containing this match. |

### Notes

- Requires a valid `match_id`, which can be retrieved from [cito/lol-matches-past](lol-matches-past.md) or [cito/lol-matches-upcoming](lol-matches-upcoming.md).
- Timestamps use the ISO 8601 UTC format, but fields such as `endTime`, `firstInGameAt`, and `vodUrl` can be null.
- To retrieve in-depth performance numbers for each participant in a series, pass the ID to [cito/lol-match-player-stats](lol-match-player-stats.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/lol-match.json`](../../../catalog/models/cito/lol-match.json) · Store page: https://www.sandbase.ai/model/cito/lol-match
