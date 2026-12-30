# OpenLigaDB Table API: pricing, parameters and code examples

`openligadb-de/table` · data API · OpenLigaDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openligadb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openligadb-de%2Ftable#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for current or past standings of German football (Fußball, soccer) leagues: bl1 (1.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Ftable#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Ftable#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openligadb-de/table", "league": "bl3", "season": 2026}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openligadb-de/table', {'league': 'bl3', 'season': 2026})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openligadb-de/table", {
  "league": "bl3",
  "season": 2026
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
	result, err := c.Run(ctx, "openligadb-de/table", sandbase.Params{
		"league": "bl3",
		"season": 2026,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openligadb-de/table` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `league` | string | yes | OpenLigaDB league shortcut, case-insensitive: bl1 (1. Bundesliga), bl2 (2. Bundesliga), bl3 (3. Liga), dfb (DFB-Pokal), ucl (Champions League), uel2026 (Europa League 2026/27), uecl2026 (Conference League 2026/27), pl…  |
| `season` | number | yes | Season start year: 2026 is the 2026/27 season.  |

## Details

The OpenLigaDB Table API returns the league standings table for a specified soccer league and season. It requires a league shortcut (such as 'bl1', 'bl2', or 'bl3') and a four-digit season start year. The response includes team rankings, match records, goal statistics, points, and identifiers.

### Use cases

- Display current league standings and point totals on a German soccer dashboard.
- Compare historical end-of-season table placements across different Bundesliga seasons.
- Track promotion and relegation races by monitoring goal difference and match records.
- Link team entries to external knowledge graphs using Wikidata identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openligadb-de/table" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league": "bl3", "season": 2026}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league` | string | Yes | OpenLigaDB league shortcut, case-insensitive: bl1 (1. Bundesliga), bl2 (2. Bundesliga), bl3 (3. Liga), dfb (DFB-Pokal), ucl (Champions League), uel2026 (Europa League 2026/27), uecl2026 (Conference League 2026/27), pl (Premier League), ffb1 (Frauen-Bundesliga); leagues finds others. Pattern: ^[^/\\?#%]+$. |
| `season` | number | Yes | Season start year: 2026 is the 2026/27 season. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Daten von OpenLigaDB (www.openligadb.de), lizenziert unter ODbL 1.0",
  "league": "bl3",
  "observed_at_ms": 1798478449722,
  "season": 2026,
  "source_url": "https://api.openligadb.de/getbltable/bl3/2026",
  "teams": [
    {
      "draw": 2,
      "goal_difference": 31,
      "goals": 52,
      "goals_against": 21,
      "lost": 2,
      "matches": 18,
      "points": 44,
      "position": 1,
      "short_name": "Viktoria Köln",
      "team_id": 2199,
      "team_name": "Viktoria Köln",
      "wikidata_id": null,
      "won": 14
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `league` | The case-insensitive league identifier string supplied in the request (such as 'bl3'). |
| `season` | The four-digit starting year of the season (for example, 2026 for the 2026/27 season). |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the standings data was fetched. |
| `teams[].position` | The 1-based ranking of the team in the table, ordered by points, then goal difference, then goals scored. |
| `teams[].team_id` | The unique integer identifier for the club in the OpenLigaDB database. |
| `teams[].team_name` | The full German name of the football club. |
| `teams[].wikidata_id` | The Wikidata entity identifier string (such as 'Q154293') or null if not linked. |
| `teams[].matches` | The total number of matches played by the team so far in the season. |
| `teams[].goal_difference` | The net difference between goals scored and goals conceded. |
| `teams[].points` | The total points earned by the team in the season standings. |

### Notes

- The season parameter represents the calendar year the season starts; for example, 2026 refers to the 2026/27 season.
- If a selected season has not yet started, all teams are listed with zero matches, goals, and points.
- Querying an unknown league shortcut or unrecorded season returns a not_found error; valid shortcuts can be checked using [openligadb-de/leagues](leagues.md).
- For knockout tournaments like the DFB-Pokal, the standings table is synthesized from round results; use [openligadb-de/matches](matches.md) for individual fixture outcomes.
- Data comes from OpenLigaDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openligadb-de/table.json`](../../../catalog/models/openligadb-de/table.json) · Store page: https://www.sandbase.ai/model/openligadb-de/table
