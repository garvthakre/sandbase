# Cito Ufc Fighter API: pricing, parameters and code examples

`cito/ufc-fighter` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fufc-fighter#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one UFC fighter's profile: bio, record, division, ranking and stat summary.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-fighter#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-fighter#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/ufc-fighter", "fighter": "jon-jones"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/ufc-fighter', {'fighter': 'jon-jones'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/ufc-fighter", {
  "fighter": "jon-jones"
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
	result, err := c.Run(ctx, "cito/ufc-fighter", sandbase.Params{
		"fighter": "jon-jones",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/ufc-fighter` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `fighter` | string | yes | Fighter slug, such as jon-jones or islam-makhachev, from ufc/search.  |

## Details

This API returns profile details, physical attributes, career records, and performance statistics for a single UFC fighter. It requires a fighter slug identifier to retrieve the data.

### Use cases

- Display fighter biographies, divisions, and physical measurements on athlete profile pages.
- Evaluate striking and grappling accuracy percentages for pre-fight tale-of-the-tape comparisons.
- Break down a fighter's career win methods across knockouts, submissions, and decisions.
- Verify official UFC records versus outside-UFC records for historical athlete tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/ufc-fighter" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"fighter": "jon-jones"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fighter` | string | Yes | Fighter slug, such as jon-jones or islam-makhachev, from ufc/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "age": 39,
  "bio": "Jon \"Bones\" Jones is an American professional mixed martial artist and the former UFC light heavyweight and heavyweight champion.",
  "birthDate": "1987-07-19T00:00:00.000Z",
  "championStatus": "none",
  "country": "United States",
  "dataAgeHours": 197.6,
  "dataFreshness": "2026-12-20T10:57:44.194Z",
  "division": "Heavyweight",
  "facts": {},
  "fightingStyle": null,
  "firstName": "Jon",
  "freshnessStatus": "cached",
  "heightInches": "76",
  "id": "2becddbd-c403-4d98-9334-59ffc175c273",
  "isActive": true,
  "lastName": "Jones",
  "legReachInches": "45",
  "name": "Jon Jones",
  "nickname": "Bones",
  "nonUfcRecord": {
    "draws": 0,
    "losses": 0,
    "lossesByMethod": {
      "decision": 0,
      "dq": 0,
      "ko_tko": 0,
      "submission": 0
    },
    "noContests": 0,
    "text": "6-0-0",
    "wins": 6,
    "winsByMethod": {
      "decision": 0,
      "dq": 0,
      "ko_tko": 5,
      "submission": 1
    }
  },
  "octagonDebut": "2008-08-09T00:00:00.000Z",
  "outsideUfcRecord": {
    "draws": 0,
    "losses": 0,
    "noContests": 0,
    "text": "6-0-0",
    "wins": 6
  },
  "p4pRank": null,
  "placeOfBirth": "Rochester, NY, United States",
  "rankings": [],
  "reachInches": "84.5",
  "record": {
    "draws": 0,
    "losses": 1,
    "noContest": 1,
    "text": "28-1-0 (1 NC)",
    "wins": 28
  },
  "recordDraws": 0,
  "recordLosses": 1,
  "recordNoContest": 1,
  "recordText": "28-1-0 (1 NC)",
  "recordWins": 28,
  "slug": "jon-jones",
  "socialLinks": {
    "facebook.com": "https://facebook.com/Jonbones.Jones",
    "instagram.com": "https://instagram.com/jonnybones",
    "twitter.com": "https://twitter.com/JonnyBones"
  },
  "stance": "Orthodox",
  "stats": {
    "averageFightTimeSeconds": 892,
    "avgControlTimeSeconds": 211,
    "controlTime": "3:31",
    "dataAgeHours": 197.6,
    "dataFreshness": "2026-12-20T10:57:44.194Z",
    "fighterSlug": "jon-jones",
    "finishRate": 0.6429,
    "freshnessStatus": "cached",
    "knockdownAvg": 0.25,
    "lossesByMethod": {
      "complete": true,
      "decision": 0,
      "dq": 1,
      "koTko": 0,
      "other": 0,
      "submission": 0,
      "total": 1,
      "unknown": 0
    },
    "sigStrikeDefense": 0.64,
    "sigStrikesAbsorbedPerMin": 2.24,
    "sigStrikesByPosition": {
      "clinch": {
        "count": 250,
        "label": "Clinch",
        "percent": 0.16
      },
      "ground": {
        "count": 302,
        "label": "Ground",
        "percent": 0.19
      },
      "standing": {
        "count": 1012,
        "label": "Standing",
        "percent": 0.65
      }
    },
    "sigStrikesByTarget": {
      "body": {
        "count": 375,
        "label": "Body",
        "percent": 0.24
      },
      "head": {
        "count": 759,
        "label": "Head",
        "percent": 0.49
      },
      "leg": {
        "count": 430,
        "label": "Leg",
        "percent": 0.27
      }
    },
    "sigStrikesLandedPerMin": 4.38,
    "significantStrikesAttempted": 2655,
    "significantStrikesLanded": 1564,
    "strikingAccuracy": 0.59,
    "submissionAvgPer15Min": 0.46,
    "takedownAccuracy": 0.4592,
    "takedownAvgPer15Min": 1.89,
    "takedownDefense": 0.95,
    "takedownsAttempted": 98,
    "takedownsLanded": 45,
    "totalControlTimeSeconds": 5072,
    "warning": null,
    "winsByMethod": {
      "dec": {
        "count": 10,
        "label": "DEC",
        "percent": 0.36
      },
      "ko-tko": {
        "count": 11,
        "label": "KO/TKO",
        "percent": 0.39
      },
      "sub": {
        "count": 7,
        "label": "SUB",
        "percent": 0.25
      }
    }
  },
  "status": "Active",
  "trainsAt": "Team Jones",
  "ufcRecord": {
    "draws": 0,
    "losses": 1,
    "lossesByMethod": {
      "decision": 0,
      "dq": 1,
      "ko_tko": 0,
      "submission": 0
    },
    "noContests": 1,
    "text": "22-1-0 (1 NC)",
    "wins": 22,
    "winsByMethod": {
      "decision": 10,
      "dq": 0,
      "ko_tko": 6,
      "submission": 6
    }
  },
  "warning": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `slug` | Unique hyphenated identifier for the fighter used in requests. |
| `division` | The UFC weight class division in which the fighter competes. |
| `reachInches` | Total arm reach of the fighter in inches, returned as a string. |
| `record.text` | Formatted summary string of the fighter's overall professional mixed martial arts record. |
| `ufcRecord.wins` | Total number of bouts won within the UFC promotion. |
| `stats.strikingAccuracy` | Percentage of attempted significant strikes landed, represented as a decimal between 0 and 1. |
| `stats.takedownAccuracy` | Percentage of attempted takedowns completed, represented as a decimal between 0 and 1. |
| `stats.sigStrikesByTarget.head.count` | Total count of significant strikes landed to an opponent's head over the fighter's career. |
| `socialLinks` | Object mapping platform domain names to verified social media profile URLs. |

### Notes

- The required `fighter` slug can be obtained by querying [cito/ufc-search](ufc-search.md).
- To view individual bout-by-bout results rather than aggregated career stats, use [cito/ufc-fighter-fights](ufc-fighter-fights.md).
- Measurement fields like `heightInches`, `reachInches`, `legReachInches`, and `weightLbs` are formatted as strings rather than numeric types.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/ufc-fighter.json`](../../../catalog/models/cito/ufc-fighter.json) · Store page: https://www.sandbase.ai/model/cito/ufc-fighter
