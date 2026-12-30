# Cito Valorant Matches Upcoming API: pricing, parameters and code examples

`cito/valorant-matches-upcoming` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fvalorant-matches-upcoming#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List scheduled professional Valorant matches, soonest first, with event, stage and teams.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-matches-upcoming#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-matches-upcoming#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/valorant-matches-upcoming"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/valorant-matches-upcoming', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/valorant-matches-upcoming", {});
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
	result, err := c.Run(ctx, "cito/valorant-matches-upcoming", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/valorant-matches-upcoming` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |

## Details

This API returns scheduled upcoming professional Valorant matches ordered chronologically by start time. It provides fixture details including tournament names, tournament stages, team pairings, format structures, and broadcast stream URLs. Requests accept optional pagination parameters to control page size and offset.

### Use cases

- Populate an upcoming match calendar or schedule widget on an esports website.
- Send automated match reminders or notifications prior to match start times.
- Direct viewers to live broadcasts by aggregating official Twitch stream links for each fixture.
- Collect match IDs to query detailed fixture views or map listings before games begin.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/valorant-matches-upcoming" \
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
  "has_more": true,
  "limit": 50,
  "matches": [
    {
      "best_of": "Bo3",
      "event_id": "val-event-3178",
      "event_name": "VCT 2027: Americas Kickoff",
      "id": "val-match-801967",
      "match_date": "2027-01-03T00:00:00.000Z",
      "patch": null,
      "score": {
        "team1": null,
        "team2": null
      },
      "slug": "tbd-vct-2027-americas-kickoff-lr4",
      "stage_name": "Main Event–Lower Round 4",
      "starts_at": "2027-01-03T20:00:00.000Z",
      "status": "Upcoming",
      "streams": [
        {
          "name": "VCT Americas",
          "platform": "twitch",
          "type": "stream",
          "url": "https://www.twitch.tv/valorant_americas"
        }
      ],
      "teams": {
        "team1_id": null,
        "team1_name": "TBD",
        "team1_slug": null,
        "team1_tag": null,
        "team2_id": null,
        "team2_name": "TBD",
        "team2_slug": null,
        "team2_tag": null
      },
      "veto": [],
      "veto_text": null,
      "winner_side": null
    }
  ],
  "offset": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].id` | Unique identifier for the scheduled match. |
| `matches[].starts_at` | Scheduled match start date and time formatted as an ISO 8601 UTC timestamp. |
| `matches[].best_of` | Series format describing the maximum map count, such as Bo3 or Bo5. |
| `matches[].event_name` | Full name of the tournament or event. |
| `matches[].stage_name` | Specific phase, bracket round, or division within the tournament. |
| `matches[].teams.team1_name` | Display name of the first competing team, or TBD if yet to be determined. |
| `matches[].streams[].url` | Direct URL to the official live broadcast for the match. |
| `has_more` | Boolean flag indicating if additional matches exist beyond the current page. |

### Notes

- Pagination is configured via the limit parameter (1 to 100) and the offset parameter.
- Unresolved bracket slots display team names as TBD and set team identifiers to null.
- To view completed fixtures or map results, consult [cito/valorant-matches-past](valorant-matches-past.md) or [cito/valorant-match](valorant-match.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/valorant-matches-upcoming.json`](../../../catalog/models/cito/valorant-matches-upcoming.json) · Store page: https://www.sandbase.ai/model/cito/valorant-matches-upcoming
