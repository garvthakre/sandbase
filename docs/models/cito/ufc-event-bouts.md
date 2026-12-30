# Cito Ufc Event Bouts API: pricing, parameters and code examples

`cito/ufc-event-bouts` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fufc-event-bouts#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get every bout on one UFC card: fighters, weight class, card order, and the winner, method, round and time once fought.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-event-bouts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-event-bouts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/ufc-event-bouts", "event": "ufc-fight-night-december-05-2026"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/ufc-event-bouts', {'event': 'ufc-fight-night-december-05-2026'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/ufc-event-bouts", {
  "event": "ufc-fight-night-december-05-2026"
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
	result, err := c.Run(ctx, "cito/ufc-event-bouts", sandbase.Params{
		"event": "ufc-fight-night-december-05-2026",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/ufc-event-bouts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `event` | string | yes | Event slug or id, such as ufc-fight-night-december-05-2026, from ufc/events-upcoming or ufc/events-past.  |

## Details

This API retrieves all scheduled or completed bouts for a specific UFC event. It requires an event slug or ID as input, such as one obtained from upcoming or past UFC event listings. The response contains fight card details, fighter profiles, fight outcomes, round timings, and individual striking and grappling statistics.

### Use cases

- Displaying the full fight card and match order for a specific UFC event.
- Accessing official fight results, win methods, and finish rounds for past events.
- Retrieving fighter strike counts, control times, and takedown statistics per bout.
- Comparing judges' scorecard round totals for bouts decided by decision.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/ufc-event-bouts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"event": "ufc-fight-night-december-05-2026"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `event` | string | Yes | Event slug or id, such as ufc-fight-night-december-05-2026, from ufc/events-upcoming or ufc/events-past. |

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
      "boutOrder": 1001,
      "boutStats": [
        {
          "body": "31 of 41",
          "boutId": "13245",
          "clinch": "3 of 3",
          "controlTime": "0:00",
          "distance": "111 of 199",
          "fighterName": "Israel Adesanya",
          "fighterSlug": "israel-adesanya",
          "ground": "0 of 0",
          "head": "40 of 110",
          "id": "22672ae9-fdea-4647-bf64-6a1a9c254c1c",
          "knockdowns": 0,
          "leg": "43 of 51",
          "reversals": 0,
          "significantStrikes": "114 of 202",
          "submissionAttempts": 0,
          "takedowns": "0 of 0",
          "totalStrikes": "120 of 210"
        }
      ],
      "cancellationReason": null,
      "cardPosition": "Main Card 1",
      "cardSection": "Main Card",
      "cardSectionOrder": 1,
      "dataAgeHours": null,
      "dataFreshness": null,
      "dataId": "13307",
      "eventSlug": "ufc-fight-night-december-05-2026",
      "fighters": [
        {
          "boutId": "13245",
          "championStatus": "none",
          "corner": "red",
          "country": "Nigeria",
          "fighterId": "c06ccfd2-73ff-4839-bb3f-76aa23725d71",
          "fighterName": "Israel Adesanya",
          "fighterSlug": "israel-adesanya",
          "flag": "🇳🇬",
          "id": "12f685a1-e837-4cfa-b60b-a38f63d95be6",
          "outcome": "loss",
          "outsideUfcRecord": {
            "draws": 0,
            "losses": 0,
            "noContests": 0,
            "text": "11-0-0",
            "wins": 11
          },
          "rankText": null,
          "ufcRecord": {
            "draws": 0,
            "losses": 7,
            "lossesByMethod": {
              "decision": 3,
              "dq": 0,
              "ko_tko": 3,
              "submission": 1
            },
            "noContests": 0,
            "text": "13-7-0",
            "wins": 13,
            "winsByMethod": {
              "decision": 8,
              "dq": 0,
              "ko_tko": 5,
              "submission": 0
            }
          }
        }
      ],
      "freshnessStatus": null,
      "hasStats": true,
      "id": "13245",
      "isCancelled": false,
      "liveBoutId": "ufc-13245",
      "method": "Decision - Unanimous",
      "methodDetails": null,
      "referee": {
        "firstName": "Marc",
        "id": "31",
        "lastName": "Goddard",
        "name": "Marc Goddard"
      },
      "resultRound": 5,
      "resultTime": "5:00",
      "scheduledRounds": 5,
      "scorecards": [
        {
          "judge": "Vito Paolillo",
          "scores": [
            {
              "corner": "red",
              "fighterName": "Israel Adesanya",
              "fighterSlug": "israel-adesanya",
              "score": 46
            }
          ]
        }
      ],
      "status": "completed",
      "titleBout": false,
      "warning": null,
      "weightClass": "Middleweight",
      "winnerFighterSlug": "roman-kopylov"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bouts[].boutOrder` | Integer indicating the numerical sequencing of the bout within the overall event card. |
| `bouts[].cardSection` | The segment of the fight card the bout belongs to, such as 'Main Card' or prelims. |
| `bouts[].weightClass` | The weight division for the matchup, such as 'Middleweight' or 'Welterweight'. |
| `bouts[].method` | The official ending method of the fight, such as 'Decision - Unanimous' or 'KO/TKO'. |
| `bouts[].resultRound` | The round number in which the bout ended. |
| `bouts[].resultTime` | The minute and second mark in 'M:SS' format when the fight concluded in the final round. |
| `bouts[].fighters[].outcome` | The fight outcome for the individual fighter, designated as 'win' or 'loss'. |
| `bouts[].boutStats[].significantStrikes` | Significant strikes landed out of total attempted, formatted as 'landed of attempted'. |
| `bouts[].boutStats[].controlTime` | Cumulative octagon control time recorded in 'M:SS' format. |
| `bouts[].scorecards[].scores[].score` | Total points assigned by an individual judge to a fighter across all completed rounds. |

### Notes

- The required `event` parameter accepts an event slug or ID, which can be queried from [cito/ufc-events-past](ufc-events-past.md) or [cito/ufc-events-upcoming](ufc-events-upcoming.md).
- Strike and takedown metrics in `boutStats` are represented as string ratios formatted as 'X of Y'.
- The `scorecards` field is populated with judge breakdowns for decision outcomes, but returns `null` for stoppages like knockouts or submissions.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/ufc-event-bouts.json`](../../../catalog/models/cito/ufc-event-bouts.json) · Store page: https://www.sandbase.ai/model/cito/ufc-event-bouts
