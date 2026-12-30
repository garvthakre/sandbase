# Cito Valorant Event Matches API: pricing, parameters and code examples

`cito/valorant-event-matches` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fvalorant-event-matches#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List the matches of one Valorant event, played and scheduled.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-event-matches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-event-matches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/valorant-event-matches", "event": "val-event-3177"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/valorant-event-matches', {'event': 'val-event-3177'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/valorant-event-matches", {
  "event": "val-event-3177"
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
	result, err := c.Run(ctx, "cito/valorant-event-matches", sandbase.Params{
		"event": "val-event-3177",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/valorant-event-matches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `event` | string | yes | Event id or slug, such as val-event-3177, from valorant/events.  |
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |

## Details

Returns a paginated list of matches for a specific Valorant tournament or event, covering both scheduled and completed series. It requires an event identifier or slug and supports standard pagination controls.

### Use cases

- Display the complete match schedule and past results on an event tournament page.
- Extract map veto sequences and final scores for analytical reports on tournament meta.
- Aggregate live stream URLs across Twitch and YouTube for active event matches.
- Identify which team advanced by checking match status and winner side designations across tournament stages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/valorant-event-matches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"event": "val-event-3177"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `event` | string | Yes | Event id or slug, such as val-event-3177, from valorant/events. |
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
      "best_of": "Bo5",
      "event_id": "val-event-3177",
      "event_name": "VCT 2027: EMEA Kickoff - Türkiye Qualifier",
      "id": "val-match-794135",
      "match_date": "2026-12-06T00:00:00.000Z",
      "patch": "Patch 13.10",
      "score": {
        "team1": 3,
        "team2": 0
      },
      "slug": "galatasaray-esports-vs-eternal-fire-vct-2027-emea-kickoff-t-rkiye-qualifier-playoffs-gf",
      "stage_name": "Playoffs–Grand Final",
      "starts_at": "2026-12-06T15:00:00.000Z",
      "status": "Completed",
      "streams": [
        {
          "name": "VAL TR",
          "platform": "twitch",
          "type": "stream",
          "url": "https://www.twitch.tv/valorant_tur"
        }
      ],
      "teams": {
        "team1_id": "val-team-4572",
        "team1_name": "Galatasaray",
        "team1_slug": "galatasaray",
        "team1_tag": "GS",
        "team2_id": "val-team-6392",
        "team2_name": "Eternal Fire",
        "team2_slug": "eternal-fire",
        "team2_tag": "EF"
      },
      "veto": [
        {
          "action": "ban",
          "map": "Lotus",
          "step": 1,
          "team": "GS"
        }
      ],
      "veto_text": "GS ban Lotus; EF ban Bind; GS pick Haven; EF pick Corrode; GS pick Sunset; EF pick Summit; Abyss remains",
      "winner_side": "team1"
    }
  ],
  "offset": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_more` | Boolean flag indicating whether additional matches are available beyond the current offset. |
| `matches[].id` | Unique identifier for the match, formatted with a 'val-match-' prefix. |
| `matches[].stage_name` | The phase of the tournament where the match takes place, such as 'Playoffs–Grand Final'. |
| `matches[].starts_at` | Scheduled start time of the match expressed as an ISO 8601 UTC timestamp. |
| `matches[].score` | Object containing the map win counts for 'team1' and 'team2'. |
| `matches[].teams` | Object detailing the IDs, names, slugs, and abbreviated tags for both participating teams. |
| `matches[].streams[].url` | Direct URL to a live stream broadcast of the match on platforms like Twitch or YouTube. |
| `matches[].veto[]` | Array recording the step-by-step map pick and ban actions, including the step number, map name, team tag, and action type. |
| `matches[].winner_side` | The winning side of the series, recorded as either 'team1' or 'team2'. |

### Notes

- The required 'event' parameter accepts an event ID or slug, which can be retrieved using [cito/valorant-events](valorant-events.md).
- Pagination is handled using 'limit' (1 to 100, defaulting to 50 in responses) and 'offset' to advance through match rows.
- For detailed per-map statistics and round breakdowns of an individual match, use [cito/valorant-match-maps](valorant-match-maps.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/valorant-event-matches.json`](../../../catalog/models/cito/valorant-event-matches.json) · Store page: https://www.sandbase.ai/model/cito/valorant-event-matches
