# Cito MMA Fighter API: pricing, parameters and code examples

`cito/mma-fighter` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fmma-fighter#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one fighter's non-UFC career: record by promotion and the link to their UFC profile.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fmma-fighter#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fmma-fighter#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/mma-fighter", "fighter": "fedor-emelianenko"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/mma-fighter', {'fighter': 'fedor-emelianenko'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/mma-fighter", {
  "fighter": "fedor-emelianenko"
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
	result, err := c.Run(ctx, "cito/mma-fighter", sandbase.Params{
		"fighter": "fedor-emelianenko",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/mma-fighter` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `fighter` | string | yes | Fighter slug, such as fedor-emelianenko, from mma/search.  |

## Details

Returns profile details, physical metrics, overall records, promotion-specific records, and recent fight history for a single non-UFC mixed martial arts fighter. It requires a fighter slug string obtained from the search endpoint.

### Use cases

- Displaying historical records and physical attributes for non-UFC mixed martial artists.
- Analyzing a fighter's win-loss performance broken down across different organizations like Bellator, Pride, and Strikeforce.
- Checking whether a non-UFC athlete has an associated profile or fights in the UFC.
- Reviewing recent bout outcomes, fight methods, and event details for an individual competitor.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/mma-fighter" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"fighter": "fedor-emelianenko"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fighter` | string | Yes | Fighter slug, such as fedor-emelianenko, from mma/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "born": {
    "city": "Stary Oskol",
    "country": "Russia",
    "state": "Belgorod"
  },
  "country": "Russia",
  "dateOfBirth": "1976-09-28",
  "fightingOutOf": "FedorTeam",
  "firstName": "Fedor",
  "heightIn": 72,
  "lastName": "Emelianenko",
  "name": "Fedor Emelianenko",
  "nationality": "Russia",
  "nickname": "The Last Emperor",
  "otherPromotions": [
    "affliction"
  ],
  "reachIn": 74,
  "recentFights": [
    {
      "boutOrder": 1,
      "cardSegment": "Main Card",
      "catchWeight": null,
      "date": "2023-02-04",
      "discipline": "MMA",
      "eventName": "Bellator 290: Bader vs. Fedor 2",
      "eventSlug": "bellator-290",
      "fighters": [
        {
          "corner": "red",
          "fighterName": "Ryan Bader",
          "fighterSlug": "ryan-bader",
          "outcome": "win",
          "totals": null,
          "ufcFighterSlug": "ryan-bader"
        }
      ],
      "finish": {
        "notes": null,
        "position": null,
        "strike": null,
        "submission": null,
        "target": null
      },
      "hasStats": false,
      "id": "bellator-401505252",
      "live": null,
      "method": "KO/TKO",
      "officialStats": false,
      "perspective": {
        "fighterSlug": "fedor-emelianenko",
        "opponent": {
          "name": "Ryan Bader",
          "slug": "ryan-bader"
        },
        "outcome": "loss"
      },
      "promotion": "bellator",
      "referee": null,
      "result": "win",
      "resultRound": 1,
      "resultTime": "2:30",
      "roundStats": [],
      "scheduledRounds": 5,
      "scorecards": null,
      "statsAvailable": false,
      "statsCoverage": {
        "available": false,
        "reason": "Round stats are unavailable for this bout."
      },
      "status": "completed",
      "titleFight": true,
      "weightClass": "Heavyweight",
      "weightLimitLbs": null,
      "winnerFighterSlug": "ryan-bader"
    }
  ],
  "record": {
    "draws": 0,
    "losses": 6,
    "noContests": 1,
    "text": "23-6-0 (1 NC)",
    "wins": 23
  },
  "recordByPromotion": {
    "affliction": {
      "draws": 0,
      "losses": 0,
      "noContests": 0,
      "text": "2-0-0",
      "wins": 2
    },
    "bellator": {
      "draws": 0,
      "losses": 3,
      "noContests": 0,
      "text": "4-3-0",
      "wins": 4
    },
    "dream": {
      "draws": 0,
      "losses": 0,
      "noContests": 0,
      "text": "1-0-0",
      "wins": 1
    },
    "pride": {
      "draws": 0,
      "losses": 0,
      "noContests": 1,
      "text": "14-0-0 (1 NC)",
      "wins": 14
    },
    "rizin": {
      "draws": 0,
      "losses": 0,
      "noContests": 0,
      "text": "1-0-0",
      "wins": 1
    },
    "strikeforce": {
      "draws": 0,
      "losses": 3,
      "noContests": 0,
      "text": "1-3-0",
      "wins": 1
    }
  },
  "recordNote": "Record in MMA fights in our archive (1997-present), not the fighter's full career.",
  "slug": "fedor-emelianenko",
  "stance": "Orthodox",
  "ufc": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | Full name of the fighter as a string. |
| `heightIn` | Fighter height measured in inches. |
| `reachIn` | Fighter arm reach measured in inches. |
| `record.text` | Total recorded MMA career record formatted as wins-losses-draws, including no-contests when applicable. |
| `recordByPromotion` | Object mapping individual MMA promotion names to the fighter's record within that organization. |
| `otherPromotions[]` | List of non-UFC promotion slugs where the fighter has competed. |
| `recentFights[].eventName` | Name of the event where the bout took place. |
| `recentFights[].method` | Decision or stoppage method that ended the fight, such as KO/TKO or submission. |
| `recentFights[].perspective.outcome` | Fight outcome for this specific fighter, such as win or loss. |
| `ufc` | Link or metadata for the fighter's UFC profile, or null if they have no associated UFC data. |

### Notes

- The input `fighter` slug must match an identifier retrieved from [cito/mma-search](mma-search.md).
- Archival coverage tracks fights from 1997 to the present, so stats may not represent an athlete's entire historical career.
- To access UFC-specific statistics for cross-promotional fighters, look up their profile using [cito/ufc-fighter](ufc-fighter.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/mma-fighter.json`](../../../catalog/models/cito/mma-fighter.json) · Store page: https://www.sandbase.ai/model/cito/mma-fighter
