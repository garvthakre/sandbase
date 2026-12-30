# NFL.com Team Roster API: pricing, parameters and code examples

`nfl/team-roster` · data API · NFL.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nfl-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nfl%2Fteam-roster#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The user asks for a team's roster, depth or who plays a position for a club.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nfl%2Fteam-roster#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nfl%2Fteam-roster#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nfl/team-roster", "team": "10400610-c40e-a673-1743-2ce2a5d5d731"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nfl/team-roster', {'team': '10400610-c40e-a673-1743-2ce2a5d5d731'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nfl/team-roster", {
  "team": "10400610-c40e-a673-1743-2ce2a5d5d731"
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
	result, err := c.Run(ctx, "nfl/team-roster", sandbase.Params{
		"team": "10400610-c40e-a673-1743-2ce2a5d5d731",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nfl/team-roster` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string | yes | Club UUID (e.g. 10400200-f401-4e53-5175-0974e4f16cf7) or NFL abbreviation (ATL, AZ, KC, LAR, LV, WAS...). Pattern: ^[A-Za-z0-9-]+$.  |
| `season` | number |  | Season year (e.g. 2026). Defaults to the current league calendar season.  |
| `position` | string |  | Restrict to one position code (QB, RB, WR, TE, T, G, C, DE, DT, LB, CB, S, K, P, LS) or position group (OL, DL, DB, SPEC). Pattern: ^[A-Za-z]+$.  |
| `season_type` | string |  | Season type: PRE, REG or POST (case-insensitive). Defaults to the current calendar phase, REG for other seasons. Pattern: ^([Pp][Rr][Ee]\|[Rr][Ee][Gg]\|[Pp][Oo][Ss][Tt])$.  |

## Details

This API returns the full player roster and club details for an NFL team across a specified season and season phase. It requires a team identifier such as an abbreviation or UUID, and supports optional filters for specific positions, season year, and season type.

### Use cases

- Displaying a club's active roster with jersey numbers, positions, and player headshots.
- Filtering a team roster by position group such as offensive line or defensive backs.
- Looking up physical metrics, college backgrounds, and NFL experience for individual players.
- Mapping player identifiers like GSIS ID and ESB ID across sports tracking databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nfl/team-roster" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"team": "10400610-c40e-a673-1743-2ce2a5d5d731"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `position` | string | No | Restrict to one position code (QB, RB, WR, TE, T, G, C, DE, DT, LB, CB, S, K, P, LS) or position group (OL, DL, DB, SPEC). Pattern: ^[A-Za-z]+$. |
| `season` | number | No | Season year (e.g. 2026). Defaults to the current league calendar season. |
| `season_type` | string | No | Season type: PRE, REG or POST (case-insensitive). Defaults to the current calendar phase, REG for other seasons. Pattern: ^([Pp][Rr][Ee]/[Rr][Ee][Gg]/[Pp][Oo][Ss][Tt])$. |
| `team` | string | Yes | Club UUID (e.g. 10400200-f401-4e53-5175-0974e4f16cf7) or NFL abbreviation (ATL, AZ, KC, LAR, LV, WAS...). Pattern: ^[A-Za-z0-9-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 83,
  "country": "US",
  "language": "en",
  "observed_at_ms": 1798475789201,
  "players": [
    {
      "birth_date": "1996-05-21",
      "college_names": [
        "Wyoming"
      ],
      "display_name": "Josh Allen",
      "esb_id": "ALL529264",
      "first_name": "Joshua",
      "gsis_id": "00-0034857",
      "headshot_url": "https://static.www.nfl.com/image/upload/t_q-best/league/ynrhq9iv30ysjpwmrfdv",
      "height_in": 77,
      "id": "3200414c-4c52-9264-bedc-c4ddaf201fe7",
      "international_exempt": false,
      "jersey_number": "17",
      "last_name": "Allen",
      "nfl_experience": 9,
      "position": "QB",
      "position_group": "QB",
      "status": "ACT",
      "weight_lb": 237
    }
  ],
  "position": null,
  "roster_size": 83,
  "season": 2026,
  "season_type": "REG",
  "source_url": "https://www.nfl.com/teams/buffalo-bills/roster",
  "team": {
    "abbreviation": "BUF",
    "conference": "AFC",
    "conference_name": "American Football Conference",
    "division": "AFC East",
    "full_name": "Buffalo Bills",
    "id": "10400610-c40e-a673-1743-2ce2a5d5d731",
    "location": "Buffalo",
    "logo_url": "https://static.www.nfl.com/t_q-best/league/api/clubs/logos/BUF",
    "nfl_shop_url": null,
    "nickname": "Bills",
    "official_website_url": null,
    "owners": null,
    "primary_color": null,
    "secondary_color": null,
    "socials": [],
    "venues": [
      {
        "city": "Orchard Park",
        "country": "USA",
        "id": "00085780-1313-e95c-caa9-c352f75eb57e",
        "name": "Highmark Stadium"
      }
    ],
    "web_url": "https://www.nfl.com/teams/buffalo-bills/",
    "year_established": null
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `roster_size` | Total number of players listed on the roster for the requested team and filters. |
| `players[].display_name` | Full formatted name of the player. |
| `players[].jersey_number` | Assigned uniform jersey number as a string. |
| `players[].position` | On-field position abbreviation (e.g., QB, OT). |
| `players[].height_in` | Player height measured in inches. |
| `players[].weight_lb` | Player weight measured in pounds. |
| `players[].status` | Current roster status code, such as ACT for active. |
| `players[].gsis_id` | Official NFL Game Statistics and Information System identifier string. |
| `team.abbreviation` | Official three-letter abbreviation for the club. |

### Notes

- The team parameter accepts either a standard abbreviation like KC or a club UUID retrieved from [nfl/teams](teams.md).
- Omitting season or season_type defaults the query to the current league year and the active calendar phase.
- The position parameter filters by individual positions (e.g., QB, WR) or position groups (OL, DL, DB, SPEC).
- To track game-day availability and health designations for these players, consult [nfl/injury-report](injury-report.md).
- Data comes from NFL.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nfl/team-roster.json`](../../../catalog/models/nfl/team-roster.json) · Store page: https://www.sandbase.ai/model/nfl/team-roster
