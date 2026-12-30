# FantasyPros NFL rankings and projections Search Players API: pricing, parameters and code examples

`fantasypros/search-players` · data API · FantasyPros NFL rankings and projections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fantasypros-nfl-rankings-and-projections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fantasypros%2Fsearch-players#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To resolve a player name to the player_id the player function needs, or to find the player's page URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fantasypros%2Fsearch-players#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fantasypros%2Fsearch-players#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fantasypros/search-players", "query": "gibbs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fantasypros/search-players', {'query': 'gibbs'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fantasypros/search-players", {
  "query": "gibbs"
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
	result, err := c.Run(ctx, "fantasypros/search-players", sandbase.Params{
		"query": "gibbs",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fantasypros/search-players` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Name fragment, for example gibbs or jahmyr gi.  |
| `sport` | string |  | Keep only players of this sport (the site searches every sport). Omit for all.  |

## Details

This API searches for athletes across sports using a name fragment and an optional sport filter. It returns matching profiles containing their unique FantasyPros player ID, team, position eligibility, sport, profile URL, and current Expert Consensus Ranking (ECR). Queries that yield no results return an empty list with a successful status.

### Use cases

- Resolve a player's name to a FantasyPros player_id for use in [fantasypros/player](player.md).
- Obtain direct profile URLs to player pages on FantasyPros.
- Check a player's current team assignment, free-agent status, and position eligibility.
- Look up a player's current overall Expert Consensus Ranking value across all positions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fantasypros/search-players" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "gibbs"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Name fragment, for example gibbs or jahmyr gi. |
| `sport` | string | No | Keep only players of this sport (the site searches every sport). Omit for all. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "observed_at_ms": 1798475795150,
  "players": [
    {
      "ecr": 1,
      "eligibility": "RB",
      "free_agent": false,
      "name": "Jahmyr Gibbs",
      "player_id": 22968,
      "player_url": "https://www.fantasypros.com/nfl/players/jahmyr-gibbs.php",
      "short_name": "J. Gibbs",
      "sport": "NFL",
      "team": "DET"
    }
  ],
  "query": "gibbs",
  "result_types": [
    "player"
  ],
  "source_url": "https://api.fantasypros.com/v2/ajax/search.php?include=all&q=gibbs",
  "sport": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of player profiles matching the search criteria. |
| `players[].player_id` | The unique integer identifier assigned to the player by FantasyPros. |
| `players[].name` | The full name of the player. |
| `players[].short_name` | Abbreviated name format consisting of the first initial and surname. |
| `players[].sport` | The sports league code associated with the player, such as NFL or NBA. |
| `players[].team` | The abbreviation of the player's current team, or FA for free agents. |
| `players[].eligibility` | The position code the player is eligible for, such as RB or LB. |
| `players[].ecr` | The player's current overall Expert Consensus Rank as an integer, where 999 indicates unranked. |
| `players[].free_agent` | Boolean flag indicating whether the player is currently an unsigned free agent. |
| `players[].player_url` | The full web URL to the player's profile page on FantasyPros. |

### Notes

- By default, the query searches across all sports; provide the sport parameter (for example, NFL) to filter down to a single league.
- When a search query matches no players, the API returns a 200 success response with count set to 0 and an empty players array.
- Use the returned player_id value to retrieve profile details and season data from [fantasypros/player](player.md).
- Data comes from FantasyPros NFL rankings and projections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fantasypros/search-players.json`](../../../catalog/models/fantasypros/search-players.json) · Store page: https://www.sandbase.ai/model/fantasypros/search-players
