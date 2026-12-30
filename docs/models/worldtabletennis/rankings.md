# World Table Tennis Rankings API: pricing, parameters and code examples

`worldtabletennis/rankings` · data API · World Table Tennis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/world-table-tennis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=worldtabletennis%2Frankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Current ITTF world ranking list.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=worldtabletennis%2Frankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=worldtabletennis%2Frankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "worldtabletennis/rankings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('worldtabletennis/rankings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("worldtabletennis/rankings", {});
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
	result, err := c.Run(ctx, "worldtabletennis/rankings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/worldtabletennis/rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `event` | string |  | Event.  |
| `limit` | number |  | Limit.  |
| `country` | string |  | Keep players (or pairs with a member) from this association, e.g. JPN. Pattern: ^[A-Za-z]{3}$.  |
| `category` | string |  | Category.  |
| `age_group` | string |  | Youth lists only.  |

## Details

This API returns the current ITTF world table tennis ranking lists, including rank positions, point totals, player identities, and publication dates. All request parameters are optional, defaulting to senior men's singles. Users can filter results by category, event type, youth age division, 3-letter country code, and result limit.

### Use cases

- Displaying the current global top-ranked players on a sports media portal or broadcast graphic.
- Filtering table tennis rankings by association code to track national squad performance.
- Monitoring youth development standings across specific age divisions such as U19 or U17.
- Evaluating recent rank movement and points data to seed players for upcoming tournaments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/worldtabletennis/rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `age_group` | string | No | Youth lists only. |
| `category` | string | No | Category. |
| `country` | string | No | Keep players (or pairs with a member) from this association, e.g. JPN. Pattern: ^[A-Za-z]{3}$. |
| `event` | string | No | Event. |
| `limit` | number | No | Limit. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "age_group": null,
  "category": "SEN",
  "count": 94,
  "country": null,
  "event": "MS",
  "list_type": "individual",
  "observed_at_ms": 1798476037480,
  "publish_date": "12/28/2026 00:00:00",
  "rankings": [
    {
      "age_group": "SEN",
      "association_code": "CHN",
      "category": "SEN",
      "country_code": "CHN",
      "country_name": "China",
      "event": "MS",
      "ittf_id": "121558",
      "player_name": "WANG Chuqin",
      "points": 6738,
      "previous_rank": 2,
      "publish_date": "12/28/2026 00:00:00",
      "rank": 2,
      "rank_change": 0,
      "ranking_week": 53,
      "ranking_year": 2026
    }
  ],
  "source_url": "https://wtt-web-frontdoor-cthahjeqhbh6aqe3.a01.azurefd.net/ranking/SEN_SINGLES.json",
  "total_in_list": 94
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publish_date` | The publication timestamp of the ranking list in MM/DD/YYYY HH:MM:SS format. |
| `total_in_list` | The total number of entries available on the selected ranking list. |
| `rankings[].rank` | The player or pair's current position on the ranking list. |
| `rankings[].previous_rank` | The rank position held by the player or pair in the preceding ranking release. |
| `rankings[].rank_change` | The net difference in rank positions compared to the previous week. |
| `rankings[].points` | The total ranking points accumulated by the player or pair. |
| `rankings[].player_name` | The full name of the player. |
| `rankings[].ittf_id` | The unique ITTF identifier string assigned to the player. |
| `rankings[].country_code` | The three-letter association country code representing the player. |
| `rankings[].ranking_week` | The numeric calendar week of the ranking year for this publication. |

### Notes

- The country filter requires a three-letter association code matching ^[A-Za-z]{3}$ (for example, JPN or CHN).
- The age_group parameter (e.g., U19, U17, U15) applies only when category is set to YOU.
- Use the limit parameter to restrict the number of entries returned in the rankings array.
- To view release schedules and available historical weeks, see [worldtabletennis/ranking-weeks](ranking-weeks.md).
- Data comes from World Table Tennis and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/worldtabletennis/rankings.json`](../../../catalog/models/worldtabletennis/rankings.json) · Store page: https://www.sandbase.ai/model/worldtabletennis/rankings
