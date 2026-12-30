# Cito Cod Matches Past API: pricing, parameters and code examples

`cito/cod-matches-past` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcod-matches-past#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List completed Call of Duty esports matches, newest first, with the series score and winner.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-matches-past#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-matches-past#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cod-matches-past", "limit": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cod-matches-past', {'limit': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cod-matches-past", {
  "limit": 10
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
	result, err := c.Run(ctx, "cito/cod-matches-past", sandbase.Params{
		"limit": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cod-matches-past` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |

## Details

Returns a paginated list of completed Call of Duty esports matches ordered from newest to oldest. Each record includes team information, series scores, tournament metadata, and the winning team slug. The endpoint accepts optional pagination parameters to control the page size and offset.

### Use cases

- Displaying recent Call of Duty League results and series scores on an esports match tracker.
- Auditing past head-to-head records between two specific competitive teams.
- Archiving completed tournament match outcomes by season and stage.
- Retrieving match IDs to fetch detailed game metrics using [cito/cod-match](cod-match.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cod-matches-past" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows to return, 1 to 100. |
| `offset` | number | No | Rows to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "hasMore": true,
  "limit": 10,
  "matches": [
    {
      "bestOf": 7,
      "id": "9f8b725c-30f4-46f2-970e-180a1bf7a587",
      "matchDate": "2026-12-13T23:30:00.000Z",
      "matchId": "13493",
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
        "streamUrl": null,
        "tier": "Tournament",
        "tournamentId": "cod-1245"
      },
      "vodUrl": null,
      "winnerSlug": "faze-vegas"
    }
  ],
  "offset": 0,
  "page": 1,
  "total": 5228,
  "totalPages": 523
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].matchId` | Unique numeric identifier for the match as a string. |
| `matches[].matchDate` | Scheduled start time of the match in ISO 8601 UTC format. |
| `matches[].bestOf` | Maximum number of maps scheduled for the match series. |
| `matches[].round` | Name of the tournament bracket round, such as Grand Finals or Elimination Finals. |
| `matches[].score.formatted` | Final series score represented as a hyphen-separated string, such as 4-1. |
| `matches[].winnerSlug` | Slug identifier of the team that won the series. |
| `matches[].tournament.name` | Official title of the tournament event. |
| `hasMore` | Boolean indicating whether more match records are available after the current page. |
| `total` | Total count of past match records available in the dataset. |

### Notes

- Pagination is handled via `limit` (accepts integers from 1 to 100) and `offset` (number of rows to skip).
- Matches are returned in reverse chronological order, showing the most recently completed matches first.
- For upcoming or live scheduled games rather than completed games, use [cito/cod-matches-upcoming](cod-matches-upcoming.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cod-matches-past.json`](../../../catalog/models/cito/cod-matches-past.json) · Store page: https://www.sandbase.ai/model/cito/cod-matches-past
