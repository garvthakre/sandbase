# Cito Cs2 Match API: pricing, parameters and code examples

`cito/cs2-match` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcs2-match#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one Counter-Strike 2 match with a scoreboard for each map: map name, round score and halves, winner, who picked it, and every player's kills, deaths, assists, ADR, KAST, rating, headshots and opening duels on that…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-match#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-match#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cs2-match", "match_id": "cs2-match-2401270"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cs2-match', {'match_id': 'cs2-match-2401270'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cs2-match", {
  "match_id": "cs2-match-2401270"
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
	result, err := c.Run(ctx, "cito/cs2-match", sandbase.Params{
		"match_id": "cs2-match-2401270",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cs2-match` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | string | yes | Cito match id, such as cs2-match-2400788, from cs2/matches-upcoming, cs2/matches-past, cs2/event-matches or cs2/search.  |

## Details

This API returns details for a single Counter-Strike 2 match, including tournament event data, series scores, vetoes, and map outcomes. It provides individual player scoreboards for each map played, detailing kills, deaths, ADR, KAST, and ratings. A valid match identifier is required to retrieve the data.

### Use cases

- Displaying map-by-map scoreboards and round scores on an esports match details page.
- Evaluating individual player performance metrics like ADR, KAST, and rating across specific maps.
- Analyzing opening duel performance by comparing player first kills and first deaths.
- Updating tournament brackets with verified match winners and series scores.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cs2-match" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"match_id": "cs2-match-2401270"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `match_id` | string | Yes | Cito match id, such as cs2-match-2400788, from cs2/matches-upcoming, cs2/matches-past, cs2/event-matches or cs2/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bestOf": 3,
  "endsAt": "2026-12-28T07:10:45.553Z",
  "event": {
    "currency": "USD",
    "location": "Beijing, China",
    "prizePool": 15000,
    "tier": "C"
  },
  "eventId": "cs2-event-9539",
  "eventName": "MaceMedia VOID Masters 2026",
  "eventSlug": "macemedia-void-masters-2026",
  "id": "cs2-match-2401270",
  "isForfeit": false,
  "maps": [
    {
      "durationRounds": 16,
      "endedAt": "2026-12-28T06:04:22.896Z",
      "id": "cs2-match-2401270-map-1",
      "mapName": "Nuke",
      "mapNumber": 1,
      "pickTeamId": null,
      "players": [
        {
          "adr": 95.94,
          "assists": 1,
          "deaths": 7,
          "firstDeaths": 0,
          "firstKills": 2,
          "headshotPercent": 0.4,
          "headshots": 6,
          "kast": 0.9333,
          "kills": 15,
          "mapId": "cs2-match-2401270-map-1",
          "playerId": "cs2-player-23100",
          "playerName": "C4LLM3SU3",
          "plusMinus": 8,
          "rating": 1.41,
          "teamId": "cs2-team-8840",
          "teamName": "Lynn Vision"
        }
      ],
      "roundsPlayed": 16,
      "status": "completed",
      "team1Halves": null,
      "team1Score": 13,
      "team2Halves": null,
      "team2Score": 3,
      "winnerTeamId": "cs2-team-8840"
    }
  ],
  "stageName": "Opening round",
  "startsAt": "2026-12-28T05:00:00.000Z",
  "status": "completed",
  "streams": [],
  "team1Id": "cs2-team-8840",
  "team1Name": "Lynn Vision",
  "team1Score": 2,
  "team2Id": "cs2-team-14011",
  "team2Name": "WXM",
  "team2Score": 0,
  "veto": [],
  "winnerTeamId": "cs2-team-8840"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bestOf` | The maximum number of maps scheduled for the series, such as 3 for a best-of-three. |
| `event.prizePool` | Total prize pool amount for the tournament, denominated in the event currency. |
| `maps[].mapName` | The name of the Counter-Strike 2 map played, such as Nuke or Inferno. |
| `maps[].roundsPlayed` | The total count of rounds played on that specific map. |
| `maps[].winnerTeamId` | The unique identifier of the team that won the map. |
| `maps[].players[].rating` | The calculated performance rating for the player on that map. |
| `maps[].players[].adr` | Average damage per round dealt by the player on that map. |
| `maps[].players[].kast` | Percentage of rounds where the player had a kill, assist, survived, or was traded, represented as a decimal fraction. |
| `maps[].players[].firstKills` | Total opening duel kills secured by the player on that map. |
| `winnerTeamId` | The unique identifier of the team that won the overall match series. |

### Notes

- Requires a `match_id` string, which can be acquired via [cito/cs2-matches-past](cs2-matches-past.md), [cito/cs2-matches-upcoming](cs2-matches-upcoming.md), or [cito/cs2-search](cs2-search.md).
- Fields such as `pickTeamId`, `team1Halves`, and `team2Halves` may return `null` when veto selections or half-by-half round breakdowns are unavailable.
- Player performance values like `headshotPercent` and `kast` are formatted as decimal numbers between 0 and 1 rather than whole integer percentages.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cs2-match.json`](../../../catalog/models/cito/cs2-match.json) · Store page: https://www.sandbase.ai/model/cito/cs2-match
