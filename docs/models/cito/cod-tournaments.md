# Cito Cod Tournaments API: pricing, parameters and code examples

`cito/cod-tournaments` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcod-tournaments#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List Call of Duty tournaments (CDL Majors, Championship, Challengers) with ids, season and dates, for cod/tournament-matches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-tournaments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-tournaments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cod-tournaments"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cod-tournaments', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cod-tournaments", {});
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
	result, err := c.Run(ctx, "cito/cod-tournaments", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cod-tournaments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |

## Details

This API returns a paginated list of Call of Duty competitive tournaments, including CDL Majors, Qualifiers, and Championship events. It provides metadata such as event dates, participant counts, season years, and unique tournament identifiers. Requests accept optional pagination parameters to control the number of rows returned and the offset.

### Use cases

- Discover tournament IDs to pass into the match listing endpoints.
- Display an archive of past and upcoming Call of Duty competitive events by season.
- Track the schedule and physical locations for CDL Major and Championship tournaments.
- Filter competitive tiers to distinguish main tournaments from qualifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cod-tournaments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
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
  "limit": 50,
  "offset": 0,
  "total": 532,
  "tournaments": [
    {
      "canonicalId": "cdl-2027-championship",
      "countsForStats": true,
      "endDate": "2027-07-11T00:00:00.000Z",
      "game": "mw4",
      "isCompleted": false,
      "location": "Dallas, United States",
      "masterEventId": "cdl-2027-championship",
      "name": "CDL League Championship ",
      "participantCount": 8,
      "season": "2027",
      "seasonYear": 2027,
      "startDate": "2027-07-08T00:00:00.000Z",
      "tier": "Tournament",
      "tournamentId": "cod-1258"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of tournament records available across all pages. |
| `tournaments[].tournamentId` | The unique identifier string for the tournament, such as cod-1258. |
| `tournaments[].canonicalId` | The canonical URL slug or identifier for the tournament. |
| `tournaments[].name` | The official display name of the tournament or qualifier. |
| `tournaments[].startDate` | The start timestamp of the tournament in ISO 8601 format. |
| `tournaments[].endDate` | The end timestamp of the tournament in ISO 8601 format. |
| `tournaments[].participantCount` | The number of teams participating in the tournament. |
| `tournaments[].tier` | The competition tier or classification, such as Tournament or Qualifier. |
| `tournaments[].isCompleted` | A boolean indicating whether the tournament has finished. |
| `tournaments[].location` | The host city and country where the event takes place, omitted if not applicable. |

### Notes

- Pagination is configured using `limit` (integer from 1 to 100) and `offset` (number of rows to skip).
- Dates are returned as ISO 8601 UTC timestamps.
- Use the returned `tournamentId` with [cito/cod-tournament-matches](cod-tournament-matches.md) to retrieve individual match fixtures for an event.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cod-tournaments.json`](../../../catalog/models/cito/cod-tournaments.json) · Store page: https://www.sandbase.ai/model/cito/cod-tournaments
