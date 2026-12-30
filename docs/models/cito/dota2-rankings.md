# Cito Dota2 Rankings API: pricing, parameters and code examples

`cito/dota2-rankings` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fdota2-rankings#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get the current Dota 2 team ranking: rank, team and region.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/dota2-rankings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/dota2-rankings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/dota2-rankings", {});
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
	result, err := c.Run(ctx, "cito/dota2-rankings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/dota2-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |

## Details

This API returns the current global competitive rankings for professional Dota 2 teams. It accepts an optional numeric limit to specify the number of ranked teams to retrieve. Each entry provides the team's rank, ID, name, tag, and regional affiliation.

### Use cases

- Displaying an up-to-date global Dota 2 team leaderboard on an esports website.
- Seeding tournament participants or power ranking charts based on official standings.
- Monitoring weekly ranking changes for specific professional organizations.
- Retrieving team IDs for top-performing rosters to query detailed match performance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/dota2-rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows to return, 1 to 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "rankings": [
    {
      "id": "cito-rank-56702",
      "rank": 1,
      "rating": null,
      "region": null,
      "team": {
        "countryCode": "XB",
        "countryName": "CIS",
        "id": "56702",
        "name": "Team Yandex",
        "slug": "team-yandex",
        "tag": "TY",
        "worldRanking": 1
      },
      "teamId": "56702",
      "teamName": "Team Yandex"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rankings[]` | An array of competitive team ranking entries. |
| `rankings[].rank` | The team's current position on the global ranking ladder, starting at 1. |
| `rankings[].teamId` | Unique string identifier for the team. |
| `rankings[].teamName` | The full display name of the team. |
| `rankings[].team.tag` | Short competitive tag or abbreviation representing the team. |
| `rankings[].team.countryCode` | Two-letter code indicating the country or regional division of the team. |
| `rankings[].team.countryName` | The name of the country or broader geographic region associated with the team. |
| `rankings[].team.worldRanking` | The global ranking number assigned to the team. |

### Notes

- The `limit` parameter accepts an integer from 1 to 100 to restrict the number of returned rows.
- Certain attributes such as `rating` and top-level `region` can return `null`.
- Use the returned team IDs with [cito/dota2-team-stats](dota2-team-stats.md) or [cito/dota2-matches-past](dota2-matches-past.md) to retrieve detailed performance records.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/dota2-rankings.json`](../../../catalog/models/cito/dota2-rankings.json) · Store page: https://www.sandbase.ai/model/cito/dota2-rankings
