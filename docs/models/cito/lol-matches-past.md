# Cito Lol Matches Past API: pricing, parameters and code examples

`cito/lol-matches-past` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Flol-matches-past#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List completed professional League of Legends matches, newest first, with each team's score and the winner.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-matches-past#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-matches-past#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/lol-matches-past"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/lol-matches-past', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/lol-matches-past", {});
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
	result, err := c.Run(ctx, "cito/lol-matches-past", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/lol-matches-past` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `league` | string |  | League id or slug to keep, such as lol-lck.  |
| `offset` | number |  | Rows to skip, for the next page.  |

## Details

This endpoint returns completed professional League of Legends matches ordered from newest to oldest, including scores, participant teams, and the declared winner. It accepts optional filter parameters for a specific league identifier as well as offset and limit parameters for pagination. All parameters are submitted within the request body.

### Use cases

- Display recent professional League of Legends match results and scores on an esports dashboard.
- Track historical head-to-head records and series outcomes between specific competitive teams.
- Audit tournament stage outcomes across regional leagues such as LCK or EMEA.
- Ingest final series results to calculate team win-loss standings over the course of a competitive season.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/lol-matches-past" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league` | string | No | League id or slug to keep, such as lol-lck. |
| `limit` | number | No | Rows to return, 1 to 100. |
| `offset` | number | No | Rows to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "hasMore": true,
  "matches": [
    {
      "blockName": "Round 4",
      "endTime": null,
      "gameCount": 0,
      "matchId": "lol-off-legends-premier-league-season-6-round-4-44856af50365",
      "round": "Round 4",
      "startTime": "2026-12-28T13:00:00.000Z",
      "state": "completed",
      "strategy": "Bo3",
      "teams": [
        {
          "name": "WLGaming",
          "outcome": "loss",
          "score": 1,
          "shortName": "WLG",
          "slug": "we-love-gaming"
        }
      ],
      "tournament": {
        "league": {
          "leagueId": "lol-legends_premier_league",
          "name": "Legends Premier League",
          "region": "EMEA",
          "slug": "legends_premier_league"
        },
        "name": "Legends Premier League Season 6",
        "slug": "legends-premier-league-season-6",
        "tournamentId": "lol-off-legends-premier-league-season-6"
      },
      "tournamentId": "lol-off-legends-premier-league-season-6",
      "winnerSlug": "valerion"
    }
  ],
  "total": 9188
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hasMore` | A boolean indicating whether additional match records can be fetched by advancing the offset. |
| `total` | The total number of completed matches matching the query criteria. |
| `matches[].matchId` | The unique string identifier for the completed match. |
| `matches[].startTime` | The scheduled start timestamp for the match in ISO 8601 UTC format. |
| `matches[].strategy` | The series format describing the match structure, such as 'Bo3'. |
| `matches[].winnerSlug` | The slug identifier of the winning team. |
| `matches[].teams[].name` | The full display name of a participating team. |
| `matches[].teams[].score` | The number of individual games won by the team during the match series. |
| `matches[].teams[].outcome` | The result of the match for the team, represented as 'win' or 'loss'. |
| `matches[].tournament.league.leagueId` | The unique identifier of the league hosting the tournament. |

### Notes

- Pagination is controlled using `limit` (accepting values from 1 to 100) and `offset` to skip processed rows.
- Filter matches to a specific competition by passing a league slug or ID (such as 'lol-lck') in the `league` parameter.
- To retrieve upcoming fixtures instead of completed series, use the [cito/lol-matches-upcoming](lol-matches-upcoming.md) endpoint, or query [cito/lol-match](lol-match.md) using `matchId` for deeper individual match breakdowns.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/lol-matches-past.json`](../../../catalog/models/cito/lol-matches-past.json) · Store page: https://www.sandbase.ai/model/cito/lol-matches-past
