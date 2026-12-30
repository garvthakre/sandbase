# Cito Dota2 Matches Upcoming API: pricing, parameters and code examples

`cito/dota2-matches-upcoming` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fdota2-matches-upcoming#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List scheduled professional Dota 2 series, soonest first, with tournament, stage and teams.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-matches-upcoming#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-matches-upcoming#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/dota2-matches-upcoming"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/dota2-matches-upcoming', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/dota2-matches-upcoming", {});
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
	result, err := c.Run(ctx, "cito/dota2-matches-upcoming", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/dota2-matches-upcoming` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |

## Details

This API retrieves scheduled professional Dota 2 fixtures sorted with the soonest upcoming series first. Each record includes match details such as participating teams, series format, scheduled start time, tournament identity, and competition stage. It accepts an optional request parameter to limit the number of fixture rows returned.

### Use cases

- Populate an upcoming match schedule or countdown widget on a Dota 2 community dashboard.
- Set up automated calendar alerts and notifications before a specific team begins play.
- Queue future match IDs to fetch live results or post-game data once the series starts.
- Display tournament fixture lists and upcoming stage brackets for esports fans.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/dota2-matches-upcoming" \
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
      "bestOf": 3,
      "games": [],
      "groupName": null,
      "id": "dota-4888331c82b231e3",
      "matchNumber": null,
      "matchResult": null,
      "roundName": "League Play",
      "stageName": "Playoffs",
      "startsAt": "2026-12-28T18:00:00.000Z",
      "status": "upcoming",
      "team1": {
        "countryCode": "XB",
        "countryName": "CIS",
        "id": "9623",
        "name": "Yellow Submarine",
        "slug": "yellow-submarine",
        "tag": "YeS",
        "worldRanking": 16
      },
      "team1Id": "9623",
      "team1Name": "Yellow Submarine",
      "team1Score": null,
      "team2": {
        "countryCode": "RS",
        "countryName": "Serbia",
        "id": "54896",
        "name": "Zero Tenacity",
        "slug": "zero-tenacity",
        "tag": "Z10",
        "worldRanking": 30
      },
      "team2Id": "54896",
      "team2Name": "Zero Tenacity",
      "team2Score": null,
      "tournament": {
        "currency": null,
        "endsAt": null,
        "id": "cito-cis-battle-5",
        "name": "CIS Battle 5",
        "prizePool": null,
        "slug": "cis-battle-5",
        "startsAt": "2026-12-14T08:00:00.000Z",
        "status": "live"
      },
      "tournamentId": "cito-cis-battle-5",
      "tournamentName": "CIS Battle 5",
      "tournamentSlug": "cis-battle-5",
      "winnerTeamId": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].id` | Unique string identifier for the upcoming match series. |
| `matches[].bestOf` | Total maximum games scheduled for the series, such as 3 for a best-of-three. |
| `matches[].startsAt` | Scheduled start date and time of the match in ISO 8601 UTC format. |
| `matches[].status` | Current progress state of the match, such as 'upcoming'. |
| `matches[].stageName` | Name of the tournament phase or bracket stage, such as 'Playoffs' or 'Main Event'. |
| `matches[].team1.name` | Display name of the first competing team. |
| `matches[].team1.worldRanking` | Numerical global ranking position of the first team, or null if unranked. |
| `matches[].team2.countryCode` | Two-letter regional or country code representing the second team, or null if unspecified. |
| `matches[].tournament.name` | Full name of the tournament hosting the match series. |
| `matches[].tournament.status` | Operational status of the overall tournament, such as 'live'. |

### Notes

- The request accepts a `limit` integer parameter between 1 and 100 to constrain the number of fixture rows returned.
- Fields such as `matchResult`, `winnerTeamId`, and individual game logs in `games` are typically null or empty arrays until the series has been played.
- To retrieve historical series outcomes and completed scores, query [cito/dota2-matches-past](dota2-matches-past.md).
- You can use the match identifier with [cito/dota2-match](dota2-match.md) to inspect detailed information for an individual series.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/dota2-matches-upcoming.json`](../../../catalog/models/cito/dota2-matches-upcoming.json) · Store page: https://www.sandbase.ai/model/cito/dota2-matches-upcoming
