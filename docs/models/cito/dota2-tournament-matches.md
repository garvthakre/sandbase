# Cito Dota2 Tournament Matches API: pricing, parameters and code examples

`cito/dota2-tournament-matches` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fdota2-tournament-matches#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List the series of one Dota 2 tournament, played and scheduled.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-tournament-matches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-tournament-matches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/dota2-tournament-matches", "tournament": "dreamleague-season-30"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/dota2-tournament-matches', {'tournament': 'dreamleague-season-30'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/dota2-tournament-matches", {
  "tournament": "dreamleague-season-30"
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
	result, err := c.Run(ctx, "cito/dota2-tournament-matches", sandbase.Params{
		"tournament": "dreamleague-season-30",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/dota2-tournament-matches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `tournament` | string | yes | Tournament id or slug, such as dreamleague-season-30, from dota2/tournaments or dota2/search.  |

## Details

This API returns the list of matches and series played or scheduled for a specific Dota 2 tournament. It requires a tournament identifier or slug and supports an optional limit parameter to control page size. Each record includes series details, competing teams, scores, stage names, and individual game entries.

### Use cases

- Displaying the full match schedule and stage brackets for a Dota 2 tournament.
- Fetching finished series scores and game winner IDs for tournament result tracking.
- Analyzing team pairings and progression across tournament qualifiers and playoffs.
- Feeding series metadata into match detail queries to retrieve game-specific statistics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/dota2-tournament-matches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tournament": "dreamleague-season-30"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `tournament` | string | Yes | Tournament id or slug, such as dreamleague-season-30, from dota2/tournaments or dota2/search. |
| `limit` | number | No | Rows to return, 1 to 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "hasNext": true,
  "limit": 100,
  "matches": [
    {
      "bestOf": 1,
      "games": [
        {
          "direScore": null,
          "direTeamId": null,
          "dotaMatchId": null,
          "draft_completed_at": null,
          "duration": null,
          "gameNumber": 1,
          "id": "1360447",
          "map_started_at": null,
          "matchId": "662804",
          "radiantScore": null,
          "radiantTeamId": null,
          "radiantWin": null,
          "result": 0,
          "winnerSide": null,
          "winnerTeamId": "54896"
        }
      ],
      "groupName": "Open Qualifier #1",
      "id": "662804",
      "matchNumber": 1,
      "matchResult": 1,
      "roundName": "Quarterfinals",
      "stageName": "Eastern Europe",
      "startsAt": "2026-10-09T14:00:00.000Z",
      "status": "completed",
      "team1": {
        "countryCode": "XB",
        "countryName": "CIS",
        "id": "25477",
        "name": "Nemiga Gaming",
        "slug": "nemiga-gaming",
        "tag": "Nemiga",
        "worldRanking": 59
      },
      "team1Id": "25477",
      "team1Name": "Nemiga Gaming",
      "team1Score": 0,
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
      "team2Score": 1,
      "tournament": {
        "currency": "USD",
        "endsAt": "2026-12-13T21:59:22.000Z",
        "id": "63202",
        "name": "DreamLeague Season 30",
        "prizePool": "750000",
        "slug": "dreamleague-season-30",
        "startsAt": "2026-10-09T14:00:00.000Z",
        "status": "completed"
      },
      "tournamentId": "63202",
      "tournamentName": "DreamLeague Season 30",
      "tournamentSlug": "dreamleague-season-30",
      "winnerTeamId": "54896"
    }
  ],
  "offset": 0,
  "page": 1,
  "total": 188,
  "totalPages": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].id` | Unique identifier for the series match. |
| `matches[].status` | Current state of the match, such as 'completed'. |
| `matches[].startsAt` | Scheduled start date and time for the match in ISO 8601 format. |
| `matches[].bestOf` | Maximum number of games scheduled for the series format (e.g., 1, 3, or 5). |
| `matches[].stageName` | Name of the tournament stage or regional bracket the match belongs to. |
| `matches[].team1.name` | Full display name of the first competing team. |
| `matches[].team1Score` | Total number of games won by the first team in the series. |
| `matches[].winnerTeamId` | Unique identifier of the team that won the series. |
| `matches[].games[].gameNumber` | Ordinal index of the game within the series, starting at 1. |
| `total` | Total count of matches recorded for the tournament across all pages. |

### Notes

- Tournament identifiers and slugs can be discovered using [cito/dota2-tournaments](dota2-tournaments.md) or [cito/dota2-search](dota2-search.md).
- The limit parameter accepts integer values from 1 to 100 to adjust the number of matches per page.
- Pagination is tracked using the offset, page, totalPages, and hasNext response fields.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/dota2-tournament-matches.json`](../../../catalog/models/cito/dota2-tournament-matches.json) · Store page: https://www.sandbase.ai/model/cito/dota2-tournament-matches
