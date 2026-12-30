# Cito Valorant Rankings API: pricing, parameters and code examples

`cito/valorant-rankings` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fvalorant-rankings#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get the latest regional Valorant team ranking: rank, team and points.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/valorant-rankings", "region": "na", "limit": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/valorant-rankings', {'region': 'na', 'limit': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/valorant-rankings", {
  "region": "na",
  "limit": 10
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
	result, err := c.Run(ctx, "cito/valorant-rankings", sandbase.Params{
		"region": "na",
		"limit": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/valorant-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `region` | string |  | Region, such as na, europe, pacific, china or brazil.  |

## Details

This API returns regional competitive rankings for professional Valorant teams, including rating points, leaderboard placement, match records, and prize earnings. Requests require a competitive region code such as 'na' or 'europe' and an optional row limit.

### Use cases

- Display regional Valorant leaderboards on an esports coverage website.
- Seed regional team power rankings prior to international tournament broadcasts.
- Monitor team win-loss records and prize money earnings across different competitive circuits.
- Collect team IDs to query match schedules using related match endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/valorant-rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"region": "na", "limit": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `region` | string | No | Region, such as na, europe, pacific, china or brazil. |
| `limit` | number | No | Rows to return, 1 to 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": true,
  "limit": 10,
  "offset": 0,
  "rankings": [
    {
      "country": "Argentina",
      "earnings": "$388,266",
      "rank": 1,
      "rating": 2000,
      "rating_as_of": "2026-12-28",
      "rating_model": "regional_ranking",
      "record": "32–12",
      "team_id": "val-team-2359",
      "team_name": "LEVIATÁN",
      "team_slug": "leviat-n",
      "team_tag": "LEV"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_more` | Indicates whether additional ranked teams exist past the current page. |
| `limit` | The maximum number of ranking rows returned in the response. |
| `offset` | The zero-based index offset for the returned rankings. |
| `rankings[].rank` | Numerical placement of the team within the specified region. |
| `rankings[].rating` | Current rating score calculated for the team. |
| `rankings[].rating_as_of` | Date the rating was computed, formatted as YYYY-MM-DD. |
| `rankings[].record` | Team win-loss match record formatted as wins and losses separated by an en-dash. |
| `rankings[].earnings` | Cumulative tournament prize earnings formatted as a US dollar string with commas. |
| `rankings[].team_id` | Unique alphanumeric identifier for the team. |
| `rankings[].team_name` | Official display name of the team. |

### Notes

- The region parameter accepts lowercase strings such as 'na', 'europe', 'pacific', 'china', or 'brazil'.
- The limit parameter accepts integer values from 1 to 100.
- Pagination is tracked using the offset and has_more fields in the response.
- You can inspect rosters and match logs for ranked teams using [cito/valorant-teams](valorant-teams.md) and [cito/valorant-team-matches](valorant-team-matches.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/valorant-rankings.json`](../../../catalog/models/cito/valorant-rankings.json) · Store page: https://www.sandbase.ai/model/cito/valorant-rankings
