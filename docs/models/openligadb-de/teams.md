# OpenLigaDB Teams API: pricing, parameters and code examples

`openligadb-de/teams` · data API · OpenLigaDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openligadb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openligadb-de%2Fteams#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to list who plays in a Bundesliga, 3.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Fteams#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Fteams#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openligadb-de/teams", "league": "bl1", "season": 2026}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openligadb-de/teams', {'league': 'bl1', 'season': 2026})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openligadb-de/teams", {
  "league": "bl1",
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
	result, err := c.Run(ctx, "openligadb-de/teams", sandbase.Params{
		"league": "bl1",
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

Same call via the path form: `POST /v1/api/openligadb-de/teams` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `league` | string | yes | OpenLigaDB league shortcut, case-insensitive: bl1 (1. Bundesliga), bl2 (2. Bundesliga), bl3 (3. Liga), dfb (DFB-Pokal), ucl (Champions League), uel2026 (Europa League 2026/27), uecl2026 (Conference League 2026/27), pl…  |
| `season` | number | yes | Season start year: 2026 is the 2026/27 season.  |

## Details

This API returns the list of participating teams for a specific league and season from OpenLigaDB, including team identifiers, names, short names, and Wikidata IDs. It requires a league shortcut (such as 'bl1' or 'dfb') and the starting year of the season.

### Use cases

- List all clubs competing in a specific Bundesliga or DFB-Pokal season.
- Look up internal team IDs required to filter match fixtures in other endpoints.
- Map German football clubs to Wikidata entities using their Wikidata Q-identifiers.
- Display standardized full and abbreviated club names across match schedules.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openligadb-de/teams" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league": "bl1", "season": 2026}'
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
  "league": "bl1",
  "observed_at_ms": 1798478456607,
  "season": 2026,
  "source_url": "https://api.openligadb.de/getavailableteams/bl1/2026",
  "teams": [
    {
      "name": "1. FC Köln",
      "short_name": "Köln",
      "team_id": 65,
      "wikidata_id": "Q104770"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution` | Licensing statement attributing the data source to OpenLigaDB under ODbL 1.0. |
| `league` | The league identifier code passed in the request, such as 'bl1'. |
| `observed_at_ms` | Unix timestamp in milliseconds when the data snapshot was captured. |
| `season` | The starting year representing the season, such as 2026 for the 2026/2027 season. |
| `source_url` | The direct OpenLigaDB endpoint URL queried for the team list. |
| `teams[].name` | Full official German name of the club or team. |
| `teams[].short_name` | Abbreviated or common display name of the team. |
| `teams[].team_id` | Unique integer identifier assigned to the team in OpenLigaDB. |
| `teams[].wikidata_id` | The Wikidata Q-identifier linked to the club entity. |

### Notes

- The season parameter must be an integer indicating the start year (e.g., 2026 for the 2026/27 campaign).
- Invalid or unrecorded combinations of league and season fail with a not_found error.
- Club logos or crest images are not included due to licensing restrictions.
- To discover valid league shortcuts, query [openligadb-de/leagues](leagues.md), or retrieve game fixtures using [openligadb-de/matches](matches.md).
- Data comes from OpenLigaDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openligadb-de/teams.json`](../../../catalog/models/openligadb-de/teams.json) · Store page: https://www.sandbase.ai/model/openligadb-de/teams
