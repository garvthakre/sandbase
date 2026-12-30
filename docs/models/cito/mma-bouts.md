# Cito Mma Bouts API: pricing, parameters and code examples

`cito/mma-bouts` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fmma-bouts#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List bouts from non-UFC promotions, scheduled and fought, with fighters, weight class, result and method.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fmma-bouts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fmma-bouts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/mma-bouts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/mma-bouts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/mma-bouts", {});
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
	result, err := c.Run(ctx, "cito/mma-bouts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/mma-bouts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `limit` | number |  | Rows to return, 1 to 100.  |
| `promotion` | string |  | Promotion to keep, such as pfl, bellator, one, rizin, pride or strikeforce.  |

## Details

Returns a paginated list of combat sports bouts from non-UFC promotions such as Bellator, PFL, ONE Championship, and RIZIN. Each record contains event details, fighter information, discipline, weight class, and match outcomes. The request accepts optional filters for promotion name, page number, and row limits.

### Use cases

- Track upcoming fight schedules across regional and global promotions outside the UFC.
- Archive historical fight results, finishes, and match records for mixed martial arts competitors.
- Filter fight cards by promotion to monitor event lineups for leagues like ONE or Oktagon.
- Cross-reference non-UFC fighter participation and outcomes for multi-promotion athlete databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/mma-bouts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `promotion` | string | No | Promotion to keep, such as pfl, bellator, one, rizin, pride or strikeforce. |
| `page` | number | No | Page number, from 1. |
| `limit` | number | No | Rows to return, 1 to 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bouts": [
    {
      "boutOrder": 1,
      "cardSegment": "MAIN CARD",
      "catchWeight": null,
      "date": "2027-05-15",
      "discipline": "MMA",
      "eventName": "OKTAGON INFINITY: DÜSSELDORF",
      "eventSlug": "oktagon-107",
      "fighters": [
        {
          "corner": "red",
          "fighterName": "Max Holzer",
          "fighterSlug": "max-holzer",
          "outcome": null,
          "recordAtFight": "12-1-0",
          "totals": null,
          "ufcFighterSlug": null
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
      "id": "oktagon-1613",
      "live": null,
      "method": null,
      "officialStats": false,
      "promotion": "oktagon",
      "referee": null,
      "result": null,
      "resultRound": null,
      "resultTime": null,
      "roundStats": [],
      "scheduledRounds": null,
      "scorecards": null,
      "statsAvailable": false,
      "status": "scheduled",
      "titleFight": false,
      "weightClass": "Bantamweight",
      "weightLimitLbs": "135",
      "winnerFighterSlug": null
    }
  ],
  "hasNextPage": true,
  "limit": 25,
  "page": 1,
  "total": 20328,
  "totalPages": 814
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bouts[].id` | Unique identifier string for the individual bout. |
| `bouts[].eventName` | Full display name of the event hosting the bout. |
| `bouts[].date` | Date the bout is scheduled or occurred, formatted as YYYY-MM-DD. |
| `bouts[].promotion` | Organization hosting the event, such as oktagon, one, or bellator. |
| `bouts[].discipline` | Combat discipline of the match, such as MMA or Kickboxing. |
| `bouts[].weightClass` | Designated weight category for the bout, such as Bantamweight or Featherweight. |
| `bouts[].titleFight` | Boolean flag indicating whether a championship title is on the line. |
| `bouts[].fighters[].fighterName` | Full name of the assigned competitor. |
| `bouts[].fighters[].corner` | Assigned ring or cage corner for the fighter, designated as red or blue. |
| `total` | Total count of bouts matching the requested filter parameters across all pages. |

### Notes

- Results are paginated using the page and limit parameters, where limit accepts values from 1 to 100.
- Filter matches by organization using the promotion parameter with values like pfl, bellator, one, rizin, pride, or strikeforce.
- For scheduled fights or promotions without detailed metrics, result attributes, method, and statistics arrays will be null or empty.
- Use [cito/mma-fighter](mma-fighter.md) and [cito/mma-fighter-fights](mma-fighter-fights.md) to query individual profile and fight history data using the fighterSlug values.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/mma-bouts.json`](../../../catalog/models/cito/mma-bouts.json) · Store page: https://www.sandbase.ai/model/cito/mma-bouts
