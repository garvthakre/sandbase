# OpenLigaDB Current Matchday API: pricing, parameters and code examples

`openligadb-de/current-matchday` · data API · OpenLigaDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openligadb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openligadb-de%2Fcurrent-matchday#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use before matches for questions about this weekend's or the latest 1.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Fcurrent-matchday#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Fcurrent-matchday#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openligadb-de/current-matchday", "league": "bl1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openligadb-de/current-matchday', {'league': 'bl1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openligadb-de/current-matchday", {
  "league": "bl1"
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
	result, err := c.Run(ctx, "openligadb-de/current-matchday", sandbase.Params{
		"league": "bl1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openligadb-de/current-matchday` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `league` | string | yes | OpenLigaDB league shortcut, case-insensitive: bl1 (1. Bundesliga), bl2 (2. Bundesliga), bl3 (3. Liga), dfb (DFB-Pokal), ucl (Champions League), uel2026 (Europa League 2026/27), uecl2026 (Conference League 2026/27), pl…  |

## Details

This API returns the currently active matchday or cup round for a given football league, including its round number, display name, and group identifier. It accepts a single league shortcut parameter such as 'bl1' or 'dfb'. The active matchday shifts to the next round halfway between the final match of the current round and the first match of the next.

### Use cases

- Identify the upcoming or active weekend matchday number before querying fixture lists.
- Retrieve the current round name for UI headers in league overview screens.
- Obtain the matchday number to feed into the [openligadb-de/matches](matches.md) endpoint alongside the current season.
- Determine the active stage in knockout competitions like the DFB-Pokal or Champions League.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openligadb-de/current-matchday" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league": "bl1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league` | string | Yes | OpenLigaDB league shortcut, case-insensitive: bl1 (1. Bundesliga), bl2 (2. Bundesliga), bl3 (3. Liga), dfb (DFB-Pokal), ucl (Champions League), uel2026 (Europa League 2026/27), uecl2026 (Conference League 2026/27), pl (Premier League), ffb1 (Frauen-Bundesliga); leagues finds others. Pattern: ^[^/\\?#%]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Daten von OpenLigaDB (www.openligadb.de), lizenziert unter ODbL 1.0",
  "league": "bl1",
  "matchday": {
    "group_id": 50646,
    "name": "14. Spieltag",
    "number": 14
  },
  "observed_at_ms": 1798475978985,
  "source_url": "https://api.openligadb.de/getcurrentgroup/bl1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution` | License and source attribution statement for the returned data. |
| `league` | The queried league shortcut identifier, such as 'bl1'. |
| `matchday.group_id` | Unique integer identifier for the active round or matchday group. |
| `matchday.name` | Human-readable name of the matchday or round, such as '14. Spieltag'. |
| `matchday.number` | Sequential round number within the season as an integer. |
| `observed_at_ms` | Timestamp when the matchday status was recorded, in Unix milliseconds. |
| `source_url` | Direct URL of the upstream OpenLigaDB query. |

### Notes

- The `league` parameter is case-insensitive and rejects slashes, backslashes, question marks, hashes, and percent signs.
- If the provided league shortcut does not exist, the request returns a not found error; valid shortcuts can be checked using [openligadb-de/leagues](leagues.md).
- To fetch the fixtures for the current round, supply `matchday.number` as the matchday filter in [openligadb-de/matches](matches.md).
- Data comes from OpenLigaDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openligadb-de/current-matchday.json`](../../../catalog/models/openligadb-de/current-matchday.json) · Store page: https://www.sandbase.ai/model/openligadb-de/current-matchday
