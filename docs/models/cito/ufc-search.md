# Cito Ufc Search API: pricing, parameters and code examples

`cito/ufc-search` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fufc-search#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Find the Cito slug or id of a UFC fighter, event or bout by name, for the other ufc capabilities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/ufc-search", "q": "jones"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/ufc-search', {'q': 'jones'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/ufc-search", {
  "q": "jones"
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
	result, err := c.Run(ctx, "cito/ufc-search", sandbase.Params{
		"q": "jones",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/ufc-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Name to search for, such as jones or makhachev.  |

## Details

The Cito Ufc Search API searches UFC records by keyword and returns matching entity data including bouts, associated events, and fighter details. It requires a single query string representing a fighter, event, or bout name.

### Use cases

- Find a fighter's canonical slug or UUID to query their detailed profile.
- Look up the event slug and date for a specific fight matchup.
- Retrieve bout results, round times, and finish methods for a specific fighter.
- Discover referee assignments and performance bonus awards for past fights.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/ufc-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "jones"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Name to search for, such as jones or makhachev. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bouts": [
    {
      "awards": [
        {
          "code": "PERF",
          "name": "Performance of the Night"
        }
      ],
      "boutOrder": 1004,
      "boutStats": [],
      "cancellationReason": null,
      "cardPosition": "Main Card 4",
      "cardSection": "Main Card",
      "cardSectionOrder": 1,
      "dataAgeHours": null,
      "dataFreshness": null,
      "dataId": "13057",
      "event": {
        "broadcastInfo": {},
        "city": "Sacramento",
        "country": "United States",
        "currentBoutId": null,
        "dataAgeHours": 32.75,
        "dataFreshness": "2026-12-27T07:53:48.966Z",
        "dataId": "a0a69dc9914ef6e1",
        "eventDate": "2026-08-22",
        "eventDateLabel": "Sat, Aug 22, 2026",
        "eventTimeZone": "America/New_York",
        "eventWeekday": "Saturday",
        "freshnessStatus": "cached",
        "hasStats": true,
        "id": "9f8aa2a4-286b-4385-b8a1-9324daa55485",
        "isLive": false,
        "liveSince": null,
        "locationText": "Golden 1 Center, Sacramento United States",
        "shortTitle": "Hernandez vs Rodrigues",
        "slug": "ufc-fight-night-august-22-2026",
        "startsAt": "2026-08-22T21:00:00.000Z",
        "state": "CA",
        "status": "completed",
        "title": "UFC Fight Night: Hernandez vs. Rodrigues",
        "venue": "Golden 1 Center",
        "venueDate": "2026-08-22",
        "venueDateLabel": "Sat, Aug 22, 2026",
        "venueTimeZone": "America/Los_Angeles",
        "venueWeekday": "Saturday",
        "warning": null
      },
      "eventSlug": "ufc-fight-night-august-22-2026",
      "fighters": [
        {
          "boutId": "bf70d01518c80fba",
          "championStatus": "none",
          "corner": "red",
          "country": "United States",
          "fighterId": "a473dbdf-aa18-4ea7-8397-3f175632c30d",
          "fighterName": "MarQuel Mederos",
          "fighterSlug": "marquel-mederos",
          "flag": "🇺🇸",
          "id": "0a62e2c8-d332-4e4e-8148-20e25cfe8bc1",
          "outcome": "win",
          "outsideUfcRecord": {
            "draws": 0,
            "losses": 1,
            "noContests": 0,
            "text": "8-1-0",
            "wins": 8
          },
          "profile": {
            "championStatus": "none",
            "country": "United States",
            "dataAgeHours": 31.99,
            "dataFreshness": "2026-12-27T08:39:45.716Z",
            "division": "Lightweight",
            "flag": "🇺🇸",
            "freshnessStatus": "cached",
            "id": "a473dbdf-aa18-4ea7-8397-3f175632c30d",
            "isActive": true,
            "name": "MarQuel Mederos",
            "nickname": null,
            "outsideUfcRecord": {
              "draws": 0,
              "losses": 1,
              "noContests": 0,
              "text": "8-1-0",
              "wins": 8
            },
            "record": {
              "draws": 1,
              "losses": 1,
              "noContest": null,
              "text": "12-1-1 (W-L-D)",
              "wins": 12
            },
            "recordText": "12-1-1 (W-L-D)",
            "slug": "marquel-mederos",
            "status": "Active",
            "ufcRecord": {
              "draws": 1,
              "losses": 0,
              "lossesByMethod": {
                "decision": 0,
                "dq": 0,
                "ko_tko": 0,
                "submission": 0
              },
              "noContests": 0,
              "text": "4-0-1",
              "wins": 4,
              "winsByMethod": {
                "decision": 3,
                "dq": 0,
                "ko_tko": 1,
                "submission": 0
              }
            },
            "warning": null
          },
          "rankText": null,
          "ufcRecord": {
            "draws": 1,
            "losses": 0,
            "lossesByMethod": {
              "decision": 0,
              "dq": 0,
              "ko_tko": 0,
              "submission": 0
            },
            "noContests": 0,
            "text": "4-0-1",
            "wins": 4,
            "winsByMethod": {
              "decision": 3,
              "dq": 0,
              "ko_tko": 1,
              "submission": 0
            }
          }
        }
      ],
      "freshnessStatus": null,
      "hasStats": true,
      "id": "bf70d01518c80fba",
      "isCancelled": false,
      "liveBoutId": "bf70d01518c80fba",
      "method": "KO/TKO",
      "methodDetails": "Punches",
      "referee": {
        "firstName": "Jason",
        "id": "76",
        "lastName": "Herzog",
        "name": "Jason Herzog"
      },
      "resultRound": 2,
      "resultTime": "2:07",
      "scheduledRounds": 3,
      "scorecards": null,
      "status": "completed",
      "titleBout": false,
      "warning": null,
      "weightClass": "Lightweight",
      "winnerFighterSlug": "marquel-mederos"
    }
  ],
  "events": [
    {
      "broadcastInfo": {},
      "city": "New York",
      "country": "United States",
      "currentBoutId": null,
      "dataAgeHours": 197.7,
      "dataFreshness": "2026-12-20T10:56:56.341Z",
      "dataId": "daff32bc96d1eabf",
      "eventDate": "2024-11-16",
      "eventDateLabel": "Sat, Nov 16, 2024",
      "eventTimeZone": "America/New_York",
      "eventWeekday": "Saturday",
      "freshnessStatus": "cached",
      "hasStats": true,
      "id": "4a3d4072-e796-41b3-9717-3665493f1aa1",
      "isLive": false,
      "liveSince": null,
      "locationText": "Madison Square Garden, New York United States",
      "shortTitle": "UFC 309",
      "slug": "ufc-309-jones-vs-miocic",
      "startsAt": "2024-11-17T03:00:00.000Z",
      "state": "NY",
      "status": "completed",
      "title": "UFC 309",
      "venue": "Madison Square Garden",
      "venueDate": "2024-11-16",
      "venueDateLabel": "Sat, Nov 16, 2024",
      "venueTimeZone": "America/New_York",
      "venueWeekday": "Saturday",
      "warning": null
    }
  ],
  "fighters": [
    {
      "age": 41,
      "bio": null,
      "birthDate": "1985-04-12T00:00:00.000Z",
      "championStatus": "none",
      "country": "United States",
      "dataAgeHours": 1553.35,
      "dataFreshness": "2026-10-24T23:18:09.001Z",
      "division": "Middleweight",
      "facts": {},
      "fightingStyle": null,
      "firstName": "Antonio",
      "freshnessStatus": "cached",
      "heightInches": "72",
      "id": "d64c8d5e-d500-4934-803c-377e2e225665",
      "isActive": false,
      "lastName": "Jones",
      "legReachInches": null,
      "name": "Antonio Jones",
      "nickname": "Doomsday",
      "nonUfcRecord": {
        "draws": 0,
        "losses": 1,
        "lossesByMethod": {
          "decision": 0,
          "dq": 0,
          "ko_tko": 1,
          "submission": 0
        },
        "noContests": 0,
        "text": "6-1-0",
        "wins": 6,
        "winsByMethod": {
          "decision": 0,
          "dq": 0,
          "ko_tko": 0,
          "other": 6,
          "submission": 0
        }
      },
      "octagonDebut": "2026-10-24T00:00:00.000Z",
      "outsideUfcRecord": {
        "draws": 0,
        "losses": 1,
        "noContests": 0,
        "text": "6-1-0",
        "wins": 6
      },
      "p4pRank": null,
      "placeOfBirth": "Petersburg, United States",
      "reachInches": null,
      "record": {
        "draws": 0,
        "losses": 1,
        "noContest": 0,
        "text": "6-1-0 (W-L-D)",
        "wins": 6
      },
      "recordDraws": 0,
      "recordLosses": 1,
      "recordNoContest": 0,
      "recordText": "6-1-0 (W-L-D)",
      "recordWins": 6,
      "slug": "antonio-jones",
      "stance": "Orthodox",
      "status": "Not Fighting",
      "trainsAt": null,
      "ufcRecord": {
        "draws": 0,
        "losses": 0,
        "lossesByMethod": {
          "decision": 0,
          "dq": 0,
          "ko_tko": 0,
          "submission": 0
        },
        "noContests": 0,
        "text": "0-0-0",
        "wins": 0,
        "winsByMethod": {
          "decision": 0,
          "dq": 0,
          "ko_tko": 0,
          "submission": 0
        }
      },
      "warning": null,
      "weightLbs": "185"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bouts[].id` | Unique UUID identifier for the bout. |
| `bouts[].event.slug` | URL-friendly slug identifying the event hosting the bout. |
| `bouts[].event.title` | Full name of the UFC event. |
| `bouts[].fighters[].fighterName` | Full name of the fighter competing in the bout. |
| `bouts[].fighters[].fighterSlug` | URL-friendly slug used to identify the fighter in other API requests. |
| `bouts[].fighters[].outcome` | Match result for the fighter, such as win or loss. |
| `bouts[].method` | Finishing method of the bout, such as KO/TKO or Decision. |
| `bouts[].resultRound` | Round number in which the bout concluded. |
| `bouts[].winnerFighterSlug` | Slug of the fighter who won the bout. |

### Notes

- Searches are conducted by providing a text query in the `q` parameter, such as a fighter's last name or event keyword.
- Returned fighter slugs can be used to query detailed fighter records via [cito/ufc-fighter](ufc-fighter.md).
- Returned event slugs can be used to fetch full card details using [cito/ufc-event-bouts](ufc-event-bouts.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/ufc-search.json`](../../../catalog/models/cito/ufc-search.json) · Store page: https://www.sandbase.ai/model/cito/ufc-search
