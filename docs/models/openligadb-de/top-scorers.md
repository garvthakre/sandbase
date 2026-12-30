# OpenLigaDB Top Scorers API: pricing, parameters and code examples

`openligadb-de/top-scorers` · data API · OpenLigaDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openligadb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openligadb-de%2Ftop-scorers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for who leads a scoring chart (Torjägerliste) or how many goals a player has scored in a competition this season.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Ftop-scorers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Ftop-scorers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openligadb-de/top-scorers", "league": "bl1", "season": 2026}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openligadb-de/top-scorers', {'league': 'bl1', 'season': 2026})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openligadb-de/top-scorers", {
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
	result, err := c.Run(ctx, "openligadb-de/top-scorers", sandbase.Params{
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

Same call via the path form: `POST /v1/api/openligadb-de/top-scorers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Scorers to return, top first.  |
| `league` | string | yes | OpenLigaDB league shortcut, case-insensitive: bl1 (1. Bundesliga), bl2 (2. Bundesliga), bl3 (3. Liga), dfb (DFB-Pokal), ucl (Champions League), uel2026 (Europa League 2026/27), uecl2026 (Conference League 2026/27), pl…  |
| `season` | number | yes | Season start year: 2026 is the 2026/27 season.  |

## Details

This API returns the top goalscorers for a specific league season, ordered from most goals to fewest. It requires a league shortcut (such as 'bl1' for 1. Bundesliga) and the season start year, with an optional limit parameter to cap the number of returned players. Each record provides the player's rank, name, ID, and total goals scored.

### Use cases

- Displaying the current top-scorer leaderboard for a league season.
- Checking how many goals an individual player has scored in a specific competition.
- Cross-referencing player scoring records with match data using player IDs.
- Tracking scoring race leaderboards across European tournaments like the Champions League.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openligadb-de/top-scorers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league": "bl1", "season": 2026}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league` | string | Yes | OpenLigaDB league shortcut, case-insensitive: bl1 (1. Bundesliga), bl2 (2. Bundesliga), bl3 (3. Liga), dfb (DFB-Pokal), ucl (Champions League), uel2026 (Europa League 2026/27), uecl2026 (Conference League 2026/27), pl (Premier League), ffb1 (Frauen-Bundesliga); leagues finds others. Pattern: ^[^/\\?#%]+$. |
| `limit` | number | No | Scorers to return, top first. |
| `season` | number | Yes | Season start year: 2026 is the 2026/27 season. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Daten von OpenLigaDB (www.openligadb.de), lizenziert unter ODbL 1.0",
  "league": "bl1",
  "observed_at_ms": 1798478465316,
  "scorers": [
    {
      "goals": 14,
      "name": "P. Schick",
      "player_id": 18331,
      "rank": 1
    }
  ],
  "season": 2026,
  "source_url": "https://api.openligadb.de/getgoalgetters/bl1/2026",
  "total": 184
}
```

### Response fields

| Field | Meaning |
|---|---|
| `league` | The league shortcut code requested, such as 'bl1'. |
| `season` | The start year of the competition season (for example, 2026 represents the 2026/27 season). |
| `total` | Total count of unique goalscorers recorded for the specified season. |
| `observed_at_ms` | Epoch timestamp in milliseconds when the data snapshot was generated. |
| `scorers[].rank` | Player ranking position on the leaderboard, where tied players share the same rank. |
| `scorers[].player_id` | Unique numeric identifier for the player, matching scorer identifiers in match feeds. |
| `scorers[].name` | Player name as entered in the source database. |
| `scorers[].goals` | Total number of goals credited to the player in this competition season. |

### Notes

- The season parameter takes the starting year of the competition (e.g., 2026 for the 2026/27 season).
- An unrecognized league or season returns a not_found error, while a season with no entered goals returns an empty scorers array.
- Player identifiers in this endpoint correspond to scorer IDs available in [openligadb-de/matches](matches.md) and [openligadb-de/match](match.md).
- Data comes from OpenLigaDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openligadb-de/top-scorers.json`](../../../catalog/models/openligadb-de/top-scorers.json) · Store page: https://www.sandbase.ai/model/openligadb-de/top-scorers
