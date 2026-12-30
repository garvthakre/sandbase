# FantasyPros NFL rankings and projections Fantasy Point Lines API: pricing, parameters and code examples

`fantasypros/fantasy-point-lines` · data API · FantasyPros NFL rankings and projections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fantasypros-nfl-rankings-and-projections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fantasypros%2Ffantasy-point-lines#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Market-implied fantasy-point expectations to compare with the consensus projection for a player.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fantasypros%2Ffantasy-point-lines#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fantasypros%2Ffantasy-point-lines#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fantasypros/fantasy-point-lines"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fantasypros/fantasy-point-lines', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fantasypros/fantasy-point-lines", {});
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
	result, err := c.Run(ctx, "fantasypros/fantasy-point-lines", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fantasypros/fantasy-point-lines` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | NFL week. Omit for the current week.  |
| `season` | number |  | Season year; used with week. Omit for the current season.  |

## Details

Returns prediction market lines for NFL player fantasy points, including line values and implied over probabilities. Accepts optional season and week parameters, defaulting to the current season and week if omitted.

### Use cases

- Compare market-implied fantasy point expectations directly against consensus player projections.
- Evaluate betting market sentiment on whether a player will exceed their projected fantasy output.
- Identify high-variance players by tracking market implied over probabilities alongside kickoff times.
- Combine market prediction lines with expert rankings to inform weekly fantasy start-sit decisions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fantasypros/fantasy-point-lines" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `season` | number | No | Season year; used with week. Omit for the current season. |
| `week` | number | No | NFL week. Omit for the current week. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "lines": [
    {
      "event_id": 22025,
      "line": 17.5,
      "over_pct": 65,
      "player_id": 15501,
      "starts_at": "2026-12-29T01:15:00Z",
      "updated": "2026-12-28 16:10:43"
    }
  ],
  "observed_at_ms": 1798475793048,
  "scoring_basis": "PPR",
  "season": 2026,
  "source_url": "https://partners.fantasypros.com/api/v1/nfl-polymarket-fpts.php",
  "sport": "NFL",
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of player prediction lines returned in the response. |
| `lines[].event_id` | Identifier for the game or contest event associated with the prediction market. |
| `lines[].line` | Fantasy point benchmark set by the prediction market in PPR scoring. |
| `lines[].over_pct` | Market-implied probability percentage that the player will score over the line. |
| `lines[].player_id` | FantasyPros player identifier matching the listed market line. |
| `lines[].starts_at` | Scheduled game kickoff time formatted as an ISO 8601 UTC timestamp. |
| `lines[].updated` | Timestamp showing when the prediction line was last refreshed, in YYYY-MM-DD HH:MM:SS format. |
| `scoring_basis` | Fantasy scoring format applied to the lines, such as PPR. |
| `season` | NFL season year for the queried prediction lines. |
| `week` | NFL week number for the queried prediction lines. |

### Notes

- The `lines` array is empty when there are no active prediction markets for the selected week.
- Omit both `season` and `week` to automatically query the currently active NFL week.
- Player IDs returned in `lines[].player_id` can be mapped to player details using [fantasypros/player](player.md) or evaluated alongside consensus estimates from [fantasypros/projections](projections.md).
- Data comes from FantasyPros NFL rankings and projections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fantasypros/fantasy-point-lines.json`](../../../catalog/models/fantasypros/fantasy-point-lines.json) · Store page: https://www.sandbase.ai/model/fantasypros/fantasy-point-lines
