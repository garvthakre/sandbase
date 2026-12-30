# Cito Valorant Players API: pricing, parameters and code examples

`cito/valorant-players` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fvalorant-players#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Find Valorant pro players by handle, with country, team and role, for valorant/player-matches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-players#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-players#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/valorant-players"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/valorant-players', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/valorant-players", {});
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
	result, err := c.Run(ctx, "cito/valorant-players", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/valorant-players` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Name to search for, such as tenz.  |
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |

## Details

The Cito Valorant Players API returns directory records for professional Valorant players, including their handle, role, country, team affiliation, and prize earnings. It accepts an optional text search query to filter by player name, along with pagination controls for row limits and offsets. Results can be used to resolve player identifiers for downstream match tracking endpoints.

### Use cases

- Search for a professional Valorant player by handle to retrieve their unique player_id.
- Resolve a player identifier before fetching their match history via the player matches endpoint.
- Build a roster directory displaying player country, competitive role, and current team.
- Track and compare lifetime tournament prize money across professional players.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/valorant-players" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | No | Name to search for, such as tenz. |
| `limit` | number | No | Rows to return, 1 to 100. |
| `offset` | number | No | Rows to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": true,
  "limit": 100,
  "offset": 0,
  "players": [
    {
      "country": "un",
      "country_name": "International",
      "handle": "049",
      "player_id": "val-player-67072",
      "real_name": null,
      "role": "Controller",
      "slug": "049",
      "team": {
        "id": "val-team-14437",
        "name": "Hmm",
        "slug": "hmm",
        "tag": null,
        "team_id": "val-team-14437"
      },
      "total_winnings": "$0",
      "total_winnings_usd": 0
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_more` | Boolean indicator showing if additional player records exist past the current offset. |
| `limit` | The maximum number of player records returned in the response page. |
| `offset` | The number of records skipped from the beginning of the dataset. |
| `players[].player_id` | Unique string identifier for the player, formatted as val-player- followed by numbers. |
| `players[].handle` | Competitive in-game alias or handle used by the player. |
| `players[].role` | The primary competitive role of the player, such as Controller or Duelist. |
| `players[].country_name` | Full name of the player's country of representation, or International if unspecified. |
| `players[].team.name` | Name of the esports organization or roster the player currently represents. |
| `players[].total_winnings_usd` | Cumulative tournament prize earnings for the player expressed as an integer in US dollars. |

### Notes

- Pagination is controlled using the 'limit' parameter (between 1 and 100) and the 'offset' parameter to step through result pages.
- The search filter 'q' matches against player names or handles, such as tenz.
- Retrieve 'players[].player_id' values from this endpoint to query individual game logs via [cito/valorant-player-matches](valorant-player-matches.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/valorant-players.json`](../../../catalog/models/cito/valorant-players.json) · Store page: https://www.sandbase.ai/model/cito/valorant-players
