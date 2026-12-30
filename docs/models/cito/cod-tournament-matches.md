# Cito Cod Tournament Matches API: pricing, parameters and code examples

`cito/cod-tournament-matches` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcod-tournament-matches#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List the matches of one Call of Duty tournament.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-tournament-matches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-tournament-matches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cod-tournament-matches", "tournament": "cod-1245"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cod-tournament-matches', {'tournament': 'cod-1245'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cod-tournament-matches", {
  "tournament": "cod-1245"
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
	result, err := c.Run(ctx, "cito/cod-tournament-matches", sandbase.Params{
		"tournament": "cod-1245",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cod-tournament-matches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tournament` | string | yes | Tournament id, such as cod-1245, from cod/tournaments.  |

## Details

This API retrieves match records for a specific Call of Duty tournament. It requires a tournament identifier, which can be discovered using the tournament listings endpoint. Each response entry provides match scheduling, series format, team scores, tournament stage information, and individual player performance statistics.

### Use cases

- Displaying the full match bracket and results for a specific Call of Duty tournament.
- Comparing individual player kill/death ratios and damage totals across tournament stages.
- Tracking game series scores and winning team slugs across grand finals and elimination matches.
- Aggregating match scheduling timestamps to populate esports tournament calendars.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cod-tournament-matches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tournament": "cod-1245"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `tournament` | string | Yes | Tournament id, such as cod-1245, from cod/tournaments. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "limit": 50,
  "matches": [
    {
      "bestOf": 7,
      "id": "9f8b725c-30f4-46f2-970e-180a1bf7a587",
      "matchDate": "2026-12-13T23:30:00.000Z",
      "matchId": "13493",
      "playerStats": [
        {
          "assists": 44,
          "damage": 11178,
          "deaths": 88,
          "kdRatio": 1.09,
          "kills": 96,
          "playerName": "04",
          "team": "paris-gentle-mates"
        }
      ],
      "round": "Grand Finals",
      "scheduledTime": "2026-12-13T23:30:00.000Z",
      "score": {
        "formatted": "4-1",
        "team1": 4,
        "team2": 1
      },
      "startsAt": "2026-12-13T23:30:00.000Z",
      "status": "completed",
      "team1": {
        "name": "FaZe Vegas",
        "score": 4,
        "shortName": "FV",
        "slug": "faze-vegas"
      },
      "team2": {
        "name": "Paris Gentle Mates",
        "score": 1,
        "shortName": "M8",
        "slug": "paris-gentle-mates"
      },
      "teams": {
        "team1": {
          "name": "FaZe Vegas",
          "score": 4,
          "shortName": "FV",
          "slug": "faze-vegas"
        },
        "team2": {
          "name": "Paris Gentle Mates",
          "score": 1,
          "shortName": "M8",
          "slug": "paris-gentle-mates"
        }
      },
      "tournament": {
        "game": "mw4",
        "name": "CDL Kickoff Pro-AM Tournament",
        "season": "2027",
        "stage": "playoffs",
        "stageName": "Grand Finals",
        "tier": "Tournament",
        "tournamentId": "cod-1245"
      },
      "winnerSlug": "faze-vegas"
    }
  ],
  "offset": 0,
  "total": 34
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].id` | Unique UUID assigned to the match record. |
| `matches[].bestOf` | The maximum number of games scheduled in the series, such as 5 or 7. |
| `matches[].round` | The tournament stage or bracket round name, such as Grand Finals or Winners Finals. |
| `matches[].startsAt` | The ISO 8601 timestamp indicating when the match was scheduled to begin. |
| `matches[].score.formatted` | The final series map score represented as a string formatted as team1-team2. |
| `matches[].team1.name` | The full display name of the first competing team. |
| `matches[].winnerSlug` | The slug identifier of the team that won the series. |
| `matches[].playerStats[].kdRatio` | The player's kill-to-death ratio across the match, expressed as a decimal. |
| `matches[].playerStats[].damage` | The total amount of damage dealt by the player during the match. |
| `total` | The total count of matches associated with the specified tournament. |

### Notes

- Input requires a valid tournament slug (such as `cod-1245`), which can be obtained via [cito/cod-tournaments](cod-tournaments.md).
- Responses include pagination metadata such as `limit`, `offset`, and `total`.
- Detailed post-match data for specific individual encounters can be referenced using [cito/cod-match](cod-match.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cod-tournament-matches.json`](../../../catalog/models/cito/cod-tournament-matches.json) · Store page: https://www.sandbase.ai/model/cito/cod-tournament-matches
