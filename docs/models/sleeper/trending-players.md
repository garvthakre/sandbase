# Sleeper Trending Players API: pricing, parameters and code examples

`sleeper/trending-players` · data API · Sleeper · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sleeper.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sleeper%2Ftrending-players#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Waiver-wire ideas; check the flags before suggesting a pickup.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Ftrending-players#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Ftrending-players#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sleeper/trending-players", "type": "add"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sleeper/trending-players', {'type': 'add'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sleeper/trending-players", {
  "type": "add"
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
	result, err := c.Run(ctx, "sleeper/trending-players", sandbase.Params{
		"type": "add",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sleeper/trending-players` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string | yes | add or drop.  |
| `limit` | number |  | Default 10.  |
| `lookback_hours` | number |  | Default 24.  |

## Details

This API returns the most frequently added or dropped NFL players across all Sleeper leagues over a specified time window. Each player record includes total transaction counts alongside real-time injury, bye week, game schedule, and roster lock statuses. Requests require setting the transaction type to either add or drop, with optional parameters for lookback duration and result limit.

### Use cases

- Identify top waiver-wire targets to suggest player pickups to fantasy managers.
- Monitor widely dropped players to assess consensus cut candidates.
- Screen trending pickups against game lock and injury flags before making roster change recommendations.
- Analyze market transaction volume spikes following weekly injury reports or depth chart changes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sleeper/trending-players" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"type": "add"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Default 10. |
| `lookback_hours` | number | No | Default 24. |
| `type` | string | Yes | add or drop. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "lookback_hours": 24,
  "observed_at_ms": 1798475977385,
  "players": [
    {
      "bye_week": 6,
      "count": 305688,
      "depth_chart_order": 3,
      "depth_chart_position": "LWR",
      "fantasy_positions": [
        "WR"
      ],
      "flags": [],
      "game": {
        "date": "2026-12-28",
        "game_id": "202611611",
        "home": true,
        "opponent": "NYG",
        "status": "pre_game"
      },
      "injury_body_part": null,
      "injury_start_date": null,
      "injury_status": null,
      "locked": false,
      "name": "Isaac TeSlaa",
      "on_bye": false,
      "player_id": "12535",
      "position": "WR",
      "practice_participation": null,
      "status": "Active",
      "team": "DET",
      "week": 16,
      "years_exp": 1
    }
  ],
  "season": "2026",
  "type": "add",
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `lookback_hours` | Number of hours evaluated for add or drop activity. |
| `observed_at_ms` | Unix timestamp in milliseconds when the trend data was calculated. |
| `players[].player_id` | Unique string identifier for the NFL player. |
| `players[].name` | Full name of the player. |
| `players[].count` | Total number of leagues that added or dropped the player within the lookback period. |
| `players[].locked` | Boolean indicating whether the player's game has started or finished, which prevents lineup moves. |
| `players[].flags` | List of string warning tags affecting availability, such as locked, out, or bye. |
| `players[].game.status` | Matchup status for the current week, such as pre_game or complete. |
| `players[].on_bye` | Boolean indicating whether the player's team is on a bye during the active week. |

### Notes

- The type parameter must be specified as either add or drop.
- The default lookback window is 24 hours via lookback_hours, and the default result limit is 10 players.
- Players marked with locked as true or flagged with locked should not be recommended for adds, drops, or lineup changes.
- For static player biographical and metadata profiles, use [sleeper/players](players.md).
- Data comes from Sleeper and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sleeper/trending-players.json`](../../../catalog/models/sleeper/trending-players.json) · Store page: https://www.sandbase.ai/model/sleeper/trending-players
