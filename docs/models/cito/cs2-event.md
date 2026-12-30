# Cito Cs2 Event API: pricing, parameters and code examples

`cito/cs2-event` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcs2-event#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one Counter-Strike 2 tournament: dates, location, tier, LAN or online, format (stages and series lengths), prize pool and its distribution, stage structure, standings and participating teams.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-event#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-event#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cs2-event", "event": "cs2-event-8302"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cs2-event', {'event': 'cs2-event-8302'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cs2-event", {
  "event": "cs2-event-8302"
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
	result, err := c.Run(ctx, "cito/cs2-event", sandbase.Params{
		"event": "cs2-event-8302",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cs2-event` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `event` | string | yes | Event id or slug, such as cs2-event-8302 or pgl-major-singapore-2026.  |

## Details

This API retrieves detailed metadata, bracket structures, and match schedules for a single Counter-Strike 2 tournament. It requires a tournament identifier or slug string in the request body. The response provides event end dates, currency, rounds, brackets, and participating team details including scores and seed rankings.

### Use cases

- Render visual playoff brackets and tournament structures on esports match trackers.
- Display tournament result summaries and stage schedules for specific CS2 events.
- Track team performance and stage advancements across individual elimination rounds.
- Retrieve match identifiers associated with a tournament for downstream statistical processing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cs2-event" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"event": "cs2-event-8302"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `event` | string | Yes | Event id or slug, such as cs2-event-8302 or pgl-major-singapore-2026. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "endsAt": "2026-12-13T23:59:59.000Z",
  "eventStructure": {
    "allBrackets": [
      {
        "display": "Expanded",
        "name": "Playoffs",
        "rounds": [
          {
            "key": "rounds.0",
            "matches": [
              {
                "bestOf": 3,
                "bestOfSource": "source_bracket",
                "dataAvailability": "...",
                "forfeitedMaps": 0,
                "hidden": false,
                "id": "cs2-match-2400789",
                "isForfeit": false,
                "loserType": "Eliminated",
                "matchId": "2400789",
                "matchStatus": "completed",
                "resultStatus": "completed",
                "resultType": "played",
                "slotId": "Quarterfinals1",
                "startsAt": "2026-12-10T09:00:00.000Z",
                "statsEligible": true,
                "status": "Normal",
                "teams": "...",
                "unavailableReason": null,
                "watchUrl": null,
                "winnerType": "Proceeds to next round"
              }
            ],
            "name": "Quarter-finals",
            "shortName": "Quarters"
          }
        ],
        "section": "bracket",
        "type": "singleElimination"
      }
    ],
    "brackets": [
      {
        "display": "Expanded",
        "name": "Playoffs",
        "rounds": [
          {
            "key": "rounds.0",
            "matches": [
              {
                "bestOf": 3,
                "bestOfSource": "source_bracket",
                "dataAvailability": "...",
                "forfeitedMaps": 0,
                "hidden": false,
                "id": "cs2-match-2400789",
                "isForfeit": false,
                "loserType": "Eliminated",
                "matchId": "2400789",
                "matchStatus": "completed",
                "resultStatus": "completed",
                "resultType": "played",
                "slotId": "Quarterfinals1",
                "startsAt": "2026-12-10T09:00:00.000Z",
                "statsEligible": true,
                "status": "Normal",
                "teams": "...",
                "unavailableReason": null,
                "watchUrl": null,
                "winnerType": "Proceeds to next round"
              }
            ],
            "name": "Quarter-finals",
            "shortName": "Quarters"
          }
        ],
        "section": "bracket",
        "type": "singleElimination"
      }
    ],
    "groupStage": [],
    "groupTables": [
      {
        "mode": "Swiss",
        "name": "Group Swiss",
        "rows": [
          {
            "losses": 0,
            "matches": 3,
            "rank": 1,
            "record": "3 - 0",
            "roundDiff": 35,
            "roundsLost": 54,
            "roundsWon": 89,
            "teamId": "cs2-team-8297",
            "teamName": "FURIA",
            "wins": 3
          }
        ]
      }
    ],
    "mapPool": [
      {
        "imageUrl": "https://api.citoapi.com/api/v1/public/images/cs2/logos/c442564b5d271f85b71cc038389bd4ea.webp",
        "key": "cache",
        "name": "Cache",
        "source": "cito"
      }
    ],
    "other": [
      {
        "display": "Expanded",
        "name": "3rd Place Decider Match",
        "rounds": [
          {
            "key": "rounds.0",
            "matches": [
              {
                "bestOf": 3,
                "bestOfSource": "source_bracket",
                "dataAvailability": "...",
                "forfeitedMaps": 0,
                "hidden": false,
                "id": "cs2-match-2400795",
                "isForfeit": false,
                "loserType": "Eliminated",
                "matchId": "2400795",
                "matchStatus": "completed",
                "resultStatus": "completed",
                "resultType": "played",
                "slotId": "GrandFinal",
                "startsAt": "2026-12-13T06:30:00.000Z",
                "statsEligible": true,
                "status": "Normal",
                "teams": "...",
                "unavailableReason": null,
                "watchUrl": null,
                "winnerType": "Event winner"
              }
            ],
            "name": "Tiebreaker",
            "shortName": "Tiebreaker"
          }
        ],
        "section": "other",
        "type": "singleElimination"
      }
    ],
    "playIn": [],
    "relatedEvents": [
      {
        "darkUiLogoUrl": "https://api.citoapi.com/api/v1/public/images/cs2/logos/54fed69cd10e30c816324a2d94b8e44d.webp",
        "id": "cs2-event-8297",
        "imageUrl": "https://api.citoapi.com/api/v1/public/images/cs2/logos/54fed69cd10e30c816324a2d94b8e44d.webp",
        "name": "FiReMAJOR Buenos Aires 2027",
        "slug": "firemajor-buenos-aires-2027",
        "source": "cito"
      }
    ],
    "source": "cito",
    "swiss": {
      "buckets": [
        {
          "candidates": [],
          "label": "0:0",
          "matches": [
            {
              "bestOf": 3,
              "dataAvailability": {
                "playerStats": "..."
              },
              "forfeitedMaps": 0,
              "id": "cs2-match-2400756",
              "isForfeit": false,
              "matchId": "2400756",
              "matchStatus": "completed",
              "resultStatus": "completed",
              "resultType": "played",
              "startsAt": "2026-12-02T04:00:00.000Z",
              "statsEligible": true,
              "status": "completed",
              "team1": {
                "entityType": "cs2_team",
                "id": "cs2-team-11283",
                "imageUrl": "https://api.citoapi.com/api/v1/public/images/cs2/logos/9e65d7e8195170eaf8992f54dea0f112.webp",
                "logoIsPlaceholder": false,
                "logoUrl": "https://api.citoapi.com/api/v1/public/images/cs2/logos/9e65d7e8195170eaf8992f54dea0f112.webp",
                "name": "Falcons",
                "slug": "falcons",
                "vrsRanking": 11,
                "vrsRankingStatus": "ranked",
                "vrsRegion": "Europe",
                "worldRanking": 13,
                "worldRankingStatus": "ranked"
              },
              "team1Score": 2,
              "team2": {
                "entityType": "cs2_team",
                "id": "cs2-team-8474",
                "imageUrl": "https://api.citoapi.com/api/v1/public/images/cs2/logos/ac59058bd7afa346763eda6e57e98413.webp",
                "logoIsPlaceholder": false,
                "logoUrl": "https://api.citoapi.com/api/v1/public/images/cs2/logos/ac59058bd7afa346763eda6e57e98413.webp",
                "name": "100 Thieves",
                "slug": "100-thieves",
                "vrsRanking": 19,
                "vrsRankingStatus": "ranked",
                "vrsRegion": "Europe",
                "worldRanking": 19,
                "worldRankingStatus": "ranked"
              },
              "team2Score": 1,
              "teams": [
                "..."
              ],
              "unavailableReason": null,
              "winnerTeamId": "cs2-team-11283"
            }
          ],
          "record": "0:0",
          "teams": [],
          "tone": "start"
        }
      ],
      "format": "swiss_16_teams_3_wins_advance_3_losses_eliminated",
      "generatedAt": "2026-12-28T17:17:18.681Z",
      "source": "cito"
    },
    "teams": [
      {
        "darkUiLogoUrl": "https://api.citoapi.com/api/v1/public/images/cs2/logos/5a8e0752159152d1245780a37b1d37d5.webp",
        "id": "cs2-team-10621",
        "logoIsPlaceholder": false,
        "logoUrl": "https://api.citoapi.com/api/v1/public/images/cs2/logos/5a8e0752159152d1245780a37b1d37d5.webp",
        "name": "1win",
        "placeholder": false,
        "ranking": 15,
        "rankingDate": "2026-12-02",
        "slug": "1win"
      }
    ]
  },
  "format": "Group stage: Swiss Bo3 / Playoffs: Single elimination Bo3 - Grand final Bo5 3rd place decider match Bo3",
  "id": "cs2-event-8302",
  "isLan": true,
  "location": "Singapore",
  "name": "PGL Major Singapore 2026",
  "participants": [
    {
      "eventId": "cs2-event-8302",
      "lastSyncedAt": "2026-12-21T10:16:52.711Z",
      "placement": 1,
      "placementLabel": "1st",
      "placementTo": 1,
      "prize": 500000,
      "prizeCurrency": "USD",
      "seed": null,
      "seedSource": null,
      "seedUnavailableReason": "source_publishes_no_seeding",
      "status": "completed",
      "teamId": "cs2-team-8297",
      "teamName": "FURIA",
      "vrsRankAtEvent": 2,
      "worldRankAtEvent": 1
    }
  ],
  "prizeDistribution": [
    {
      "amount": 1170000,
      "currency": "USD",
      "label": "Total prize pool",
      "percent": 100,
      "rowType": "total",
      "source": "cito"
    }
  ],
  "prizePool": 1170000,
  "region": "Asia",
  "slug": "pgl-major-singapore-2026",
  "standings": [
    {
      "placement": "1st",
      "placementFrom": 1,
      "placementTo": 1,
      "prize": 500000,
      "prizeCurrency": "USD",
      "rankSource": "cito",
      "seed": null,
      "seedSource": null,
      "seedStage": null,
      "seedUnavailableReason": "source_publishes_no_seeding",
      "teamId": "cs2-team-8297",
      "teamName": "FURIA",
      "vrsRankAtEvent": 2,
      "worldRankAtEvent": 1
    }
  ],
  "startsAt": "2026-12-02T00:00:00.000Z",
  "status": "completed",
  "teamCount": 16,
  "tier": "S"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter ISO currency code used for prize distribution, such as USD. |
| `endsAt` | ISO 8601 UTC timestamp indicating when the tournament concludes. |
| `eventStructure.allBrackets[].name` | Label of the tournament stage or bracket grouping, such as Playoffs. |
| `eventStructure.allBrackets[].rounds[].name` | Name of the tournament round, such as Quarter-finals. |
| `eventStructure.allBrackets[].rounds[].matches[].id` | Unique string identifier for the match within the bracket stage. |
| `eventStructure.allBrackets[].rounds[].matches[].bestOf` | Maximum number of maps scheduled for the match series. |
| `eventStructure.allBrackets[].rounds[].matches[].startsAt` | Scheduled start time for the match formatted as an ISO 8601 UTC timestamp. |
| `eventStructure.allBrackets[].rounds[].matches[].teams[].name` | Display name of the participating esports team. |
| `eventStructure.allBrackets[].rounds[].matches[].teams[].score` | Total number of maps won by the team in the match series. |
| `eventStructure.allBrackets[].rounds[].matches[].teams[].ranking` | Numerical global or event ranking assigned to the team as of the rankingDate. |

### Notes

- The `event` parameter accepts either an alphanumeric event ID (such as `cs2-event-8302`) or a URL-friendly slug.
- Match lists are grouped hierarchically under `eventStructure.allBrackets[]` by bracket and round rather than as a flat chronological list.
- Use [cito/cs2-event-matches](cs2-event-matches.md) to fetch a list of matches for an event, or [cito/cs2-match](cs2-match.md) using the match ID to retrieve detailed per-map results.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cs2-event.json`](../../../catalog/models/cito/cs2-event.json) · Store page: https://www.sandbase.ai/model/cito/cs2-event
