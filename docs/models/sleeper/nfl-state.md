# Sleeper Nfl State API: pricing, parameters and code examples

`sleeper/nfl-state` · data API · Sleeper · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sleeper.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sleeper%2Fnfl-state#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the current week before asking for matchups, transactions or lineup advice.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fnfl-state#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fnfl-state#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sleeper/nfl-state"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sleeper/nfl-state', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sleeper/nfl-state", {});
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
	result, err := c.Run(ctx, "sleeper/nfl-state", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sleeper/nfl-state` with the body above minus `model`.

## Details

This API returns the current state of the NFL on the Sleeper platform, including the active season year, current week, and season phase. It requires no input parameters or request body. Call this endpoint first to determine the current week before requesting week-sensitive league or player information.

### Use cases

- Identify the current NFL week to query week-specific endpoints like matchups.
- Check whether the NFL is currently in the pre-season, regular season, post-season, or off-season.
- Determine the active season year to construct requests for new fantasy leagues.
- Trigger automated data pipelines only when the season phase is set to regular or post.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sleeper/nfl-state" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "display_week": 16,
  "league_season": "2026",
  "observed_at_ms": 1798478316394,
  "previous_season": "2025",
  "season": "2026",
  "season_start_date": "2026-09-09",
  "season_type": "regular",
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `week` | Current active NFL week number as an integer. |
| `display_week` | Week number intended for user-facing display as an integer. |
| `season` | Current NFL season year as a four-digit string. |
| `season_type` | Current phase of the NFL calendar, such as 'pre', 'regular', 'post', or 'off'. |
| `season_start_date` | Calendar start date of the regular season in YYYY-MM-DD format. |
| `previous_season` | Prior NFL season year as a four-digit string. |
| `league_season` | Season year currently associated with active fantasy leagues as a string. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the state snapshot was generated. |

### Notes

- This endpoint takes no path, query, or body parameters.
- Values from `season` and `week` can be passed directly to week-dependent resources like [sleeper/matchups](matchups.md) and [sleeper/transactions](transactions.md).
- During the off-season, `season_type` reports as 'off', and `week` typically reflects the final week of the previous season or week 0.
- Data comes from Sleeper and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sleeper/nfl-state.json`](../../../catalog/models/sleeper/nfl-state.json) · Store page: https://www.sandbase.ai/model/sleeper/nfl-state
