# Cito Valorant Match API: pricing, parameters and code examples

`cito/valorant-match` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fvalorant-match#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one Valorant match: teams, series score, event, stage and veto.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-match#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-match#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/valorant-match", "match_id": "val-match-794135"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/valorant-match', {'match_id': 'val-match-794135'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/valorant-match", {
  "match_id": "val-match-794135"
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
	result, err := c.Run(ctx, "cito/valorant-match", sandbase.Params{
		"match_id": "val-match-794135",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/valorant-match` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | string | yes | Valorant match id or slug, such as val-match-794135, from valorant/matches-upcoming or valorant/matches-past.  |

## Details

The Cito Valorant Match API returns comprehensive details for a single professional Valorant match, including participant teams, series scores, event details, and map veto steps. It accepts a unique match identifier or slug as input. It also provides schedule information, stream broadcast links, and game patch data.

### Use cases

- Displaying detailed results and map selection history on a Valorant match summary page.
- Embedding live stream links and schedule data for an upcoming esports fixture.
- Logging series outcomes and map bans to analyze competitive team veto patterns.
- Updating tournament bracket nodes with final series scores and the winning team identifier.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/valorant-match" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"match_id": "val-match-794135"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `match_id` | string | Yes | Valorant match id or slug, such as val-match-794135, from valorant/matches-upcoming or valorant/matches-past. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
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
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique identifier for the Valorant match, such as 'val-match-794135'. |
| `best_of` | Format of the series, such as 'Bo5' or 'Bo3'. |
| `starts_at` | Scheduled match start date and time formatted as an ISO 8601 UTC timestamp. |
| `status` | Current state of the match, such as 'Completed'. |
| `score.team1` | Total maps won in the series by the first team. |
| `teams.team1_name` | Display name of the first competing team. |
| `streams[].url` | Direct URL to a broadcast stream covering the match. |
| `veto[].action` | Veto operation performed at this step, typically 'ban' or 'pick'. |
| `veto[].map` | Name of the Valorant map targeted in the veto step. |
| `winner_side` | Indicates which side won the match, referencing 'team1' or 'team2'. |

### Notes

- The `match_id` parameter accepts either an internal ID (like 'val-match-794135') or a full match slug retrieved from [cito/valorant-matches-upcoming](valorant-matches-upcoming.md) or [cito/valorant-matches-past](valorant-matches-past.md).
- Individual map-level rounds and player statistics are not included in this endpoint; use [cito/valorant-match-maps](valorant-match-maps.md) for breakdown details.
- The `veto` array follows chronological sequence as indicated by the numeric `step` field in each item.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/valorant-match.json`](../../../catalog/models/cito/valorant-match.json) · Store page: https://www.sandbase.ai/model/cito/valorant-match
