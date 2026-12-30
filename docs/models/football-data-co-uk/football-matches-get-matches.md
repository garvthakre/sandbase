# Football-Data.co.uk Football Matches Get Matches API: pricing, parameters and code examples

`football-data-co-uk/football-matches-get-matches` · data API · Football-Data.co.uk · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/football-data-co-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=football-data-co-uk%2Ffootball-matches-get-matches#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for main European leagues (E0-E3, EC, SC0-SC3, D1-D2, I1-I2, SP1-SP2, F1-F2, N1, B1, P1, T1, G1).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=football-data-co-uk%2Ffootball-matches-get-matches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=football-data-co-uk%2Ffootball-matches-get-matches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "football-data-co-uk/football-matches-get-matches", "div_code": "E0", "season_code": "2526"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('football-data-co-uk/football-matches-get-matches', {'div_code': 'E0', 'season_code': '2526'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("football-data-co-uk/football-matches-get-matches", {
  "div_code": "E0",
  "season_code": "2526"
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
	result, err := c.Run(ctx, "football-data-co-uk/football-matches-get-matches", sandbase.Params{
		"div_code": "E0",
		"season_code": "2526",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/football-data-co-uk/football-matches-get-matches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string |  | Optional case-insensitive team name filter matching home_team or away_team.  |
| `limit` | number |  | Maximum number of match rows to return (default 100, max 500).  |
| `offset` | number |  | Zero-based row offset for pagination.  |
| `div_code` | string | yes | Division code such as E0 (Premier League), D1 (Bundesliga), SP1 (La Liga), I1 (Serie A), F1 (Ligue 1).  |
| `season_code` | string | yes | 4-digit season code such as 2526 for 2025/26 or 2627 for 2026/27. Pattern: ^[0-9]{4}$.  |

## Details

Returns historical match results, in-game performance statistics, and betting odds for major European football leagues. Requires a division code and a four-digit season code, with optional team name filtering and offset-based pagination.

### Use cases

- Analyzing historical match outcomes and scorelines for a specific league season.
- Comparing team performance metrics such as shots, fouls, corners, and card counts across fixtures.
- Evaluating historical bookmaker odds and payout movements for home, draw, and away outcomes.
- Tracking match results and disciplinary records for a single team using the team filter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/football-data-co-uk/football-matches-get-matches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"div_code": "E0", "season_code": "2526"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `div_code` | string | Yes | Division code such as E0 (Premier League), D1 (Bundesliga), SP1 (La Liga), I1 (Serie A), F1 (Ligue 1). |
| `limit` | number | No | Maximum number of match rows to return (default 100, max 500). |
| `offset` | number | No | Zero-based row offset for pagination. |
| `season_code` | string | Yes | 4-digit season code such as 2526 for 2025/26 or 2627 for 2026/27. Pattern: ^[0-9]{4}$. |
| `team` | string | No | Optional case-insensitive team name filter matching home_team or away_team. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "columns_present": [
    "Div"
  ],
  "continuation": {
    "has_more": true,
    "next_offset": 100
  },
  "div_code": "E0",
  "last_modified": "Mon, 25 May 2026 19:01:01 GMT",
  "latest_match_date": "2026-05-24",
  "matches": [
    {
      "away_team": "Bournemouth",
      "date": "15/08/2025",
      "div": "E0",
      "ftag": 2,
      "fthg": 4,
      "ftr": "H",
      "home_team": "Liverpool",
      "htag": 0,
      "hthg": 1,
      "htr": "H",
      "odds": {
        "avg_away": 8.31,
        "avg_draw": 5.96,
        "avg_home": 1.31,
        "avg_over_25": 1.35,
        "avg_under_25": 3.13,
        "b365_away": 8.5,
        "b365_draw": 6,
        "b365_home": 1.3,
        "b365_over_25": 1.36,
        "b365_under_25": 3.2,
        "bfe_away": 9.4,
        "bfe_draw": 6.6,
        "bfe_home": 1.34,
        "max_away": 9.5,
        "max_draw": 6.5,
        "max_home": 1.34,
        "ps_away": 9.07,
        "ps_draw": 6.56,
        "ps_home": 1.28
      },
      "referee": "A Taylor",
      "stats": {
        "away_corners": 7,
        "away_fouls": 10,
        "away_reds": 0,
        "away_shots": 10,
        "away_shots_on_target": 3,
        "away_xg": null,
        "away_yellows": 2,
        "home_corners": 6,
        "home_fouls": 7,
        "home_reds": 0,
        "home_shots": 19,
        "home_shots_on_target": 10,
        "home_xg": null,
        "home_yellows": 1
      },
      "time": "20:00"
    }
  ],
  "observed_at_ms": 1798475782195,
  "returned_rows": 100,
  "season_code": "2526",
  "source_url": "https://football-data.co.uk/mmz4281/2526/E0.csv",
  "total_rows": 380
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].div` | League division code representing the competition, such as E0 for the English Premier League. |
| `matches[].date` | Date the match was played, formatted as DD/MM/YYYY. |
| `matches[].home_team` | Name of the home team. |
| `matches[].away_team` | Name of the away team. |
| `matches[].fthg` | Full-time goals scored by the home team. |
| `matches[].ftag` | Full-time goals scored by the away team. |
| `matches[].ftr` | Full-time match result represented as H (home win), D (draw), or A (away win). |
| `matches[].stats.home_shots_on_target` | Total number of shots on target recorded by the home team during the match. |
| `matches[].odds.avg_home` | Market average decimal odds for a home team victory. |
| `continuation.next_offset` | The zero-based row index to pass to the offset parameter to retrieve the next page of results. |

### Notes

- The season_code must be a 4-digit code representing consecutive years, such as '2526' for the 2025/2026 season.
- Pagination is controlled using offset and limit parameters, with limit defaulting to 100 and capped at 500 rows.
- For competitions outside the primary European divisions, query [football-data-co-uk/football-matches-get-extra-league-matches](football-matches-get-extra-league-matches.md), or find valid division codes via [football-data-co-uk/football-leagues-list-leagues](football-leagues-list-leagues.md).
- Data comes from Football-Data.co.uk and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/football-data-co-uk/football-matches-get-matches.json`](../../../catalog/models/football-data-co-uk/football-matches-get-matches.json) · Store page: https://www.sandbase.ai/model/football-data-co-uk/football-matches-get-matches
