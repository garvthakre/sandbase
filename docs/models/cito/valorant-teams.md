# Cito Valorant Teams API: pricing, parameters and code examples

`cito/valorant-teams` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fvalorant-teams#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Find Valorant teams by name, with region and active roster, for valorant/team-matches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-teams#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-teams#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/valorant-teams"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/valorant-teams', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/valorant-teams", {});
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
	result, err := c.Run(ctx, "cito/valorant-teams", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/valorant-teams` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Name to search for, such as sentinels.  |
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |

## Details

This API returns a paginated list of competitive Valorant teams, including their regional information, rating metrics, active player rosters, staff, and social links. Users can filter teams by keyword or query without parameters to browse the full directory. The resulting team identifiers can be used to query specific team match schedules.

### Use cases

- Look up a Valorant team by name to retrieve its persistent team_id.
- Display a team's active roster including player roles, real names, and nationalities.
- Retrieve win-loss records and rank ratings across professional Valorant regions.
- Collect team IDs to fetch match histories from the valorant-team-matches endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/valorant-teams" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | No | Name to search for, such as sentinels. |
| `limit` | number | No | Rows to return, 1 to 100. |
| `offset` | number | No | Rows to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": true,
  "limit": 100,
  "offset": 0,
  "teams": [
    {
      "country": "Brazil",
      "name": "2Game Esports",
      "rank": 1,
      "rating": 1808,
      "rating_as_of": "2026-12-21T15:17:44.405Z",
      "rating_model": "team_profile",
      "record": {
        "losses": 12,
        "wins": 26
      },
      "region": "Brazil",
      "roster": [
        {
          "alias": "gobera",
          "captain": false,
          "country": "BR",
          "country_name": "Brazil",
          "handle": "gobera",
          "join_date": null,
          "player_id": "val-player-14950",
          "real_name": "Vitor Gobo",
          "role": "Duelist",
          "slug": "gobera"
        }
      ],
      "slug": "2game-esports",
      "socials": [
        {
          "handle": null,
          "platform": "website",
          "url": "https://2game.com/"
        }
      ],
      "staff": [
        {
          "alias": "gaabxx",
          "captain": false,
          "country": "BR",
          "country_name": "Brazil",
          "handle": "gaabxx",
          "join_date": null,
          "player_id": "val-player-3157",
          "real_name": "Gabriel Carli",
          "role": "head coach",
          "slug": "gaabxx"
        }
      ],
      "synced_at": "2026-12-21T15:17:44.405Z",
      "tag": "2G",
      "team_id": "val-team-15072"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_more` | Boolean indicating whether additional teams exist beyond the current offset. |
| `teams[].team_id` | Unique string identifier for the team, formatted with a val-team- prefix. |
| `teams[].name` | Official display name of the esports organization or team. |
| `teams[].region` | Competitive region the team participates in, such as Brazil or Asia-Pacific. |
| `teams[].rating` | Numerical team skill rating based on the rating_model profile. |
| `teams[].record.wins` | Total count of registered match wins for the team. |
| `teams[].roster[].player_id` | Unique string identifier for the player, formatted with a val-player- prefix. |
| `teams[].roster[].role` | In-game role assigned to the player, such as Duelist, Controller, Initiator, or Sentinel. |
| `teams[].staff[].role` | Staff member's position within the team, such as head coach, coach, analyst, or manager. |

### Notes

- Pagination is handled using offset and limit parameters, where limit accepts values from 1 to 100.
- An empty request body returns the top-ranked teams across all regions ordered by rank.
- Use the retrieved team_id values with [cito/valorant-team-matches](valorant-team-matches.md) to pull historical and upcoming matches for a specific team.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/valorant-teams.json`](../../../catalog/models/cito/valorant-teams.json) · Store page: https://www.sandbase.ai/model/cito/valorant-teams
