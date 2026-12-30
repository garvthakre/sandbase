# Football-Data.co.uk Football Matches Get Extra League Matches API: pricing, parameters and code examples

`football-data-co-uk/football-matches-get-extra-league-matches` · data API · Football-Data.co.uk · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/football-data-co-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=football-data-co-uk%2Ffootball-matches-get-extra-league-matches#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for non-core global leagues like Chinese Super League (CHN), MLS (USA), Argentina (ARG), Brazil (BRA), or Japan (JPN).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=football-data-co-uk%2Ffootball-matches-get-extra-league-matches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=football-data-co-uk%2Ffootball-matches-get-extra-league-matches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "football-data-co-uk/football-matches-get-extra-league-matches", "code": "CHN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('football-data-co-uk/football-matches-get-extra-league-matches', {'code': 'CHN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("football-data-co-uk/football-matches-get-extra-league-matches", {
  "code": "CHN"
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
	result, err := c.Run(ctx, "football-data-co-uk/football-matches-get-extra-league-matches", sandbase.Params{
		"code": "CHN",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/football-data-co-uk/football-matches-get-extra-league-matches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | Extra-league file code such as CHN, USA, ARG, BRA, JPN, MEX.  |
| `team` | string |  | Optional case-insensitive team name filter.  |
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |
| `season` | string |  | Optional exact season filter such as 2025 or 2024/2025.  |

## Details

This API returns historical football match results, final scores, and closing bookmaker odds for 16 non-core global leagues. It requires a league code such as CHN, USA, or ARG, and accepts optional filters for season, team name, limit, and offset.

### Use cases

- Backtesting sports betting algorithms against closing odds in competitions like MLS or the Chinese Super League.
- Compiling historical head-to-head records and scorelines for clubs in South American leagues like Argentina and Brazil.
- Analyzing bookmaker odds divergence by comparing average and maximum closing odds on match outcomes.
- Tracking multi-season goal production and match results across secondary leagues such as Japan, Mexico, or Norway.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/football-data-co-uk/football-matches-get-extra-league-matches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "CHN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | Extra-league file code such as CHN, USA, ARG, BRA, JPN, MEX. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `season` | string | No | Optional exact season filter such as 2025 or 2024/2025. |
| `team` | string | No | Optional case-insensitive team name filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": "CHN",
  "columns_present": [
    "Country"
  ],
  "continuation": {
    "has_more": true,
    "next_offset": 100
  },
  "country": "China",
  "last_modified": "Tue, 10 Nov 2026 11:03:37 GMT",
  "latest_match_date": "2026-11-08",
  "league": "Super League",
  "matches": [
    {
      "away_goals": 0,
      "away_team": "Zhejiang Yiteng",
      "country": "China",
      "date": "07/03/2014",
      "home_goals": 1,
      "home_team": "Shandong Luneng",
      "league": "Super League",
      "odds": {
        "avgc_away": 9.77,
        "avgc_draw": 5.72,
        "avgc_home": 1.21,
        "b365c_away": null,
        "b365c_draw": null,
        "b365c_home": null,
        "bfec_away": null,
        "bfec_draw": null,
        "bfec_home": null,
        "maxc_away": 13,
        "maxc_draw": 6.5,
        "maxc_home": 1.3,
        "psc_away": null,
        "psc_draw": null,
        "psc_home": null
      },
      "result": "H",
      "season": "2014",
      "time": "11:00"
    }
  ],
  "observed_at_ms": 1798475782943,
  "returned_rows": 100,
  "seasons_present": [
    "2014"
  ],
  "source_url": "https://football-data.co.uk/new/CHN.csv",
  "total_rows": 3048
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | Three-letter league code specified in the request. |
| `continuation.next_offset` | Integer offset value to supply in the next request to fetch the subsequent page of matches. |
| `total_rows` | Total count of match records available for the requested league. |
| `matches[].date` | Date of the match formatted as DD/MM/YYYY. |
| `matches[].home_team` | Name of the team playing at home. |
| `matches[].away_team` | Name of the team playing away. |
| `matches[].home_goals` | Number of goals scored by the home team. |
| `matches[].result` | Final match result code, where H denotes a home win, D a draw, and A an away win. |
| `matches[].odds.avgc_home` | Market average closing odds for a home win expressed as a decimal. |
| `matches[].odds.maxc_away` | Maximum closing odds available across tracked bookmakers for an away win expressed as a decimal. |

### Notes

- Paginate through match lists using the limit and offset parameters alongside continuation.next_offset and continuation.has_more.
- Filter responses using the season parameter (such as '2014' or '2024/2025') or a case-insensitive team name string.
- Some bookmaker odds fields may be null when specific oddsmakers did not report closing lines for that fixture.
- For primary European leagues, use [football-data-co-uk/football-matches-get-matches](football-matches-get-matches.md).
- Data comes from Football-Data.co.uk and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/football-data-co-uk/football-matches-get-extra-league-matches.json`](../../../catalog/models/football-data-co-uk/football-matches-get-extra-league-matches.json) · Store page: https://www.sandbase.ai/model/football-data-co-uk/football-matches-get-extra-league-matches
