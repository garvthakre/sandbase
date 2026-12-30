# Cito Lol Matches Upcoming API: pricing, parameters and code examples

`cito/lol-matches-upcoming` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Flol-matches-upcoming#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List scheduled professional League of Legends matches across every league (LCK, LPL, LEC, LCS and more), soonest first.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-matches-upcoming#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-matches-upcoming#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/lol-matches-upcoming"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/lol-matches-upcoming', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/lol-matches-upcoming", {});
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
	result, err := c.Run(ctx, "cito/lol-matches-upcoming", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/lol-matches-upcoming` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |

## Details

Returns a list of scheduled professional League of Legends fixtures across all covered leagues, ordered with the soonest matches first. The endpoint accepts an optional limit parameter to control the number of match records returned.

### Use cases

- Display an upcoming match ticker on an esports schedule or dashboard.
- Trigger automated match alert notifications ahead of scheduled start times.
- Monitor planned team matchups across major leagues such as LCK, LPL, LEC, and LCS.
- Obtain upcoming match identifiers to query detailed head-to-head records using related endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/lol-matches-upcoming" \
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
  "matches": [
    {
      "blockName": "Round 4",
      "endTime": null,
      "leagueId": "lol-legends_premier_league",
      "leagueName": "Legends Premier League",
      "leagueSlug": "legends_premier_league",
      "matchId": "lol-off-legends-premier-league-season-6-round-4-469d4c4b5527",
      "round": "Round 4",
      "startTime": "2026-12-28T19:00:00.000Z",
      "state": "unstarted",
      "strategy": "Bo3",
      "team1": {
        "code": null,
        "name": "Sawadika",
        "score": 0,
        "slug": "sawadika"
      },
      "team2": {
        "code": "BGT",
        "name": "BoostGate Esports",
        "score": 0,
        "slug": "bgt"
      },
      "tournamentId": "lol-off-legends-premier-league-season-6",
      "tournamentName": "Legends Premier League Season 6",
      "winnerSlug": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches` | Array of scheduled upcoming match fixtures. |
| `matches[].matchId` | Unique string identifier for the scheduled match. |
| `matches[].startTime` | Scheduled start date and time formatted as an ISO 8601 UTC timestamp. |
| `matches[].state` | Current status of the match, such as 'unstarted'. |
| `matches[].strategy` | Match format configuration, such as 'Bo3' for best-of-three series. |
| `matches[].leagueName` | Display name of the league hosting the match. |
| `matches[].tournamentName` | Full name of the tournament stage or season containing the match. |
| `matches[].team1.name` | Full name of the first competing team. |
| `matches[].team2.code` | Short abbreviation or ticker code for the second team, or null if unassigned. |
| `matches[].winnerSlug` | Identifier slug of the winning team, which is null for uncompleted matches. |

### Notes

- The 'limit' parameter accepts a number between 1 and 100 to specify the maximum number of matches returned.
- Unstarted matches have null values for 'endTime' and 'winnerSlug', with team scores initialized to 0.
- Use [cito/lol-matches-past](lol-matches-past.md) to retrieve completed fixtures or [cito/lol-match](lol-match.md) for detailed information on a specific match using its 'matchId'.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/lol-matches-upcoming.json`](../../../catalog/models/cito/lol-matches-upcoming.json) · Store page: https://www.sandbase.ai/model/cito/lol-matches-upcoming
