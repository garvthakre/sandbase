# Football-Data.co.uk Football Fixtures Get Fixtures API: pricing, parameters and code examples

`football-data-co-uk/football-fixtures-get-fixtures` · data API · Football-Data.co.uk · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/football-data-co-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=football-data-co-uk%2Ffootball-fixtures-get-fixtures#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to inspect upcoming scheduled matches and opening odds across European leagues.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=football-data-co-uk%2Ffootball-fixtures-get-fixtures#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=football-data-co-uk%2Ffootball-fixtures-get-fixtures#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "football-data-co-uk/football-fixtures-get-fixtures"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('football-data-co-uk/football-fixtures-get-fixtures', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("football-data-co-uk/football-fixtures-get-fixtures", {});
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
	result, err := c.Run(ctx, "football-data-co-uk/football-fixtures-get-fixtures", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/football-data-co-uk/football-fixtures-get-fixtures` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |
| `div_code` | string |  | Optional division filter such as E0, E1, D1, SP1.  |

## Details

This API returns upcoming football fixtures and pre-match opening bookmaker odds ordered by kickoff across various European leagues. It accepts optional pagination parameters and an optional division code to filter matches by league.

### Use cases

- Tracking upcoming match schedules and kickoff times across European divisions for the next several days.
- Comparing opening match result odds across bookmakers like Bet365 alongside market averages.
- Evaluating over and under 2.5 goal betting markets for scheduled games.
- Listing active leagues and fixture counts to plan weekly matchday data ingestion.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/football-data-co-uk/football-fixtures-get-fixtures" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `div_code` | string | No | Optional division filter such as E0, E1, D1, SP1. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "columns_present": [
    "Div"
  ],
  "continuation": null,
  "divisions": [
    {
      "div": "B1",
      "first_date": "2026-12-26",
      "fixtures": 9,
      "last_date": "2026-12-27"
    }
  ],
  "fixtures": [
    {
      "away_team": "Charleroi",
      "date": "26/12/2026",
      "div": "B1",
      "home_team": "Club Brugge",
      "odds": {
        "avg_away": 6.32,
        "avg_draw": 5.11,
        "avg_home": 1.37,
        "avg_over_25": 1.35,
        "avg_under_25": 2.98,
        "b365_away": 7,
        "b365_draw": 4.75,
        "b365_home": 1.38,
        "b365_over_25": 1.36,
        "b365_under_25": 3.1,
        "bfe_away": 7.4,
        "bfe_draw": 5.6,
        "bfe_home": 1.4,
        "max_away": 7,
        "max_draw": 5.5,
        "max_home": 1.44
      },
      "referee": null,
      "time": "12:30"
    }
  ],
  "last_modified": "Sun, 27 Dec 2026 10:58:04 GMT",
  "latest_fixture_date": "2026-12-29",
  "observed_at_ms": 1798475782562,
  "returned_rows": 96,
  "source_url": "https://football-data.co.uk/fixtures.csv",
  "total_rows": 96
}
```

### Response fields

| Field | Meaning |
|---|---|
| `divisions[].div` | The league division code, such as B1 or E0. |
| `divisions[].fixtures` | The total number of upcoming fixtures scheduled in this division. |
| `latest_fixture_date` | The latest match date available in the active feed, formatted as YYYY-MM-DD. |
| `fixtures[].home_team` | The name of the home team. |
| `fixtures[].away_team` | The name of the away team. |
| `fixtures[].date` | The scheduled match date, formatted as DD/MM/YYYY. |
| `fixtures[].time` | The scheduled kickoff time in 24-hour HH:MM format. |
| `fixtures[].referee` | The appointed match referee name, or null if unassigned. |
| `fixtures[].odds` | An object containing decimal opening odds from individual bookmakers and market averages. |
| `total_rows` | The total count of fixture rows matching the current query. |

### Notes

- The dataset covers only upcoming matches over the next few days and may return an empty list during off-season periods.
- Results can be paginated using the `limit` and `offset` parameters, or restricted to a specific league using `div_code`.
- For completed match results and historical scores, use [football-data-co-uk/football-matches-get-matches](football-matches-get-matches.md).
- Data comes from Football-Data.co.uk and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/football-data-co-uk/football-fixtures-get-fixtures.json`](../../../catalog/models/football-data-co-uk/football-fixtures-get-fixtures.json) · Store page: https://www.sandbase.ai/model/football-data-co-uk/football-fixtures-get-fixtures
