# Cito Tennis Rankings API: pricing, parameters and code examples

`cito/tennis-rankings` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ftennis-rankings#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get the latest ATP or WTA singles ranking: rank, player and points.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/tennis-rankings", "circuit": "atp"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/tennis-rankings', {'circuit': 'atp'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/tennis-rankings", {
  "circuit": "atp"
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
	result, err := c.Run(ctx, "cito/tennis-rankings", sandbase.Params{
		"circuit": "atp",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/tennis-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `circuit` | string | yes | atp or wta.  |
| `page_size` | number |  | Rows per page, 1 to 100.  |

## Details

The Cito Tennis Rankings API returns current singles ranking tables for professional tennis players. It accepts the circuit identifier—either ATP or WTA—along with optional pagination parameters. Each record provides the player's rank, points, recent rank movements, and country details.

### Use cases

- Displaying the official ATP or WTA top singles leaderboard on a sports media website.
- Tracking weekly ranking changes and points accumulation for professional players.
- Verifying player ranks to determine entry lists and tournament seedings.
- Analyzing the relationship between tournaments played and total points earned.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/tennis-rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"circuit": "atp"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `circuit` | string | Yes | atp or wta. |
| `page` | number | No | Page number, from 1. |
| `page_size` | number | No | Rows per page, 1 to 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_next": true,
  "page": 1,
  "page_size": 50,
  "rankings": [
    {
      "canonical_id": "atp_100644",
      "country_name": "Germany",
      "id": "atp_100644",
      "ioc": "GER",
      "ioc_at_date": "GER",
      "name": "Alexander Zverev",
      "nationality": "Germany",
      "player_id": "atp_100644",
      "player_name": "Alexander Zverev",
      "points": 10350,
      "previous_rank": 1,
      "rank": 1,
      "rank_movement": 0,
      "tournaments_played": 20
    }
  ],
  "total": 100,
  "total_pages": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rankings[].rank` | Current singles ranking position of the player. |
| `rankings[].player_name` | Full name of the ranked tennis player. |
| `rankings[].player_id` | Unique system identifier for the player. |
| `rankings[].points` | Total ranking points accumulated during the ranking period. |
| `rankings[].previous_rank` | Player's singles rank in the preceding ranking cycle. |
| `rankings[].rank_movement` | Net change in rank position relative to the previous cycle. |
| `rankings[].ioc` | Three-letter International Olympic Committee country code. |
| `rankings[].tournaments_played` | Number of tournaments counted toward the player's current point total. |
| `has_next` | Boolean indicating whether subsequent pages of ranking data are available. |
| `total_pages` | Total count of available pagination pages for the request. |

### Notes

- The `circuit` field must be set to either `atp` for men's rankings or `wta` for women's rankings.
- Pagination is controlled using `page` (starting at 1) and `page_size` (accepts values between 1 and 100).
- Player profiles and detailed career records matching the `player_id` can be retrieved using [cito/tennis-player](tennis-player.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/tennis-rankings.json`](../../../catalog/models/cito/tennis-rankings.json) · Store page: https://www.sandbase.ai/model/cito/tennis-rankings
