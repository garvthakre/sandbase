# Cito Tennis Player Search API: pricing, parameters and code examples

`cito/tennis-player-search` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ftennis-player-search#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Find an ATP or WTA player's Cito id by name, for the other tennis capabilities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-player-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-player-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/tennis-player-search", "q": "sinner"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/tennis-player-search', {'q': 'sinner'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/tennis-player-search", {
  "q": "sinner"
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
	result, err := c.Run(ctx, "cito/tennis-player-search", sandbase.Params{
		"q": "sinner",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/tennis-player-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Name to search for, such as sinner.  |

## Details

This API searches ATP and WTA tennis players by name or keyword query. It returns a paginated list of matching player profiles containing biographical data, career achievements, ranking history, and Elo ratings across multiple surfaces.

### Use cases

- Look up a player's canonical identifier using their name to query downstream tennis endpoints.
- Check a player's current and career-high singles or doubles rankings and ranking points.
- Retrieve physical attributes and biographical information such as age, height, weight, dominant hand, and country code.
- Evaluate a player's surface-specific Elo ratings across clay, grass, hard, and indoor courts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/tennis-player-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "sinner"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Name to search for, such as sinner. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_next": true,
  "page": 1,
  "page_size": 10,
  "players": [
    {
      "age": 25,
      "backhand": "2H",
      "birthplace": "Innichen, Italy",
      "canonical_id": "atp_206173",
      "career_high_date": "2024-06-10",
      "career_high_doubles_date": "2021-09-27",
      "career_high_doubles_rank": 124,
      "career_high_rank": 1,
      "career_titles": 30,
      "coach": "Simone Vagnozzi, Magnus Norman",
      "country_code": "ITA",
      "country_name": "Italy",
      "current_doubles_rank": null,
      "current_rank": 2,
      "current_rank_points": 7950,
      "dob": "2001-08-16",
      "elo": {
        "clay": 2568.9,
        "effective": {
          "clay": 2707.3,
          "grass": 2536.9,
          "hard": 2789.9,
          "indoor": 2621.4,
          "overall": 2845.8
        },
        "grass": 2227.9,
        "hard": 2733.9,
        "indoor": 2397,
        "matches_rated": 580,
        "overall": 2845.8,
        "ytd": 2220.2,
        "ytd_matches": 47,
        "ytd_season": 2026
      },
      "first_name": "Jannik",
      "full_name": "Jannik Sinner",
      "grand_slam_titles": 5,
      "hand": "R",
      "height_cm": 191,
      "id": "atp_206173",
      "ioc": "ITA",
      "is_active": true,
      "iso_alpha2": "IT",
      "iso_alpha3": "ITA",
      "last_match_date": "2026-07-12",
      "last_name": "Sinner",
      "last_rank": 2,
      "last_rank_date": "2026-12-28",
      "last_rank_points": 7950,
      "legal_name": null,
      "name": "Jannik Sinner",
      "nationality": "Italy",
      "prize_money_usd": 70675661,
      "retired_year": null,
      "status": "active",
      "status_basis": "on_latest_list",
      "titles_count": 36
    }
  ],
  "total": 25,
  "total_pages": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `players[].id` | Unique player identifier used in related tennis endpoints, prefixed by tour (such as 'atp_' or 'wta_'). |
| `players[].canonical_id` | Standard canonical identifier for the player profile. |
| `players[].tour` | Professional tennis circuit the player belongs to, such as 'ATP' or 'WTA'. |
| `players[].current_rank` | Current singles ranking position, or null if unranked or inactive. |
| `players[].career_high_rank` | Highest singles ranking position achieved in the player's career. |
| `players[].prize_money_usd` | Total career prize money earned expressed in USD. |
| `players[].elo.overall` | Player's overall calculated Elo rating across all surfaces. |
| `players[].ytd_record.ytd_wl` | Year-to-date win-loss record represented as a string formatted as 'wins-losses'. |
| `has_next` | Boolean flag indicating whether additional pages of search results are available. |
| `total` | Total number of matching player records found for the search query. |

### Notes

- Search queries are submitted via the 'q' parameter, accepting partial or full player names.
- Responses are paginated, showing the current page number in 'page', page size in 'page_size', total count in 'total', and availability of more records in 'has_next'.
- Use the returned 'id' to query detailed profiles in [cito/tennis-player](tennis-player.md) or match histories in cito/tennis-player-matches.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/tennis-player-search.json`](../../../catalog/models/cito/tennis-player-search.json) · Store page: https://www.sandbase.ai/model/cito/tennis-player-search
