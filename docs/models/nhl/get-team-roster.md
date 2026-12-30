# NHL Stats & Standings Get Team Roster API: pricing, parameters and code examples

`nhl/get-team-roster` · data API · NHL Stats & Standings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhl-stats-standings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhl%2Fget-team-roster#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Get NHL team rosters grouped by position using a team abbreviation and optional season. Returns player bio details, jersey numbers, and measurements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhl%2Fget-team-roster#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhl%2Fget-team-roster#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhl/get-team-roster", "team_abbrev": "VGK"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhl/get-team-roster', {'team_abbrev': 'VGK'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhl/get-team-roster", {
  "team_abbrev": "VGK"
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
	result, err := c.Run(ctx, "nhl/get-team-roster", sandbase.Params{
		"team_abbrev": "VGK",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhl/get-team-roster` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `season` | string |  | Optional 8-digit season string like '20242025' (defaults to current).  |
| `team_abbrev` | string | yes | 3-letter NHL team abbreviation (e.g. TOR, EDM, BOS).  |

## Details

The NHL Stats & Standings Get Team Roster endpoint returns an NHL team's active player roster grouped into forwards, defensemen, and goalies. It requires a three-letter team abbreviation and optionally accepts an eight-digit season identifier. Each player entry includes biographical details, physical measurements, jersey numbers, and positional information.

### Use cases

- Populate a team page with separate roster sections for forwards, defensemen, and goaltenders.
- Look up a player's official NHL ID to query detailed statistics in downstream endpoints.
- Display physical attributes such as height, weight, and shooting handedness on player profile cards.
- Retrieve historical seasonal rosters by supplying an eight-digit season identifier.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhl/get-team-roster" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"team_abbrev": "VGK"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `season` | string | No | Optional 8-digit season string like '20242025' (defaults to current). |
| `team_abbrev` | string | Yes | 3-letter NHL team abbreviation (e.g. TOR, EDM, BOS). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "defensemen": [
    {
      "birth_country": "SWE",
      "birth_date": "1996-10-27",
      "first_name": "Rasmus",
      "height_in_inches": 73,
      "id": 8478397,
      "last_name": "Andersson",
      "position": "D",
      "shoots_catches": "R",
      "sweater_number": 4,
      "weight_in_pounds": 202
    }
  ],
  "forwards": [
    {
      "birth_country": "RUS",
      "birth_date": "1995-12-14",
      "first_name": "Ivan",
      "height_in_inches": 72,
      "id": 8477964,
      "last_name": "Barbashev",
      "position": "L",
      "shoots_catches": "L",
      "sweater_number": 49,
      "weight_in_pounds": 198
    }
  ],
  "goalies": [
    {
      "birth_country": "CAN",
      "birth_date": "1998-08-13",
      "first_name": "Carter",
      "height_in_inches": 74,
      "id": 8479394,
      "last_name": "Hart",
      "position": "G",
      "shoots_catches": "L",
      "sweater_number": 79,
      "weight_in_pounds": 196
    }
  ],
  "team_abbrev": "VGK"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `team_abbrev` | The 3-letter abbreviation identifying the NHL team. |
| `defensemen[].id` | The unique numeric identifier for the defenseman, used across NHL data endpoints. |
| `defensemen[].sweater_number` | The jersey number worn by the player. |
| `defensemen[].position` | The player's specific position code, such as 'D' for defensemen. |
| `defensemen[].height_in_inches` | The player's height measured in inches. |
| `defensemen[].weight_in_pounds` | The player's weight measured in pounds. |
| `defensemen[].shoots_catches` | The player's shooting or catching hand, represented as 'L' for left or 'R' for right. |
| `forwards[].birth_date` | The player's date of birth in YYYY-MM-DD format. |
| `forwards[].birth_country` | The three-letter country code where the player was born. |
| `goalies[].first_name` | The first name of the goalie. |

### Notes

- The 'team_abbrev' parameter must be a 3-letter code (such as 'VGK', 'TOR', or 'EDM').
- The 'season' parameter accepts an 8-digit format representing two consecutive years (e.g., '20242025') and defaults to the current season when omitted.
- Use the player IDs returned in each group to query detailed player information using the [nhl/get-player](get-player.md) endpoint.
- Data comes from NHL Stats & Standings and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhl/get-team-roster.json`](../../../catalog/models/nhl/get-team-roster.json) · Store page: https://www.sandbase.ai/model/nhl/get-team-roster
