# Cito Valorant Matches Past API: pricing, parameters and code examples

`cito/valorant-matches-past` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fvalorant-matches-past#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List completed professional Valorant matches, newest first, with the series score; valorant/match-maps has each map.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-matches-past#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-matches-past#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/valorant-matches-past"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/valorant-matches-past', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/valorant-matches-past", {});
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
	result, err := c.Run(ctx, "cito/valorant-matches-past", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/valorant-matches-past` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |

## Details

This API retrieves a list of completed professional Valorant matches arranged newest first, including series scores, participating teams, and event details. It accepts optional pagination parameters in the request body to control the number of records returned and offset index.

### Use cases

- Displaying recent match results and final series scores on an esports news portal.
- Tracking match histories and win-loss outcomes for professional Valorant teams.
- Monitoring tournament outcomes across specific competitive stages and events.
- Extracting match identifiers to fetch individual map performance metrics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/valorant-matches-past" \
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
      "best_of": "Bo5",
      "event_id": "val-event-3247",
      "event_name": "TESFED Turkish Cup 2026",
      "id": "val-match-802310",
      "match_date": "2026-12-27T00:00:00.000Z",
      "patch": "Patch 13.11",
      "score": {
        "team1": 3,
        "team2": 0
      },
      "slug": "fut-esports-vs-eternal-fire-tesfed-turkish-cup-2026-main-event-gf",
      "stage_name": "Main Event: Grand Final",
      "starts_at": "2026-12-27T12:00:00.000Z",
      "status": "Completed",
      "streams": [
        {
          "name": "TESFED",
          "platform": "youtube",
          "type": "stream",
          "url": "https://www.youtube.com/@turkiyeesporfederasyonu/live"
        }
      ],
      "teams": {
        "team1_id": "val-team-1184",
        "team1_name": "FUT Esports",
        "team1_slug": "fut-esports",
        "team1_tag": "FUT",
        "team2_id": "val-team-6392",
        "team2_name": "Eternal Fire",
        "team2_slug": "eternal-fire",
        "team2_tag": "EF"
      },
      "veto": [
        {
          "action": "ban",
          "map": "Corrode",
          "step": 1,
          "team": "FUT"
        }
      ],
      "veto_text": "FUT ban Corrode; FUT ban Abyss; FUT pick Bind; EF pick Summit; FUT pick Lotus; EF pick Haven; Sunset remains",
      "winner_side": "team1"
    }
  ],
  "offset": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_more` | Boolean indicating whether additional match records are available beyond the current page. |
| `matches[].id` | Unique identifier string for the completed match, prefixed with 'val-match-'. |
| `matches[].event_name` | Name of the tournament or event hosting the match. |
| `matches[].starts_at` | Scheduled match start date and time formatted as an ISO 8601 UTC timestamp. |
| `matches[].score.team1` | Number of maps won in the series by the first team. |
| `matches[].teams.team1_name` | Full name of the first competing team. |
| `matches[].winner_side` | Specifies which side won the match, either 'team1' or 'team2'. |
| `matches[].veto[].action` | Map selection action taken during the veto process, such as 'ban' or 'pick'. |
| `matches[].streams[].url` | Direct URL link to the official live stream or broadcast of the match. |

### Notes

- Pagination is configured using `limit` (integer between 1 and 100) and `offset` (number of rows to skip).
- Veto lists and stream arrays may be empty if broadcast details or veto phases were not recorded.
- To view per-map statistics and individual game results for any match, use [cito/valorant-match-maps](valorant-match-maps.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/valorant-matches-past.json`](../../../catalog/models/cito/valorant-matches-past.json) · Store page: https://www.sandbase.ai/model/cito/valorant-matches-past
